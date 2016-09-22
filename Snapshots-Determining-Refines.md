When creating a snapshot, each element in the SD is the merge combination of a lineage of elements with a "refines" relationship with the element in question.

The refines element will be used to determine from where to source/accumulate elementdefinition attributes not provided in the differential.

In the case of a type profile being applied, these rules will run the refines lineage into that type profile (think extensions).  In this case, when determining the value of a non-aggregate element (label, definition, comment, etc.), the refines lineage will be followed for a new slice.  Otherwise, the "base" lineage will be followed (same rules as refines *except* the type profiling rules).

The general precedence:

1. [Newly applied type profiles apply first.](#applied-type)
1. [Match to the baseDefinition](#match-to-base) lineage.
1. [New specializations](#new-specializations) refine what they specialize.

In detail, the order of precedence in determines what "refines" a given element:

1. [_A New Type Profile_](#new-type-profile) - introducing a new type profile (e.g. extension profile)
1. [_The Root Element Rule_](#root-element-rule) - the "root" element of each profile refines the root element of the baseDefinition.
1. [_Element Id_](#element-id) - match the profile to its base ancestry by path/name
1. [_Type Profile in Parent_](#type-profile-in-parent) - when a parent (complex) element is type profiled
1. [_Child of Complex Type_](#complex-type-children) - non-profiled vanilla complex type children, e.g. Identifier.system
1. [_New Slice_](#new-slice) - a new named slice
1. [_Type specific version of [x]_](#type-specific-elementx) - elementCode refines element[x]
1. [_All [x]s refine Element_](#elementx-refines-element) - multi-typed elements by rule refine Element
1. [_New Element_](#new-element) - never before seen (specialization)

# Applied Type #

## New Type Profile ##
Any element may have a type profile applied to restrict the element beyond the "vanilla" type definition.  By far the most common use of this feature is to apply an Extension profile to a slice of extension.

When an element has a type profile applied, the type profile is most directly responsible for governing the element and its children (sub-elements).

![New Type Profile]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-LocalTypeProfile.png )

### New Type Example ###

The MRN type differential

```.xml
<element id="Identifier">
	<path value="Identifier" />
	<short value="A medical record number." />
</element>
```

Patient Differential

```.xml
...snip...
<element id="identifier">
	<path value="Patient.identifier" />
	<min value="1" />
	<type>
		<code value="Identifier" />
		<profile value="http://example.com/fhir/SD/patient-mrn-id" />
	</type>
</element>
...snip...
```

Patient Snapshot

```.xml
<element id="identifier">
	<path value="Patient.identifier" />
	<short value="A medical record number." />
	<min value="1" />
	<max value="*" />
	<base>
		<path value="Patient.identifier" />
		<min value="0" />
		<max value="*" />
	</base>
	<type>
		<code value="Identifier" />
		<profile value="http://example.com/fhir/SD/patient-mrn-id" />
	</type>
...snip mappings...
</element>
```

# Match to Base #

## Root Element Rule ##
The root element for the profile cannot be sliced, renamed, type profiled, and always has exactly one type.  The name of this element will either be "Element" (for types) or match the resource name (StructureDefintion.name).  As a result, it may not match any element by path/name in the baseDefintion.

Therefore, the "root element rule" states that the root element of a profile always refines the root element of the base definition.

![Root Element Rule]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-BaseElementRule.png )

## Element Id ##
After implementing element id as defined [here](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=9843&start=0), an element refines the element in the base definition lineage with the matching element id.

Matching on element id matches both sliced elements and non-sliced "vanilla" elements both within and above complex types.

![Element Id]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-ElementId.png )

## Type Profile in Parent ##
If a parent element has a profiled type (e.g. Patient.extension.value[x] where Patient.extension has type.profile set), then the refines should come from the type profile if possible.

Note, because element id is higher priority, the refines only jumps to the type if the element is newly specified.

![Type Profile in Parent]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-AncestorTypeProfile.png )

## Complex Type Children ##
Since elements are defined using complex types, the children of those types don't appear in the resource structure definitions.  When they appear in profiles, they refine elements from the type definition.

![Type Specific ElementX]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-ComplexTypeChild.png )

# New Specializations #

## New Slice ##
A newly created named slice introduces a novel element id when it introduces a new name.  These new slices refine what is sliced, either an un-sliced element or another slice in the case of a re-slice.

![New Slice]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-NewSlice.png )

## Type Specific Element[x] ##
Elements with multiple type options are represented in model as name[x] where [x] can be replaced by a type name in a resource instance. The type specific element (e.g. nameBoolean) can also be specified in a profile.  In this case, the type specific element refines the name[x] element.

![Type Specific ElementX]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-SpecifiedTypeForX.png )

## Element[x] refines Element ##
Since multi-type elements cannot refine a single type profile, they should refine the greatest common denominator of those types: Element.

![ElementX refines Element]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-ElementXRefinesElement.png )

## New Element ##
New elements (specializations) as defined by HL7 in the resource definitions refine their types.

![Type Specific ElementX]( https://github.com/chrisgrenz/FHIR-Primer/blob/master/media/Snapshot-NewElement.png )
