[gForge Tracker #10001](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=10001&start=0)
***
[Use Cases](#use-cases)
[API](#api)
[Rules](#rules)
***

## Use Cases ##

### Server Policy based on Profile Semantics ###
We wanted our clients to be able to use already defined practice specific profiles to govern their interactions. These profiles are defined and vetted by stakeholders and technically govern content through server validation and client user experience configuration.  With this system in place, the client can make a request of the server in the context of the profile and the server can respond by:

* Accepting the request and responding with a conformant resource.
* Denying the request with a policy reason (not authorized for requested profile).
* Advanced systems might negotiate to a middle ground (client requests elements A,B,C and server responds not with a resource but with a suggestion that client is only authorized to A & C). This would require some level of trust of the client since it would be revealing portions of the policy and wouldn't be appropriate in many contexts.

An example of this use case is a client requesting a Surgical Case Encounter in the Gyn Surgery profile context.  The server verifies authorization of the client for the profile and responds with only elements and extensions relevant to GYN surgery, redacting elements that may be sensitive or simply irrelevant.

### Direct Client Access ###
This system allows a client to request a specific set of elements to preserve client side resources (bandwidth/storage), specifically when the client requires a large number of resources with a small and specific set of elements for read and write. _summary was usually not the right mix of elements and the client was required to in some cases request the whole resource (_summary was too small).  Redaction of the resource client side was impractical.  This is especially important in situations where the number of extensions may be large both in number and size (bytes) and the client requires *some* of the extensions but not *all* the extensions.

## API ##

