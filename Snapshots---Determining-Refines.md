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
The root element for the profile cannot be sliced, renamed, type profiled, and always has exactly one type.  The name of this element will either be "Element" (for types) or match the resource name (StructureDefintion.name).  As a result, it may not match any element by path/name in the baseDefintion.

Therefore, the "root element rule" states that the root element of a profile always refines the root element of the base definition.

![Root Element Rule]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-BaseElementRule.png )

## New Type Profile ##
Any element may have a type profile applied to restrict the element beyond the "vanilla" type definition.  By far the most common use of this feature is to apply an Extension profile to a slice of extension.

When an element has a type profile applied, the type profile is most directly responsible for governing the element and its children (sub-elements).

![New Type Profile]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-LocalTypeProfile.png )

## Element Id ##
After implementing element id as defined [here](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=9843&start=0), an element refines the element in the base definition lineage with the matching element id.

![Element Id]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-ElementId.png )


