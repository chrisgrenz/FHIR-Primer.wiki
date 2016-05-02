When creating a snapshot, each element in the SD is the merge combination of a lineage of elements with a "refines" relationship with the element in question.

For example, ...

The order of precedence in determines what "refines" a given element:

* _The Root Element Rule_ - the "root" element of each profile refines the root element of the baseDefinition.
* _A New Type Profile_ - introducing a new type profile (e.g. extension profile)
* _Element Id_
* Ancestor profiled type
New slice (refines parent/slice root)
Type specific version of [x]
Element[x] refines Element
New element (refines type)
Child of non-profiled type

## Root Element Rule ##

![Root Element Rule]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-BaseElementRule.png )