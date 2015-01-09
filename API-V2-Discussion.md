# Purpose

Since there isn't a convenient discussion of commenting mechanism in the Github wiki system, I'm creating this page for us to use instead.  This may or may not end up being effective, but let's give it a shot.  We could alternatively discuss this in an Issue, but that seems out of place.

## Authentication/tokens
### Questions - HRB
I think that the biggest difference with api/2 is going to be introducing some form of authentication.  This has security benefits by allowing us to throttle requests on a per user basis as well as prepares us to allow _optional_ user accounts in the future (right?).

Here are a few basic questions that I think I understand from reading the [DRF auth page] (http://www.django-rest-framework.org/api-guide/authentication/#tokenauthentication) and other references, but would be useful to get clarified here for all involved:
* how much of this functionality is provided by Django and DRF and we just have to implement vs having to build things?
* where do the tokens come from? what is their form? where are they stored?
* how are tokens included with each request? parameter of some sort?
* is it the tokens that can eventually be optionally tied to a user account?  will the user accounts be standard django accounts with particular restricted permissions based on an auth group?

### Next person's comment on this topic - [initials]
I understand this better than Halsey, so let me explain...
