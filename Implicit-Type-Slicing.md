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

clearly pointing out that the type name from the path is not considered when parsing the profile.

I propose the following clarifications:

1. A type choice element must remain in the profile snapshot as-is and will be interpreted as applying to all instances of the element regardless of type.
1. Limits to the acceptable list of types must be applied to the original "[x]" element as this is where the list of acceptable types is defined.  The inclusion of a type specific path (such as "Patient.deceasedBoolean") shall not be interpreted as constraining allowed types.
1. Type choice elements are treated as being implicitly sliced by type with the slice names that are displayed in the standard documentation (e.g. deceasedBoolean is the boolean slice of deceased[x]).
1. Constraints applied to a named type slice apply only to instances of that type.  For instance, an element in a profile with name "deceasedBoolean" constrains only boolean instances of the deceased[x] element.
1. Paths to the type slices may directly use the type slice name.   In other words, these elements are to be treated as identical and may not both appear in a single profile:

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

In either cases, the generated identity for the element SHALL be: `Patient.deceased[x]:deceasedBoolean`

This proposal maintains consistency with the standard in the following ways:

1. The root element (the [x] element) remains and continues to apply to all instances of the element regardless of type.
1. Element paths (e.g. the [x] path) that appear in the base definition will continue to appear unaltered in the constraint profiles.
1. Constraint of acceptable types happens via modification of the type list where it is defined (the [x] element) with no additional implicit knowledge needed.
1. User-defined names for type slices needn't be created increasing clarity for all.  E.g. the name for the boolean slice is deceasedBoolean *always* and not some user-defined name.
1. Normal slice handling/validation can be applied to all type-choice elements with profile constraints.

Special handling that remains:

1. Slice names for type choice elements are reserved.
1. Types for slices are implied (deceasedBoolean has one type: boolean).
1. Alternate forms for path vs. path+name are acceptable.

Once clarified, the snapshot for:

```.xml
<element>
	<path value="Patient.deceasedBoolean"/>
	<min value="1"/>
</element>
```

can be unambiguously generated as:

```.xml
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
