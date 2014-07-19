The current Roundware V1 API is a mix of RESTful and non-RESTful web service calls. In an effort to simplify and standardize, it will be replaced with a fully RESTful V2 API. This is documents the changes.

The V1 API is currently located at /roundware for the non-RESTful calls, and /roundware/api/v1 for the RESTful calls. This is being changed to /api/1 and /api/1/rest respectively to logically make way for a fully RESTful V2 API at /api/2. The V1 API will be listed using the new paths.

api/1/?operation=request_stream

api/1/?operation=heartbeat

api/1/?operation=current_version

api/1/?operation=log_event

api/1/?operation=create_envelope

api/1/?operation=add_asset_to_envelope

api/1/?operation=get_config

api/1/?operation=get_tags

api/1/?operation=modify_stream

api/1/?operation=get_current_streaming_asset

api/1/?operation=get_asset_info

api/1/?operation=get_available_assets

api/1/?operation=play_asset_in_stream

api/1/?operation=vote_asset

api/1/?operation=skip_ahead

api/1/?operation=get_events

api/1/rest/asset/[id]

api/1/rest/assetlocations/[id]

api/1/rest/project/[id]

api/1/rest/event/[id]

api/1/rest/session/[id]

api/1/rest/listeninghistoryitem/[id]
