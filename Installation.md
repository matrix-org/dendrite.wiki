Requirements:
 - Unix-based system (https://kafka.apache.org/documentation/#os)
 - Go 1.8+
 - Postgres 9.5+
 - For Kafka: (n.b. in future we expect to support simpler alternatives to Kafka too)
   - JDK 1.8+ / OpenJDK 1.8+
   - Apache Kafka 0.10.2+ (see https://github.com/matrix-org/dendrite/blob/master/travis-install-kafka.sh for up-to-date version numbers)

Developer Installation:
```
# Assumes Go 1.8 and JDK 1.8 are already installed and are on PATH

# Get the code
$ git clone https://github.com/matrix-org/dendrite
$ cd dendrite

# Build it
$ go get github.com/constabulary/gb/...
$ gb build

# Install and start Kafka
$ ./travis-install-kafka.sh
```

Dendrite runs as many smaller processes. These processes need to know how to speak to each other. The following contains 4 scripts which will run all the required processes in order to point a Matrix client at Dendrite. Conceptually, you are wiring together to form the following diagram:

```

                                                   DB:syncserver
                                                        |               roomserver_output_topic_dev
                                     /sync    +--------------------------+ <=====================
                                   +--------->| dendrite-sync-api-server |                     ||
                                   |          +--------------------------+        +----------------------+
Matrix      +------------------+   |        :7776               query API         | dendrite-room-server |--DB:roomserver
Clients --->| client-api-proxy |---+                           +----------------->+----------------------+
            +------------------+   |                           |               :7777           ^^
          :8008                    | CS API   +----------------------------+                   ||
                                   +--------->| dendrite-client-api-server |===================||
                                              +----------------------------+   roomserver_input_topic_dev
                                            :7778


   A --> B  = HTTP requests (A = client, B = server)
   A ==> B  = Kafka (A = producer, B = consumer)
```

### Run a client api proxy

This is what Matrix clients will talk to. If you use the script below, point your client at `http://localhost:8008`.

```bash
#!/bin/bash

./bin/client-api-proxy \
--bind-address ":8008" \
--sync-api-server-url "http://localhost:7776" \
--client-api-server-url "http://localhost:7778"
```

### Run a client api

This is what implements message sending. Clients talk to this via the proxy in order to send messages.

```bash
#!/bin/bash
export KAFKA_URIS=localhost:9092
export ROOMSERVER_URL=http://localhost:7777
export CLIENTAPI_OUTPUT_TOPIC=roomserver_input_topic_dev
export BIND_ADDRESS=:7778
./bin/dendrite-client-api-server
```

### Run a room server

**YOU NEED TO CHANGE THE POSTGRES URI.**

This is what implements the room DAG. Clients do not talk to this.

```bash
#!/bin/bash
export DATABASE=postgres://username@localhost/roomserver?sslmode=disable
export KAFKA_URIS=localhost:9092
export TOPIC_INPUT_ROOM_EVENT=roomserver_input_topic_dev
export TOPIC_OUTPUT_ROOM_EVENT=roomserver_output_topic_dev
export BIND_ADDRESS=:7777
./bin/dendrite-room-server
```

### Run a sync server

**YOU NEED TO CHANGE THE POSTGRES URI.**

This is what implements `/sync` requests. Clients talk to this via the proxy in order to receive messages.

```bash
#!/bin/bash
./bin/dendrite-sync-api-server --config sync-server-localhost.config.yaml --listen ":7776"
```

```yaml
#sync-server-localhost.config.yaml

# A list of URIs which host Kafka logs.
consumer_uris: ["localhost:9092"]

# The name of the topic which the sync server will consume events from.
roomserver_topic: "roomserver_output_topic_dev"

# The database URI to store sync server information.
database: "postgres://username@localhost/syncserver?sslmode=disable"
```
