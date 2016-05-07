Consider a profile where:
* identifier is sliced by system.  One slice is named "mrn".
* extension is (as always) sliced by url with a named slice for "issuingSite"
* issuingSite is required for mrn, but not for any other slice (or an identifier not matching any slice).

The differential section of the profile:

```.xml
<differential>
	<element>
		<path value="Patient.identifier" />
		<slicing>
			<discriminator value="system" />
			<rules value="open" />
		</slicing>
	</element>
	<element>
		<path value="Patient.identifier.extension" />
		<slicing>
			<discriminator value="url" />
			<rules value="open" />
		</slicing>
	</element>
	<!-- The "vanilla" extension definition. Applies to *all* instances of extension with this url. -->
	<element>
		<path value="Patient.identifier.extension" />
		<name value="issuingSite" />
		<type>
			<code value="Extension" />
			<profile value="http://example.com/fhir/StructureDefinition/patient-identifier-issuing-site" />
		</type>
	</element>
	<element>
		<path value="Patient.identifier" />
		<name value="mrn" />
		<label value="Medical Record Number" />
	</element>
	<!-- The slice specific extension definition. Applies *only* to mrn identifiers. -->
	<element>
		<path value="Patient.identifier.extension" />
		<name value="mrn-issuingSite" />
		<min value="1" />
		<type>
			<code value="Extension" />
			<profile value="http://example.com/fhir/StructureDefinition/patient-identifier-issuing-site" />
		</type>
	</element>
	<element>
		<path value="Patient.identifier.system" />
		<name value="mrn.system" />
		<min value="1" />
		<fixedUri value="http://example.com/fhir/localsystems/PATIENT-ID-MRN" />
	</element>
</differential>
```