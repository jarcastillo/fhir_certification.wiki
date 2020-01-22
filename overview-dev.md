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