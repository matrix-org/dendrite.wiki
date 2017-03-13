Random notes until it exists when this page will be moved to a README.

 - Read from Roomserver output logs
 - Store the current state of the room along with the latest N events for each room. (HACK: First cut we store ALL EVENTS EVAR, but this won't scale.)
 - On the first ever time starting up, replay logs from day 0 (HACK: this won't scale, we need an internal HTTP API on the Roomserver to get the "full state and N latest events for each room".)
 - Expose a public `/sync` endpoint for clients to hit.

Database:
 - Stores a global token `pkey_id` representing the position in the kafka logs it has got up to.
 - Stores the current state for each room, notably who is in each room. Columns:

    ```
                             room_state table
    room_id | event_id |     type     | state_key | event_json | membership
    --------+----------+--------------+-----------+------------+------------
    !foo:bar| $11:22   |m.room.member | @foo:bar  | { .... }   | join
    !foo:bar| $12:22   |m.room.name   | ""        | { .... }   | null
    ```

 - Stores the "most recent N events for each room" in a separate table. Insert events as they arrive from the Kafka log. Use an auto-incrementing ID (so we are effectively remembering the order they arrived). Remember the add/delete state event IDs from the Kafka log so we can do incremental sync. Columns:
 
    ```
                         timeline table
    pkey_id | room_id  | event_json | add_state_ids | del_state_ids |
    --------+----------+------------+---------------+---------------+
      44    | !foo:bar | { .... }   | [$50:22]      | []
      45    | !foo:bar | { .... }   | [$55:22]      | [$52:22]
    ```

### Operations

`N` = Max number of events to return PER ROOM in a `/sync` response - equivalent to `?limit=`
`M` = Max number of events we are willing to work with in an incremental `/sync` from an old token. Ideally should be `N * num_rooms_user_is_in`.

#### Alice hits /sync without a token
- Get all rooms Alice is joined to: `SELECT room_id FROM room_state WHERE type="m.room.member" AND state_key="@alice:localhost" AND membership="join";`
- For each room, get the current state: `SELECT * FROM room_state WHERE room_id=?`.
- For each room, get the latest N messages: `SELECT * FROM timeline WHERE room_id=? ORDER BY pkey_id DESC LIMIT N`
- "Roll back" the current state by the number of timeline entries and return that along with the `pkey_id` stream token to Alice.

#### Alice hits /sync with a token
- Get all rooms Alice is joined to: `SELECT room_id FROM room_state WHERE type="m.room.member" AND state_key="@alice:localhost" AND membership="join";` - Cache this information in-memory.
- We need to know if this token is going to make us do a lot of work. Work out if we are `<M` or not:

   ```
   SELECT COUNT(*) FROM timeline WHERE room_id=ANY([?,?,?]) ORDER BY pkey_id DESC LIMIT M
   ```

If number of entries == 0 then we need to wait for a new event:
- Wait for new event from Kafka log.
- On new event, if `room_id` matches one that Alice is joined to, return event to Alice along with new `pkey_id`.

Else if number of entries < M:
 - For each room, roll back current state by the timeline entries, up to `N`.
 - Return that along with the latest `pkey_id` to Alice.

Else if number of entries >= M:
- Ask the room server:
  * Which rooms Alice is in.
  * For each room, get current state and latest N events.

 Then convert this into a /sync response and the latest `pkey_id`.

