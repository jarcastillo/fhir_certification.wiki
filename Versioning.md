This FHIR specification is one in a series of publications of the FHIR specification . There have been previous releases, and there will be subsequent releases. Each release (or "version") introduces new features, and changes from the previous releases.

Implementers should be familiar with the kind of changes that can be made, and the change processes that apply - see the FHIR Version Management Policy for further information

Ongoing change to the specification means that implementers must be able to determine which version is in use in their context and implement accordingly.

There are 3 ways to determine the version of FHIR in use:

- The fhirVersion element in the applicable CapabilityStatement
  Whenever resources are exchanged, the applicable FHIR version applies to the entire interaction, not just the resources. The semantics of the mime types, the RESTful URLs, the search parameters, and the overall interaction are bound to a particular FHIR version. The resource versions must be consistent with the overall interaction.

  Note that there are related places where the FHIR version in use can also be stated, and these may be consulted at different points in the development cycle in place (or as well as) CapabilityStatement.fhirVersion:

  - ImplementationGuide.fhirVersion: specifies which FHIR versions(s) apply for a particular solution. This may imply a particular version for a server, or an exchange
  - StructureDefinition.fhirVersion: may specify which version a resource conforms to - or, at least, what version it should be expected to conform to

- The fhirVersion parameter on the MIME-type that applies to the resource
  The most common strategy for handling change between versions of FHIR is to use different end-points for different versions. e.g. http://acme.com/fhir/r2 and http://acme.com/fhir/r3. However, this can be problematic because it means that the same record has a different identity depending on the version of FHIR in use - though this can also be useful; it depends on the context.

  A server can support multiple versions on the same end-point, if the client specifies which version to support using the fhirVersion mime type parameter:
  ```
  GET [base]/metadata
  Accept: application/fhir+json; fhirVersion=3.0
  ```
  This is a request to return the CapabilityStatement for the server's support of FHIR Release 3. The client will know that the server doesn't support R3 if it gets an error in return, or if the capability statement that comes back has a different fhirVersion (which would mean that the server does not support the fhirVersion parameter).
  
- Specifying a version specific profile on the resource itself  
  There are some circumstances where applications handle 'naked' resources - that is, resources where there is no wrapping envelope to carry a mimetype version parameter, nor any suitable parallel location to store the version. The most obvious circumstance is when resources are stored in files, though this may arise in other circumstances due to (legacy) application or protocol design.

  When there's no other alternative, the version has to be in the resources itself, and applications reading the resource have to scan the resource to determine the version and then read the resource as the correct version.

  In these cases where the version must be placed in the resource itself, this is done by indicating that the resource conforms to specific version in meta.profile:
  ```
  {
    "resourceType" : "Patient",
    "meta" : {
    "profile" : ["http://hl7.org/fhir/3.0/StructureDefinition/Patient"]
    }
  }
  ```
  
  This technique can be used with all versions of FHIR, including R2 and R3