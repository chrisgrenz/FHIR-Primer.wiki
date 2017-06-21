# Intro
FHIR Profiles are defined as deltas (differentials) above a base profile.  Only the HL7 root types (Element, Resource) have no base.  The effective profile upon aggregation of all applicable differentials is the "snapshot".  Rules about the lineage of any element in a profile are documented [here](https://github.com/chrisgrenz/FHIR-Primer/wiki/Snapshots-Determining-Refines).  Below are rules defining how each [elementdefinition](http://hl7.org/fhir/elementdefinition.html) element is aggregated.

# Rules

## Key Elements ##
These elements define the position of the element in the profile.
* id - required in ALL elements (differential and snapshot).  See [here](http://hl7.org/fhir/elementdefinition.html#id).
* path
* sliceName

## Immutable Elements ##
Once defined, these elements may not be modified by constraint profiles.

* representation
* base - root of the lineage for the element. Cannot be specified in differential.
* contentReference - creates a recursion and cannot be modified.
* defaultValue[x]
* meaningWhenMissing
* orderMeaning
* fixed[x]
* isModifier
* isSummary

## Aggregating Elements ##
These are arrays that are accumulated up the refines lineage with the "most base" items appearing first.  Redundant instances are de-duplicated.

* code
* alias
* example
* constraint - deduplicate??
* mapping
* extension ??

## Overwriting Elements ##
Element take the value of the profile closest in lineage to the profile being snapshot.  In the case of values prefixed with "...", the resulting value is the closest value without a "..." prefix concatenated by all children values with "...".

In the case where there is both a base refines and a type profile:
* IF the element is the root of a slice, the type profile lineage is dominant.
* Otherwise, the base profile lineage is dominant.
Aggregating (...) will NOT jump between the type and base lineages.

* label
* short
* definition
* comment
* requirements

## Most Restrictive ##
Use the most restrictive value in the lineage.
* min - the greatest value in the lineage is taken except at the root of a new slice where zero is assumed.
* max - the minimum value in the lineage.  May be impacted by SUBSETTED rules of [resource redaction](https://github.com/chrisgrenz/FHIR-Primer/wiki/Predictable-Resource-Redaction), [GF#8806](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=8806)
* pattern[x] - may be replaced by a compatible fixed[x].
* minValue[x]
* maxValue[x]
* maxLength
* mustSupport
* binding - may be converted to aggregate by [GF#9195](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=9195&start=0) or its descendants.

## Special Handling ##
* slicing
* type
