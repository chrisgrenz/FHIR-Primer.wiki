While there are a number of options for representation based patching of resources (JSON-Patch or XML-Patch), representation based patching doesn't leverage the FHIR type system and profiling to govern the PATCH; they simply manipulate the representation prior to update.

These approaches have value and could be added as a facade to any server, accessible using content negotiation with acceptable MIME types for the patch directive (the PATCH body).

However, if one wants to govern the PATCH process using the FHIR type system, we propose the following.

## Design Goals ##
1. A client may write a resource with the elements of which it is aware (and no more) without removing elements of which it is unaware (due to security or other considerations).
1. The resulting resource is valid according to the profiles asserted by the client (in the meta.profile section of the PATCHed resource).

## PATCH with Profile Rules ##

Definitions: "Hard" valid means valid as currently defined. "Soft" valid means that the resource could be successfully redacted to a form that would be "hard" valid.

1. The client MUST specify a profile to be used in the PATCH (the "PATCH profile"). Currently, this may either by via meta.profile (if unambiguous) or via and explicit query parameter.
1. The PATCHed resource MUST be "hard" valid according to the PATCH profile.
1. The contents of the PATCHed resource are then merged with the existing resource as follows:
 1. Elements present (allowed) by the PATCH profile but not provided in the PATCHed resource are interpreted as a DELETE.
 1. Single element elements provided are replaced.  So Patient.gender is replaced directly.
 1. Lists (arrays) of elements without discriminator are replaced in their entirety. This is the "undiscriminated list" rule.
 1. Discriminated lists (with slicing.discriminator) are replaced on a slice-to-slice basis.  So, if Patient.identifier is sliced by identifer.system, a PATCHed identifier will be matched/replaced to an identifier with the same system in the original resource.  IF there are more that one of a particular slice (e.g. 2 identifiers with the same system), the undiscriminated list rule applies.
1. Profiles in meta.profile are merged from the existing and patched resource (see re-validation below).
1. Following the merge, the resource is re-validated against:
 * The PATCH profile - must be "soft" valid, e.g. the server must be able to return a resource redacted to match the specified profile.
 * All profiles in the combined meta.profile list. Only "hard" valid profiles remain in the meta.profile list. Profiles not at least "soft" valid from the PATCHed resource are errors (the resulting resource MUST be "hard" valid when returned to the client using the PATCH profile).

# Examples #

## The Original Resource ##
A valid Patient resource that also conforms to other profile(s).

```.xml
<Patient xmlns="http://hl7.org/fhir">
	<meta>
		<!-- Assume versionId, lastUpdated, etc. -->
		<profile value="http://hl7.org/fhir/StructureDefinition/Patient"/>
		<profile value="http://example.com/fhir/SD/my-patient-profile"/>
	</meta>
	<telecom>
		<system value="email"/>
		<value value="testing.annet@example.com"/>
		<use value="work"/>
	</telecom>    
	<telecom>
		<system value="pager"/>
		<value value="(404)345-9876"/>
	</telecom>
	<gender value="female"/>
	<birthDate value="1963-12-26"/>
</Patient>
```

## The PATCH Profile ##
Remove (max=0) everything except gender.  A conformant document can contain nothing more than gender (and meta).

```.xml
<differential>
	<element>
		<path value="Patient.implicitRules" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.language" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.text" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.contained" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.extension" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.modifierExtension" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.identifier" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.active" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.name" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.telecom" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.birthDate" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.deceased[x]" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.address" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.maritalStatus" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.multipleBirth[x]" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.photo" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.contact" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.animal" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.communication" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.careProvider" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.managingOrganization" />
		<max value="0" />
	</element>
	<element>
		<path value="Patient.link" />
		<max value="0" />
	</element>
</differential>
```

## The PATCH Document ##
Conformant to the above "patient-gender" profile and PATCHed using the same.

```.xml
<Patient xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://hl7.org/fhir/StructureDefinition/Patient" />
    </meta>
    <gender value="other"/>
</Patient>
```

## The Result ##
ONLY the change to gender applied.

```.xml
<Patient xmlns="http://hl7.org/fhir">
	<meta>
		<!-- Assume versionId, lastUpdated, etc. -->
		<profile value="http://hl7.org/fhir/StructureDefinition/Patient"/>
	</meta>
	<telecom>
		<system value="email"/>
		<value value="testing.annet@example.com"/>
		<use value="work"/>
	</telecom>    
	<telecom>
		<system value="pager"/>
		<value value="(404)345-9876"/>
	</telecom>
	<gender value="other"/>
	<birthDate value="1963-12-26"/>
</Patient>
```

```