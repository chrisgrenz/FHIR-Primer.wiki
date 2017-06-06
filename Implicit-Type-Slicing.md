UPDATE: [GF#12259](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12259) closes this issue and will be included in STU4.

* value[x] elements are implicitly sliced by type. This slicing is immutable (a differential cannot declare a <slicing> on a value[x] element).
* An element with path:id of elementType (e.g. id of `Patient.deceased[x]:deceasedBoolean`) is a constraint only on the type named and has no impact on other types.
* Limiting what types are acceptable may only be accomplished by limiting the type list on the value[x] element.
* The path element must retain the value[x] form (e.g. `<path value="Patient.deceased[x]" />`) when referring to the typed slices (e.g. `<element id="Patient.deceased[x]:deceasedBoolean">`).  sliceName in type slices should use the appropriate typed form (e.g. `<sliceName value="deceasedBoolean">`).

***
# Examples and Guidance Following [GF#12259](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12259)

### Limiting Allowable Types ###
In all versions, limiting a value[x] element to a single type (here "boolean" only).  Limit types in this way works in all STUs and is consistent across them.

```.xml
<differential>
    <element>
        <path value="Patient.deceased[x]"/>
        <type><code value="boolean" /></type>
    </element>
</differential>
```

### Constraining a Single Type ###
In STU4 it is now clear that value[x] elements have implicit (pre-existing) type slices.  To constrain a single type, simply refer to that slice.  In this example, all boolean type instances of deceased[x] must be "true".

```.xml
<differential>
    <element id="Patient.deceased[x]:deceasedBoolean">
        <path value="Patient.deceased[x]"/>
        <sliceName value="deceasedBoolean" />
        <fixedBoolean value="true" />
    </element>
</differential>
```

### Backwards Compatibility Issues ###
Prior to [GF#12259](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12259), interpretations of type slicing differed.  These are my suggestions on how to interpret differential elements with a type named path, e.g. `<path value="Patient.deceasedBoolean" />.  Implementers have 2 general options:

#### Option 1 - STU4+ Handling
Interpret the type named path as a shorthand for the STU4+ handling.  In this case:

```.xml
<differential>
    <element>
        <path value="Patient.deceasedBoolean"/>
    </element>
</differential>
```

is equivalent to 

```.xml
<differential>
    <element id="Patient.deceased[x]:deceasedBoolean>
        <path value="Patient.deceased[x]" />
        <sliceName value="deceasedBoolean"/>
    </element>
</differential>
```

and makes no statement about the deceased[x] element or the deceasedDateTime slice. This interpretation is consistent with the current guidance.

#### Option 2 - Exclusive type interpretation ###
The other option was chosen by some implementers in STU3 and prior with some inconsistencies in implementation (what led to this clarification).  In this option, 

```.xml
<differential>
    <element>
        <path value="Patient.deceasedBoolean"/>
    </element>
</differential>
```

is equivalent to 

```.xml
<differential>
    <element id="Patient.deceased[x]>
        <path value="Patient.deceased[x]" />
        <type><code value="boolean"/></type>
    </element>
</differential>
```

meaning that the presence of a type named element makes the element exclusive to that type and any constraints applied apply to all instances of that element (since they're all now of the single type).  To achieve constraints on each of multiple types, an explicit slicing must be declared on deceased[x] with the @type discriminator.

The presence of the @type special discriminator points to this interpretation, and implementers may choose this option as a result. However, since this is a rather corner case in profiling at this point, the implementer must consider current art vs. future compatibility when making their choice.

# Historical Context

In FHIR elements may be defined using a type choice; the element is named with a "[x]" suffix and the possible type expansions of the element are listed.  This can be seen in the [Patient resource's](http://hl7.org/fhir/patient.html#resource) deceased[x] element.

In the DSTU1+ profile for Patient, this element definition is included:

```.xml
<element>
	<path value="Patient.deceased[x]"/>
	<short value="Indicates if the individual is deceased or not"/>
...snip...
	<min value="0"/>
	<max value="1"/>
	<type>
		<code value="boolean"/>
	</type>
	<type>
		<code value="dateTime"/>
	</type>
...snip...
</element>
```

In constraint profiles, a profiler may choose to constrain this element either as a type choice (changing cardinality for instance) or may choose to focus on one or the other type.  How this happens is where the clarity is compromised.

Today, adding this element to a differential is legal in the reference implementation (as accessed 10-Oct-2016 at http://fhir3.healthintersections.com.au/open):

```.xml
<element>
	<path value="Patient.deceasedBoolean"/>
	<min value="1"/>
</element>
```

Based on discussions with the core team, some expect this to remove deceased[x] from the snapshot in place of deceasedBoolean and/or limit the type list to only boolean.  However, the reference implementation produces this snapshot element:

```.xml
<element id="Patient.deceased[x]">
	<path value="Patient.deceased[x]"/>
	<short value="Indicates if the individual is deceased or not"/>
...snip...
	<min value="1"/>
...snip...
	<type>
		<code value="boolean"/>
	</type>
	<type>
		<code value="dateTime"/>
	</type>
...snip...
</element>
```

This implies that using `deceasedBoolean` as the path has no effect on the type constraint.  In fact, this is currently allowed:

```.xml
<element id="Patient.deceasedBoolean">
	<path value="Patient.deceasedBoolean" />
	<min value="1" />
	<type>
		<code value="dateTime"/>
	</type>
</element>
```

and produces:

```.xml
<element id="Patient.deceased[x]">
	<path value="Patient.deceasedDateTime"/>
...snip...
	<min value="1"/>
...snip...
	<type>
		<code value="dateTime"/>
	</type>
</element>
```

clearly pointing out the lack of clarity when interpreting the standard.

## Proposal

I propose the following:

1. Type choice elements (e.g. element[x]) will remain in the snapshot with the identical path and will be interpreted as applying to all instances of the element regardless of type (as it does in the base definition).
1. Limits to the acceptable list of types must be applied to the original "[x]" element by restating the type list for that element.  The inclusion of a type specific path (such as "Patient.deceasedBoolean") shall not be interpreted as constraining allowed types.
1. Type choice elements are treated as being implicitly sliced by type with the slice names that are displayed in the standard documentation (e.g. deceasedBoolean is the boolean slice of deceased[x]).
1. Constraints applied to a named type slice apply only to instances of that type.
1. Paths to the type slices may directly use the type slice name.   In other words, these elements are to be treated as equivalent and may not both appear in a single profile:

```
<element>
	<path value="Patient.deceasedBoolean" />
```

and

```
<element>
	<path value="Patient.deceased[x]" />
	<name value="deceasedBoolean" />
```

In either case, the generated identity for the element SHALL be: `Patient.deceased[x]:deceasedBoolean`

## Impact to Implementers

This proposal maintains consistency with the standard in the following ways:

1. Element[x] as defined in the base remains as a path in all profiles and continues to apply to all instances of the element regardless of type.
1. Limiting acceptable types happens as per usual, by restating the type list on the element[x].
1. Type specific slice names are mandated and consistent with what is published on the resource page. Here, the name of the boolean slice is (and must be) deceasedBoolean, not some user defined name.
1. Normal slice handling/validation can be applied to all type-choice elements with profile constraints.

Special handling that remains:

1. Slice names for type choice elements are reserved.
1. Types for slices are inferred from the slice name (the deceasedBoolean element has one type: boolean).
1. Alternate forms for path vs. path+name are acceptable.

Once clarified, the snapshot for differential:

```.xml
<element>
	<path value="Patient.deceasedBoolean"/>
	<min value="1"/>
</element>
```

can be unambiguously generated as:

```.xml
<!-- No change to deceased[x] -->
<element id="Patient.deceased[x]">
...snip..
	<path value="Patient.deceased[x]" />
	<min value="0" />
	<max value="1" />
	<type>
		<code value="boolean"/>
	</type>
	<type>
		<code value="dateTime"/>
	</type>
	...snip...
</element>
<element id="Patient.deceased[x]:deceasedBoolean">
	<path value="Patient.deceased[x]" />
	<name value="deceasedBoolean" />
	<min value="1" />
	<max value="1" />
	<type>
		<code value="boolean"/>
	</type>
...snip...
</element>
```

# Compare the Approaches

## Scenario 1
_Limit to boolean type, and make the element mandatory._

#### Implicit Type Slice
Also valid in explicit type slice system.

```.xml
    <element>
      <path value="Patient.deceased[x]" />
      <min value="1" />
      <type>
        <code value="boolean" />
      </type>
    </element>
```

#### Explicit Type Slice

```.xml
    <element>
      <path value="Patient.deceasedBoolean" />
      <min value="1" />
    </element>
```
## Scenario 2
_Label boolean type differently than datetime type, and disallow asserting of "not deceased"_

#### Implicit Type Slice

```.xml
    <element>
      <path value="Patient.deceasedBoolean" />
      <label value="Conveys knowledge of patient's death when death date is unknown." />
      <fixedBoolean value="true" />
    </element>
    <element>
      <path value="Patient.deceasedDateTime" />
      <label value="Date on which patient died." />
    </element>
```

#### Explicit Type Slice
Note: deathFlag and deathDate names could be set to any value.  Path for type slices may be deceased[x] or use the type form (deceasedBoolean).

```.xml
    <element>
      <path value="Patient.deceased[x]" />
      <slicing>
        <discriminator value="@type" />
        <rules value="open" />
      </slicing>
    </element>
    <element>
      <path value="Patient.deceased[x]" />
      <name value="deathFlag" />
      <label value="Conveys knowledge of patient's death when death date is unknown." />
      <fixedBoolean value="true" />
      <type>
        <code value="boolean" />
      </type>
    </element>
    <element>
      <!-- [x] form or type form acceptable as path -->
      <path value="Patient.deceasedDateTime" />
      <name value="deathDate" />
      <label value="Date on which patient died." />
      <type>
        <code value="datetime" />
      </type>
    </element>
```