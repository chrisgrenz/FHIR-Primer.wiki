Questions for FHIR team:

## Identification of elements [element id change request](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=9843&start=0)
Considerations:

1. [Types importing names](https://github.com/chrisgrenz/FHIR-Primer/wiki/Type-Profiling) (sharing type profiles with slices)
1. [Slice within Slice](https://github.com/chrisgrenz/FHIR-Primer/wiki/Slice-within-Slice-DSTU2)
 * Ordering of elements has meaning
 * ONLY a single slice definition should quality per instance

## Slicing

1. Slice by Extension
1. [Anonymous Slices](https://github.com/chrisgrenz/FHIR-Primer/wiki/Slicing#anonymous-slices)
 * Equivalence of complex types

## Type Equivalence/Sorting

1. Complex type sorting
1. Anonymous Slices

## Type System

1. Snapshot generation
 * Element lineage (what refines what). [Proposal](https://github.com/chrisgrenz/FHIR-Primer/wiki/Snapshots-Determining-Refines) here.
 * Merge rules for elements of elementdefinition.  See [Ewout's](https://github.com/ewoutkramer/strucdefdoc/wiki/SD's-expressing-constraints), [Grahame's](http://wiki.hl7.org/index.php?title=FHIR_Typing_System), and [Chris's](http://stackoverflow.com/questions/34183525/in-fhir-structuredefinitions-profiles-how-do-elements-aggregate-into-a-snapsho).