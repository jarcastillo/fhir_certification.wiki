# Apuntes Principales

FHIR (Fast Healthcare Interoperability Resources) is designed to enable information exchange to support the provision of healthcare in a wide variety of settings. The intended scope of FHIR is broad, covering human and veterinary, clinical care, public health, clinical trials, administration and financial aspects.

1. FrameWork:
   - FHIR is based on "Resources" which are the common building blocks for all exchanges. Resources are an instance-level representation of some kind of healthcare entity.
2. All resources have:
   - A URL that identifies the resource
   - Common metadata
   - A human-readable XHTML summary
   - A set of defined data elements - a different set for each type of resource
   - An extensibility framework to support variation in healthcare
3. FHIR specification.
   - describes a set of resources: that is, a set of resource types that describe the set of resource instances that can actually be exchanged. The term 'Resource' is sometimes used without clarifying whether it specifically refers to types or instances - the context of use makes this clear. Resources Instance (like object of a class -Ej. Patient Resource)
4. URL & Identities
   - All resources may have a URL that identifies the resource and specifies where it was/can be accessed from. If the resource is accessed via the FHIR RESTful API then the URL for the resource is [base]/[resourceType]/[id] where the resourceType and id come from the resource. 
5. Interactions_ FHIR provides a REST API with a set of interactions (more used but not all):
   - Create = POST https://example.com/path/{resourceType}
   - Read = GET https://example.com/path/{resourceType}/{id}
   - Update = PUT https://example.com/path/{resourceType}/{id}
   - Delete = DELETE https://example.com/path/{resourceType}/{id}
   - Search = GET https://example.com/path/{resourceType}?search parameters...
   - History = GET https://example.com/path/{resourceType}/{id}/_history
   - Transaction = POST https://example.com/path/ (POST a transaction bundle to the system)
   - Operation = GET https://example.com/path/{resourceType}/{id}/${opname}
6. Versions:
   - FHIR Version: Standar Version DSTU, STU, R4 .. (CapabilityStatement Resource)
   - Resource Version: Any changes over the resource itself (3 leves of Tracking changes)
     1. Versioning and .meta.version are not supported (and usually, .meta.lastUpdated is not supported either)
     2. Versioning and the VersionId meta-property are supported, but a history of old versions is not kept.
     3. Versioning and the VersionId meta-property are supported, and a history of old versions is available
   - Business version: Content Version
