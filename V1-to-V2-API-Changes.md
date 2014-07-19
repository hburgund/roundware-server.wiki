The current Roundware V1 API is a mix of RESTful and non-RESTful web service calls returning JSON. In an effort to simplify and standardize, it will be replaced with a fully RESTful V2 API. This is documents the changes.

The V1 API is currently located at /roundware for the non-RESTful calls, and /roundware/api/v1 for the RESTful calls. This is being changed to /api/1 and /api/1/rest respectively to logically make way for a fully RESTful V2 API at /api/2. The V1 API will be listed using the new paths.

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

### GET api/2/version
api/1/?operation=current_version - Maybe not needed? Could be returned in HTTP headers

### GET/POST/PUT/PATCH/DELETE api/2/session/[id]
api/1/rest/session/[id]

api/1/?operation=get_config - Replaced by session?

### POST api/2/stream
api/1/?operation=request_stream
### PATCH api/2/stream/[id]
api/1/?operation=modify_stream
### GET api/2/stream/[id]/current
api/1/?operation=get_current_streaming_asset
### PUT api/2/stream/[id]/current
api/1/?operation=play_asset_in_stream
### POST api/2/stream/[id]/next
api/1/?operation=skip_ahead
### POST api/2/stream/[id]/heartbeat
api/1/?operation=heartbeat

### GET/POST/PUT/PATCH/DELETE api/2/event/[id]
api/1/?operation=log_event

api/1/rest/event/[id]

api/1/?operation=get_events

### GET/POST/PUT/PATCH/DELETE api/2/envelope/[id]
api/1/?operation=create_envelope
### GET/POST/DELETE api/2/envelope/[id]/asset/[id]
api/1/?operation=add_asset_to_envelope

### GET/POST/PUT/PATCH/DELETE api/2/project/[id]
api/1/rest/project/[id]
### GET api/2/project/[id]/tags
api/1/?operation=get_tags
### GET api/2/project/[id]/assets
api/1/?operation=get_available_assets

### GET/POST/PATCH/DELETE api/2/asset/[id]
api/1/?operation=get_asset_info

api/1/rest/assetlocations/[id]

api/1/rest/asset/[id]

### GET/POST/DELETE api/2/asset/[id]/vote/[type]
api/1/?operation=vote_asset

### GET/POST/PATCH/DELETE api/2/history/[id]
api/1/rest/listeninghistoryitem/[id]

### GET/POST/PUT/PATCH/DELETE api/2/tag/[id]
New
