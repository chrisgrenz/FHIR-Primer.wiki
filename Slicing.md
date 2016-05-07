# Named Slices

## Fixed Slices
The most straightforward way to create a named slice - fix the value of the discriminator element using fixed[x].

```.xml
<!-- Declare the slicing -->
<element>
	<path value="Patient.identifier" />
	<slicing>
		<discriminator value="system" />
		<rules value="open" />
	</slicing>
</element>
<!-- Fix the value of the discriminator to define the slice -->
<element>
	<path value="Patient.identifier.system" />
	<name value="mdm.system" />
	<fixedUri value="http://example.com/fhir/localsystems/PATIENT-ID-MDM" />
</element>
```

## Slice by Extension

??HOW??

## Slice by Profile

```.xml
<!-- Declare the slicing -->
<element>
	<path value="Patient.identifier" />
	<slicing>
		<discriminator value="@profile" />
		<rules value="open" />
	</slicing>
</element>
<!-- Define a slice -->
<element>
	<path value="Patient.identifier" />
	<name value="mdmId" />
	<label value="Master Patient Id" />
	<type>
		<code value="Identifier" />
		<profile value="http://example.com/fhir/SD/patient-mdm-id" />
	</type>
</element>
```

This slice then refers to the profile `http://example.com/fhir/SD/patient-mdm-id` in which I can use the entire variety of constraints to specialize the slice.

Or, just fix a value there:

```.xml
<element>
	<path value="Element.system" />
	<min value="1" />
	<fixedUri value="http://example.com/fhir/localsystems/PATIENT-ID-MDM" />
</element>
```

# Anonymous Slices

