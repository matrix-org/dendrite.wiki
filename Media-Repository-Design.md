The media repository component handles `/_matrix/media/v1/` API requests from local clients and remote servers. It can create thumbnails for common image formats like JPEG, GIF and PNG.

See [Component-Design](Component-Design) for general guidelines for writing a component.

 * [ ] Handle `/_matrix/media/v1/upload` requests
    * [ ] Store the content. Decide whether to use a local fs, or something else to store the content.
    * [ ] Authenticate the user. Decide whether to use postgres, or an internal API, or a timebound macaroon to check the access token.
    * Maybe look at https://github.com/erikjohnston/gotest/tree/test
 * [ ] Handle `/_matrix/media/v1/download/...` requests
 * [ ] Handle `/_matrix/media/v1/thumbnail/...` requests
    * Maybe look at https://github.com/illicitonion/thumbnailer
 * [ ] Handle `/_matrix/media/v1/preview_url/...` requests
 * [ ] Think about sharding for the media repository.
 * [ ] Think about replication for the media repository.

