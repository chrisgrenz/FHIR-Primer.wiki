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
* 

## Aggregating Elements ##
These are arrays that are accumulated up the refines lineage.

* code
* 

## Overwriting Elements ##
Element take the value of the profile closest in lineage to the profile being snapshot.  In the case of values prefixed with "...", the resulting value is the closest value without a "..." prefix concatenated by all children values with "...".

* label
* short
* definition
* comment
* requirements

## Special Elements ##

* slicing