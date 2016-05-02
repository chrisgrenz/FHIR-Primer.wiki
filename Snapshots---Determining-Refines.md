When creating a snapshot, each element in the SD is the merge combination of a lineage of elements with a "refines" relationship with the element in question.

For example, ...

The order of precedence in determines what "refines" a given element:

* _The Root Element Rule_ - the "root" element of each profile refines the root element of the baseDefinition.
* _A New Type Profile_ - introducing a new type profile (e.g. extension profile)
* _Type Profile in Parent_ - when a parent (complex) element is type profiled
* _Element Id_ - match the profile to its base ancestry by path/name
* _New Slice_ - a new named slice
* _Type specific version of [x]_ - elementCode refines element[x]
* _All [x]s refine Element_ - multi-typed elements by rule refine Element
* _New Element_ - never before seen (specialization)
* _Child of Complex Type_ - non-profiled vanilla complex type children, e.g. Identifier.system

## Root Element Rule ##

![Root Element Rule]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-BaseElementRule.png )