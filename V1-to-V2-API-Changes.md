The current Roundware V1 API is a mix of RESTful and non-RESTful web service calls returning JSON. In an effort to simplify and standardize, it will be replaced with a fully RESTful V2 API. This is documents the changes.

The V1 API is currently located at /roundware for the non-RESTful calls, and /roundware/api/v1 for the RESTful calls. This is being changed to /api/1 and /api/1/rest respectively to logically make way for a fully RESTful V2 API at /api/2. The V1 API will be listed using the new paths.

HTTP API design guide extracted from work on the Heroku Platform API: https://github.com/interagent/http-api-design

### Milestones
1. Make V2 a functional equivalent of V1. V1 is now deprecated.
2. Implement client authentication tokens for mobile clients and user auth for admin web.
3. Implement new V2-only functionality. Determine V1 removal timeline.

### Methods
* GET - View the resource
* POST - Create the resource
* PUT - Replace the resource
* PATCH - Update the resource
* DELETE - Delete the resource

### Returned in header
api/1/?operation=current_version

### GET/POST/PUT/PATCH/DELETE api/2/sessions/:id
Replaces:

    api/1/rest/session/:id
    api/1/?operation=get_config

### POST api/2/stream
Replaces:

    api/1/?operation=request_stream

### PATCH api/2/stream
Replaces:

    api/1/?operation=modify_stream

### GET api/2/stream/current
Replaces:

    api/1/?operation=get_current_streaming_asset

### PUT api/2/stream/current
Replaces:

    api/1/?operation=play_asset_in_stream

### POST api/2/stream/actions/next
Replaces:

    api/1/?operation=skip_ahead

### POST api/2/stream/actions/last
New

### POST api/2/stream/actions/heartbeat
Replaces:

    api/1/?operation=heartbeat

### GET/POST/PUT/PATCH/DELETE api/2/events/:id
Replaces:

    api/1/?operation=log_event
    api/1/rest/event/:id
    api/1/?operation=get_events

### GET/POST/PATCH/DELETE api/2/listenevents/:id
Replaces:

    api/1/rest/listeninghistoryitem/:id

### GET/POST/PUT/PATCH/DELETE api/2/envelopes/:id
Replaces:

    api/1/?operation=create_envelope

### GET/POST/DELETE api/2/envelopes/:id/assets/:id
Replaces:

    api/1/?operation=add_asset_to_envelope

### GET/POST/PUT/PATCH/DELETE api/2/projects/:id
Replaces:

    api/1/rest/project/:id

### GET api/2/projects/:id/tags
Replaces:

    api/1/?operation=get_tags

### GET api/2/projects/:id/assets
Replaces:

    api/1/?operation=get_available_assets

### GET/POST/PATCH/DELETE api/2/assets/:id
Replaces:

    api/1/?operation=get_asset_info
    api/1/rest/assetlocations/:id
    api/1/rest/asset/:id

### GET/POST/PATCH/DELETE api/2/assets/:id/tags

### GET/POST/DELETE api/2/assets/:id/actions/vote/[type]
Replaces:

    api/1/?operation=vote_asset

### GET/POST/PUT/PATCH/DELETE api/2/tags/:id
New

## Organized by v1 API operation

### get_config
Create new session for project when client establishes connection:

    POST api/2/sessions

If client already has device_id, it should be included as a parameter to indicate to the server that a new device_id needn't be created and to be recorded in the new session record to establish a connection between all sessions for the same device.

Then retrieve data from project, speaker and audiotrack models related to project:

    GET api/2/projects/:id

### get_tags

    GET api/2/projects/:id/tags

I am not sure how best to RESTfully include the optional session_id parameter.My gut tells me that optional parameters can be consistently included as a query argument rather than part of the URL path, but I have not found clear best practices.  In other words, in this case, if the client wanted to include the session_id, which is used to determine the localization of the session, the request would look like this:

    GET api/2/projects/:id/tags?session_id=1

Session ID will be handled by authentication, details TBD

### request_stream
A basic request for new stream, not plural because you get one per authentication:

    POST api/2/stream

A request for a new stream with additional optional parameters:

    POST api/2/stream?project=1&latitude=1&longitude=1&tags=1,2,3&audio_stream_bitrate=128

### modify_stream
Modifying the tag filters of an existing stream:

    PATCH api/2/stream/?tags=1,2,3

### move_listener
Change the location of the listener for an existing stream (geo_listen_enabled projects only):

    PATCH api/2/stream/?latitude=2&longitude=2

### get_current_streaming_asset

    GET api/2/stream/current

### play_asset_in_stream

    PUT api/2/stream/current/:aid

### skip_ahead

    PATCH api/2/stream/actions/next

### heartbeat

    POST api/2/stream/actions/heartbeat
