While there are a number of options for representation based patching of resources (JSON-Patch or XML-Patch), representation based patching doesn't leverage the FHIR type system and profiling to govern the PATCH.

We've implemented a PATCH approach that does.  Here's the rules:

1. The client MUST specify a profile to be used in the PATCH (the "PATCH profile"). Currently, this may either by via meta.profile (if unambiguous) or via and explicit query parameter.
1. The POSTed resource MUST be valid according to the PATCH profile.
1. The contents of the POSTes resource are then merged with the existing resource as follows:
 1. Elements present (allowed) by the PATCH profile but not provided in the POSTed resource are interpreted as a DELETE.
 1. Single element elements provided are replaced.  So Patient.gender is replaced directly.
 1. 