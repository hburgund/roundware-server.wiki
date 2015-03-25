Event logging in Roundware is very useful for analysis of usage behaviors as well as debugging.  Essentially, the goal is for all app interactions to be logged such that a full understanding of what happened during a particular session, or series of sessions, can be understood and analyzed at a later time.

Events are logged in one of two ways:

* directly by the python code
* via API call from the client

We try to get as much into the former category as possible, but some things require the latter, in particular things like client errors and the like.

Events are stored in the `rw_event` model with the following pieces of data (including optional* fields):
```
server_time
session_id
event_type
data*
latitude*
longitude*
tags*
```

Here is a list of the most frequently event_type



API call examples:


Listening History
why not combined with standard events