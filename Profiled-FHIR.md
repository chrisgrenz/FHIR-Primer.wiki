Profiled FHIR has been hinted at since early in the FHIR publication process.  We propose the following:

1. Implement distinct MIME types for profiled FHIR to differentiate this representation from unprofiled FHIR documents:
 * application/xml+fhir+profiled
 * application/json+fhir+profiled
1. The standard XML/JSON conversion rules apply to profiled FHIR
1. Profiled FHIR will match un-profiled FHIR except:
 1. Named slices will be promoted to first class elements using the element name.
 1. Extensions will be "collapsed" into a single element rather than the current extension+value[x] pair

## Un-Profiled Example ##

```.xml
<Patient>
	<extension url="http://example.com/fhir/SD/patient-precaution">
		<valueBoolean value="false" />
	</extension>
	<telecom>
		<system value="phone"/>
		<value value="(404)999-8888"/>
		<use value="home"/>
	</telecom>
	<telecom>    
		<system value="phone"/>
		<value value="(404)123-4445"/>
		<use value="mobile"/>
	</telecom>
</Patient>
```

With this profile:
```.xml
	<element>
		<path value="Patient.extension" />
		<name value="precaution" />
		<label value="Patient Contact Precautions Code" />
		<type>
			<profile value="http://example.com/fhir/SD/patient-precaution" />
		</type>
	</element>
	<element>
		<path value="Patient.extension.value[x]" />
		<name value="precaution.value[x]" />
		<type>
			<code value="boolean" />
		</type>
	</element>
	<element>
		<path value="Patient.telecom" />
		<slicing>
			<discriminator value="use" />
			<discriminator value="system" />
			<rules value="open" />
		</slicing>
	</element>
	<element>
		<path value="Patient.telecom" />
		<name value="homePhone" />
		<label value="Patient Home Phone Number" />
	</element>
	<element>
		<path value="Patient.telecom.system" />
		<name value="homePhone.system" />
		<fixedCode value="phone" />
	</element>
	<element>
		<path value="Patient.telecom.use" />
		<name value="homePhone.use" />
		<fixedCode value="home" />
	</element>
	<element>
		<path value="Patient.telecom" />
		<name value="cellPhone" />
		<label value="Patient Cell Phone Number" />
	</element>
	<element>
		<path value="Patient.telecom.system" />
		<name value="cellPhone.system" />
		<fixedCode value="phone" />
	</element>
	<element>
		<path value="Patient.telecom.use" />
		<name value="cellPhone.use" />
		<fixedCode value="mobile" />
	</element>

```

Becomes:
```.xml
<Patient>
	<precaution value="false" />
	<homePhone>
		<system value="phone"/>
		<value value="(404)999-8888"/>
		<use value="home"/>
	</homePhone>
	<cellPhone>    
		<system value="phone"/>
		<value value="(404)123-4445"/>
		<use value="mobile"/>
	</cellPhone>
</Patient>
```