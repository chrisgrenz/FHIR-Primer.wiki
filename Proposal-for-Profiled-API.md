# Overview

This document outlines a proposal for a profile governed FHIR API to be included in the core FHIR standard.

A profile governed API means:

* Clients may specify a profile in all read and write interactions with the API.
* Read resources are guaranteed to be compliant with the specified profile.
 * Resource instances are filtered to only instances compliant with the profile.
 * Instances are redacted to elements available in the specified profile.
* Written resources need only provide elements valid within the specified profile.
 * Provided elements are PATCHed onto the existing resource in a predictable way.
* APIs using this system may rely on the format of exchanged resources (read and write) regardless of other actors' extensions or specializations of the resource.

## Use Cases ###

While the uses of this type of API may be very broad, currently this system provides benefits in at least 2 aspects of the interface in particular:

### Security ###
Currently, the standard gives freedom to implementers to return resources containing information as needed to comply with information protection requirements of that system.  However, it doesn't provide a reliable way for a client and server to speak about the contents of a particular interaction (the client can't request a particular set of elements, and the server can't (generally) tell a client what will be included in a particular request).

This proposal:
* Allows servers to authorize client access to particular profiles and communicate that authorization to clients explicitly.
* Allows clients to interact with a server within a particular security context, reading and writing instances and elements for which they are authorized.

### Apps ###
Similarly, applications currently have limited ways to control the contents of a servers response or to write to a server a only a portion of a resource.  Current PATCH proposals address some of the latter, but operate as a manipulation of the entire resource representation without benefit of the type and profile system.

This proposal:
* Allows clients to specify a contract by which it will read and write resources.
 * The contract may remain stable if needed (limiting cardinality, using closed slicings, etc) or may allow the contract to expand in a controlled way based on underlying profiles or instance data.
 * The contract may be very small in size (as little as one element) to provide predictable responsiveness over a set of widely varying instance data.
* Allows clients to make focused edits to resources in the business context provided by the profile.
* Guides server implementers as to how:
 * Resource redaction shall return a predicable response payload.
 * Resource patching shall result in a predicable post-operation instance.

# Breaking Changes Required #
To implement this proposal, a set of breaking changes are required to the existing standard (as of 1.4):

* Specification of the governing profile would need to be added to interactions. We implement this via _profile and a set of modifiers to this parameter. gForge #XXX.
* Profiles currently may only constrain their base. This prevents the redaction of required elements.  We relax this requirement by stating that profiles with the security tag SUBSETTED may set element definition max attributes to less than their base definitions, effectively forcibly eliminating an element from a resource. Resources that use SUBSETTED profiles are also tagged with SUBSETTED. Note that they remain acceptable for use in writes. gForge #XXX.
* Anonymous slices (sliced elements _with_ a discriminator(s) but _without_ specific slices). gForge #XXX.  Requires:
 * Definition of equivalence and comparison of all types. gForge #XXX.
 * Updating of the slicing description to account for this. gForge #XXX.


# Details #
For implementers, the details:

## Redaction ##
A resource instance may contain more elements than a profile 