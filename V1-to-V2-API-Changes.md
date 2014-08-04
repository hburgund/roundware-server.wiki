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


## Organized by v1 API operation

### get_config
Create new session for project when client establishes connection:
```
POST api/2/project/:id/session
```
Returns:
```
[
    {
        "device": {
            "device_id": "e10c9bd4-145b-4da4-bd43-891143986068"
        }
    }, 
    {
        "session": {
            "session_id": 1
        }
    }
]
```
If client already has device_id, it should be included as a parameter to indicate to the server that a new device_id needn't be created and to be recorded in the new session record to establish a connection between all sessions for the same device.

Then retrieve data from project, speaker and audiotrack models related to project:
```
GET api/2/project/:id
```
Returns:
```
[
 {
        "project": {
            "audio_format": "mp3", 
            "audio_stream_bitrate": "128", 
            "demo_stream_enabled": false, 
            "demo_stream_message": "You will hear the demo stream.", 
            "demo_stream_url": "http://scapesaudio.dyndns.org:8000/scapes1.mp3", 
            "files_url": "http://halseyburgund.com/dev/rw-base/webview/rw.zip", 
            "files_version": "1", 
            "geo_listen_enabled": true, 
            "geo_speak_enabled": true, 
            "latitude": 1.0, 
            "legal_agreement": "Herein should be the brief legal agreement that participants need to agree to in order to make and submit a recording to a Roundware project.", 
            "listen_enabled": true, 
            "listen_questions_dynamic": false, 
            "longitude": 1.0, 
            "max_recording_length": 30, 
            "out_of_range_message": "You are out of range of this Roundware project.", 
            "project_id": 1, 
            "project_name": "Test Project", 
            "recording_radius": 20, 
            "reset_tag_defaults_on_startup": true, 
            "sharing_message": "Check out this awesome recording I made using Roundware!", 
            "sharing_url": "http://roundware.org/r/eid=[id]", 
            "speak_enabled": true, 
            "speak_questions_dynamic": false
        }
    }, 
    {
        "speakers": [
            {
                "activeyn": true, 
                "backupuri": "http://scapesaudio.dyndns.org:8000/scapes1.mp3", 
                "code": "1", 
                "id": 1, 
                "latitude": 37.7873573303223, 
                "longitude": -122.408226013184, 
                "maxdistance": 20000, 
                "maxvolume": 0.5, 
                "mindistance": 10000, 
                "minvolume": 0.0, 
                "project_id": 1, 
                "uri": "http://scapesaudio.dyndns.org:8000/scapes1.mp3"
            }
        ]
    }, 
    {
        "audiotracks": [
            {
                "id": 1, 
                "maxdeadair": 3000000000.0, 
                "maxduration": 30000000000.0, 
                "maxfadeintime": 500000000.0, 
                "maxfadeouttime": 2000000000.0, 
                "maxpanduration": 10000000000.0, 
                "maxpanpos": 0.0, 
                "maxvolume": 1.0, 
                "mindeadair": 1000000000.0, 
                "minduration": 10000000000.0, 
                "minfadeintime": 100000000.0, 
                "minfadeouttime": 100000000.0, 
                "minpanduration": 5000000000.0, 
                "minpanpos": 0.0, 
                "minvolume": 1.0, 
                "project_id": 1, 
                "repeatrecordings": false
            }
        ]
    }
]
```
### get_tags
```
GET api/2/project/:id/tags
```
Return example:
```
{
    "listen": [
        {
            "code": "question", 
            "defaults": [5, 22], 
            "header_text": "What do you want to listen to?", 
            "name": "What do you want to listen to?", 
            "options": [
                {
                    "data": "class=tag-one", 
                    "description": "Why are you using Roundware?", 
                    "loc_description": "", 
                    "order": 1, 
                    "relationships": [3,4],
                    "shortcode": "Why RW?", 
                    "tag_id": 5, 
                    "value": "Why are you using Roundware?"
                }, 
                {
                    "data": "class=tag-one", 
                    "description": "Respond to something you've heard.", 
                    "loc_description": "", 
                    "order": 2, 
                    "relationships": [3,4], 
                    "shortcode": "respond", 
                    "tag_id": 22, 
                    "value": "Respond to something you've heard."
                }
            ], 
            "order": 3, 
            "select": "multi_at_least_one"
        }, 
        {
            "code": "usertype", 
            "defaults": [8,9], 
            "header_text": "Who do you want to hear?", 
            "name": "Who do you want to hear?", 
            "options": [
                {
                    "data": "class=tag-one", 
                    "description": "Artist", 
                    "loc_description": "", 
                    "order": 1, 
                    "relationships": [8,9], 
                    "shortcode": "Artist", 
                    "tag_id": 8, 
                    "value": "Artist"
                }, 
                {
                    "data": "class=tag-one", 
                    "description": "Visitor", 
                    "loc_description": "", 
                    "order": 2, 
                    "relationships": [8,9], 
                    "shortcode": "Visitor", 
                    "tag_id": 9, 
                    "value": "Visitor"
                }
            ], 
            "order": 2, 
            "select": "multi_at_least_one"
        }
    ], 
    "speak": [ ... ]
}
```
I am not sure how best to RESTfully include the optional session_id parameter.  My gut tells me that optional parameters can be consistently included as a query argument rather than part of the URL path, but I have not found clear best practices.  In other words, in this case, if the client wanted to include the session_id, which is used to determine the localization of the session, the request would look like this:
```
GET api/2/project/:id/tags?session_id=1
```

### request_stream
A basic request for new stream:
```
POST api/2/session/:id/stream
```
A request for a new stream with additional optional parameters:
```
POST api/2/session/:id/stream?latitude=1&longitude=1&tags=1,2,3&audio_stream_bitrate=128
```

### modify_stream
Modifying the tag filters of an existing stream:
```
PATCH api/2/stream/:id?tags=1,2,3
```
Currently RW uses session_id to identify streams because there should only ever be one current stream per session.  Since session isn't currently a model, I'm not sure how best to handle stream-related operations.

### move_listener
Change the location of the listener for an existing stream (geo_listen_enabled projects only):
```
PATCH api/2/stream/:id?latitude=2&longitude=2
```

### get_current_streaming_asset
```
GET api/2/stream/:id/current
```

### play_asset_in_stream
```
PATCH api/2/stream/:id/asset/:aid
```
Not sure if PUT or PATCH makes more sense here, but all it has to do is trigger the current code triggered by play_asset_in_stream which plays the asset of given asset_id next in the stream regardless of any previous asset queueing.

### skip_ahead
```
PATCH api/2/stream/:id/next
```

### heartbeat
```
POST api/2/stream/:id/heartbeat
```
