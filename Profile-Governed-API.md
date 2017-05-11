Jump to: [Use Cases](#use-cases) | [Breaking Changes](#breaking-changes) | [Components](#details)
# Introduction #

This document outlines a proposal for a profile governed FHIR API to be included in the core FHIR standard.

Generally, what we mean by profile governed API is:

* Clients may specify a profile in all read and write interactions with the API.
* Read resources are guaranteed to be compliant with the specified profile.
   * Resource instances are filtered to only instances compliant with the profile.
   * Instances are redacted to elements available in the specified profile.
* Written resources need only provide elements valid within the specified profile.
   * Provided elements are PATCHed onto the existing resource in a predictable way.
* Clients using this system may assume a stable and more specific contract than today in terms of exchanged elements.

These tenants can be applied to any system with a strong meta-model and a relatively pure resource-oriented API.  FHIR as a system is such an environment.

# Use Cases #

While the uses of this type of API may be very broad, currently this system provides benefits in at least 2 aspects of the interface in particular:

## Apps ##
Applications currently have limited ways to control the contents of a servers response or to write to a server a only a portion of a resource.  Current PATCH proposals address some of the latter, but operate as a manipulation of the entire resource representation without benefit of the type and profile system.

This proposal:
* Allows clients to specify a contract by which it will read and write resources.
 * The contract may remain stable if needed (limiting cardinality, using closed slicings, etc) or may allow the contract to expand in a controlled way based on underlying profiles or instance data.
 * The contract may be very small in size (as little as one element) to provide predictable responsiveness over a set of widely varying instance data.
* Allows clients to make focused edits to resources in the business context provided by the profile.
* Guides server implementers as to how:
 * Resource redaction shall return a predicable response payload.
 * Resource patching shall result in a predicable post-operation instance.

## Security ##
Currently, the standard gives freedom to implementers to return resources containing information as needed to comply with information protection requirements of that system. This is reasonable (and required). However, it doesn't provide a reliable way for a client and server to speak about the contents of a particular interaction - the client can't request a particular set of elements, and the server can't (generally) tell a client what will be included in a particular request.

We understand the security need to be (at least) a well defined and reliable way to:
* Define the characteristics of instances acceptable for CRUD operations.
* Define _in detail_ the payload of an instance acceptable in a given security context.

This proposal:
* Allows servers to authorize client access to particular profiles and communicate that authorization to clients explicitly.
* Allows clients to interact with a server within a particular security context, reading and writing instances with elements for which they are authorized.

# Applying Profile Governed APIs to FHIR: Standard Changes Required #
The general concept for Profile Governed API is [gForge #10000](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=10000).

To implement this proposal, a set of breaking changes are required to the existing standard (as of 1.4):

## Breaking Changes ##

* Profiles currently may only constrain their base. This prevents the redaction of required elements.  We relax this requirement by stating that profiles with the security tag SUBSETTED may set element definition max attributes to less than their base definitions, effectively forcibly eliminating an element from a resource. Resources that use SUBSETTED profiles are also tagged with SUBSETTED. Note that they remain acceptable for use in writes. [gForge #8806](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=8806).
* Specification of the governing profile would need to be added to interactions (all operations). We implement this via \_profile and a set of modifiers to this parameter. This is breaking because it changes what is returned with a \_profile search (it wouldn't _have_ to, but the result may be confusing). gForge #XXX.

## New Functionality ##

* Predictable redaction of resources to a specified profile. [gForge #10001]([http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=10001).
* Predictable merging (patching) of a resource with a profiled resource fragment. gForge #XXX.

## Clarifications ##

* The current \_elements query parameter requires the addition of SUBSETTED to the resulting resource instance.  This implies that a redacted resource should include this tag. This system contradicts the spirit of that assertion by only including SUBSETTED if a required element is removed. It is our position that alerting a client to the removal of elements of which the client is unaware is unnecessary and, in some cases, conveying that an element _was_ present may be a security concern. gForge #XXX.

# Details #
For implementers, the details:

## Redaction ##
A resource instance may contain more elements than a profile allows. In this case, the server must predictably remove elements from the resource. See [predictable resource redaction](https://github.com/chrisgrenz/FHIR-Primer/wiki/Predictable-Resource-Redaction).

## Merging (Patching) Resources ##

This system relies upon the existing assertions that:
* All elements in a valid instance correspond to a single "most specific" element definition. A slice definition is more specified than its un-sliced base, and the element definition from a profile is more specific than the corresponding element definition from the profile's baseDefinition.

The details of [PATCH with Profiles](https://github.com/chrisgrenz/FHIR-Primer/wiki/PATCH-with-Profiles).

## Search by Profile ##
A strength of this approach is a server's capability to return only resource conformant to the governing profile. See [search by profile](https://github.com/chrisgrenz/FHIR-Primer/wiki/Search-by-Profile).