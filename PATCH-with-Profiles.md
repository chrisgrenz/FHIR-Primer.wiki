_Updated for STU3 with PATCH support_

With the STU3 release, FHIR [supports 3 patch flavors](http://hl7.org/fhir/http.html#patch): JSON-Patch, XML-Patch, and FHIRPath/Fluentpath patch. The first two are document path based patching and don't leverage the FHIR type system and profiling to govern the PATCH; they simply manipulate the representation prior to update.  FHIRPath patch supports grammar specific to the FHIR metamodel but also relies primarily on path defined delta operations.

These approaches have value and could be added as a facade to any server, accessible using content negotiation with acceptable MIME types for the patch directive (the PATCH body).

What this approach does not consider are these use cases/scenarios:

1. An API contract for a specific server/client/user context may be some policy limited set of elements, and currently, the server may return this redacted resource to client silently.  A client updating the resource based on this redacted form will take into account only what it is given, and a server applying the update will need to determine how to handle the update.
1. Policy may greatly limit the rights of a client to update only some elements of a record.  Current PATCH would allow the client to be specific about the update, but the specificity would not be in FHIR profile semantics but in document path form (e.g. `Patient.identifier:ssn` vs. `/Patient/identifier[type.coding.system.@value="http/.../ssn"]`), ignoring the important abstraction powers of profiling.  This is part of a larger issue of limited policy communication between server and client.
1. While possible, constructing patch documents is significantly more complex than returning a modified version of a resource. Light clients will need additional code and/or libraries to do this practically and properly.

## Design Goals ##
1. A client may write a resource with the elements of which it is aware (as relayed to it by the server), the server merging the elements into the resource in a predictable way.
1. The resulting resource is valid according to the profiles asserted by the client (in the meta.profile section of the PATCHed resource).  I.e. the client cannot create a merged result not in line with its expectations.

## PATCH with Profile Rules ##

Definitions: "Hard" valid means valid as currently defined - required elements present and disallowed elements not present. "Soft" valid means that the resource could be successfully [redacted](https://github.com/chrisgrenz/FHIR-Primer/wiki/Predictable-Resource-Redaction) to a form that would be "hard" valid.

1. The client MUST specify a profile to be used in the PATCH (the "PATCH profile").  This may either by via meta.profile (if unambiguous) or via an explicit query parameter.
1. The PATCH resource provided MUST be "hard" valid according to the PATCH profile.
1. The contents of the PATCH resource are then merged with the existing resource as follows:
    1. Elements present (allowed) by the PATCH profile but not provided in the PATCHed resource are interpreted as a DELETE.  I.e. if the client is aware of the element and does NOT provide it, it has intentionally removed the element.
    1. Single element elements provided are replaced.  E.g. Patient.gender would be replaced directly.
    1. Lists (arrays) of elements not part of a named slice are replaced in their entirety.  This applies to both repeating elements without a slicing discriminator and to sliced element instances not part of a named slice.
    1. The list of profiles in meta.profile are merged from the existing and patched resource (see re-validation below).
1. Following the merge, the resource is re-validated against:
    1. The PATCH profile - must be "soft" valid, e.g. the server must be able to return a resource redacted to match the specified profile.
    1. All profiles in the combined meta.profile list. Only "hard" valid profiles remain in the meta.profile list. Profiles not at least "soft" valid from the PATCH resource are errors; the server guarantees the merged document conforms to all claims made by the client.

# Examples #

* [Non-repeating Elements](#non-repeating-elements) (e.g. Patient.gender)
* [Non-Discriminated Lists](#non-discriminated-lists) - repeating elements with slicing.discriminator defined
* [Removing an Element](#removing-an-element) - client directed deletion of an element

## The Original Resource ##

The is the existing resource for all examples.

A valid Patient resource that also conforms to other profile(s).

```.xml
<Patient xmlns="http://hl7.org/fhir">
	<meta>
		<!-- Snip versionId, lastUpdated, etc. -->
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

## Non Repeating Elements ##
See [the original resource](#the-original-resource) for the pre-PATCH state.

### The PATCH Profile ###
Remove (max=0) everything except gender.  A conformant document can contain nothing more than gender (and meta).

```.xml
<url value="http://example.com/fhir/SD/patient-gender-only" />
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

### The PATCH Document ###
Conformant to the above "patient-gender" profile and PATCHed using the same.

```.xml
<Patient xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://example.com/fhir/SD/patient-gender-only" />
    </meta>
    <gender value="other"/>
</Patient>
```

### The Result ###
ONLY the change to gender applied.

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
	<gender value="other"/>
	<birthDate value="1963-12-26"/>
</Patient>
```

## Non-Discriminated Lists ##
See [the original resource](#the-original-resource) for the pre-PATCH state.

Includes repeating elements without a discriminator and all non-named slices of a discriminated element.

### The PATCH Profile ###
Set everything max=0 except telecom, with NO slicing on telecom:

```.xml
<url value="http://example.com/fhir/SD/patient-telecom-only" />
<differential>
	<element>
		<path value="Patient.implicitRules" />
		<max value="0" />
	</element>
...etc. setting everything else to max=0 ...
	<!-- No change to telecom -->
</differential>
```

### The PATCH Document ###
Conformant to the above PATCH profile and PATCHed using the same.

```.xml
<Patient xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://example.com/fhir/SD/patient-telecom-only" />
    </meta>
    <telecom>
	<system value="email"/>
	<value value="my.new@email.com"/>
	<use value="work"/>
    </telecom>    
</Patient>
```

### The Result ###
All telecoms are replaced with the list provided (a single item).

```.xml
<Patient xmlns="http://hl7.org/fhir">
	<meta>
		<!-- Assume versionId, lastUpdated, etc. -->
		<profile value="http://hl7.org/fhir/StructureDefinition/Patient"/>
		<profile value="http://example.com/fhir/SD/my-patient-profile"/>
	</meta>
	<telecom>
		<system value="email"/>
		<value value="my.new@email.com"/>
		<use value="work"/>
	</telecom>
	<!-- NOTE that pager is now removed since the ENTIRE telecom list was being replaced (no discrimination). -->    
	<gender value="female"/>
	<birthDate value="1963-12-26"/>
</Patient>
```

## Removing an Element ##
See [the original resource](#the-original-resource) for the pre-PATCH state.

### The PATCH Document ###
Conformant to the above PATCH profile (no discriminator) and PATCHed using the same.

```.xml
<Patient xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://example.com/fhir/SD/patient-telecom-only" />
    </meta>
</Patient>
```

### The Result ###
Telecom entirely removed since the client was aware of the element (it was included in the profile) and didn't provide.

```.xml
<Patient xmlns="http://hl7.org/fhir">
	<meta>
		<!-- Assume versionId, lastUpdated, etc. -->
		<profile value="http://hl7.org/fhir/StructureDefinition/Patient"/>
		<profile value="http://example.com/fhir/SD/my-patient-profile"/>
	</meta>
	<!-- ALL telecoms are removed since the client knew about telecom (it was in the profile) and didn't provide. -->
	<gender value="female"/>
	<birthDate value="1963-12-26"/>
</Patient>
```

## Discriminated List ##
Same scenario WITH discriminated telecom.

### The PATCH Profile ###

### The PATCH Document ###

```.xml
<Patient xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://example.com/fhir/SD/patient-telecom-discriminated" />
    </meta>
</Patient>
```

### The Result ###
No-op since the client's payload doesn't match the discriminator values for the existing resources.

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
