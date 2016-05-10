# FHIR Examples for Extensions
* [[Simple extensions|Example Simple Extension]] - an extension that adds a single element to a resource/type.
* [[Complex extensions|Example Complex Extension]] - extensions with sub-elements.
* [[Multi-source extensions|Example MultiSource Extensions]] - an extension that extends another extension.

# FHIR Examples for Slicing
* Slicing by value (fixed) - built in elements
* Slicing by value (fixed) - extensions
* Slicing by type
* Slicing by profile

# Implementer Guidance
* Merging Element Definitions
* [[Refines Rules|Snapshots Determining Refines]] - determining what element a profiled element "refines".
* Type Profiling

# Proposed Functionality
* [Profile Governed API](https://github.com/chrisgrenz/FHIR-Primer/wiki/Profile-Governed-API) - ReST with Profiles
 * [PATCH with Profiles](https://github.com/chrisgrenz/FHIR-Primer/wiki/PATCH-with-Profiles) - governing the modification of a resource using a profile
* [Profiled FHIR](https://github.com/chrisgrenz/FHIR-Primer/wiki/Profiled-FHIR) - using a profile to promote slices to first-class elements on the wire
