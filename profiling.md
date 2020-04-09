# Profiling FHIR 

The base FHIR specification (this specification) describes a set of base resources, frameworks and APIs that are used in many different contexts in healthcare. However, there is wide variability between jurisdictions and across the healthcare ecosystem around practices, requirements, regulations, education and what actions are feasible and/or beneficial.

For this reason, the FHIR specification is a "platform specification" - it creates a common platform or foundation on which a variety of different solutions are implemented. As a consequence, this specification usually requires further adaptation to particular contexts of use. Typically, these adaptations specify:

- Rules about which resource elements are or are not used, and what additional elements are added that are not part of the base specification
- Rules about which API features are used, and how
- Rules about which terminologies are used in particular elements
- Descriptions of how the Resource elements and API features map to local requirements and/or implementations

Note that because of the nature of the healthcare ecosystem, there may be multiple overlapping sets of adaptations by healthcare domain, by country, by institution, and/or by vendor/implementation.

FHIR defines a cascade of artifacts for this purpose:

|Artifact|Description|
|--------|-----------|
|Implementation Guide (IG)|A coherent and bounded set of adaptations that are published as a single unit. Validation occurs within the context of the Implementation Guide
|Package|A group of related adaptations that are published as a group within an Implementation Guide 
|Conformance Resource|A single resource in a package that makes rules about how an implementation works. These are described below
|Profile|A set of constraints on a resource represented as a structure definition with kind = constraint	

The verb 'profile', or 'profiling', is used to describe the process of creating a profile.

# Conformance Module 

The Conformance Module represents metadata about the datatypes, resources and API features of the FHIR specification and can be used to create derived specifications.

- CapabilityStatement
- StructureDefinition
- OperationDefinition
- SearchParameter
- CompartmentDefinition
- ImplementationGuide
- ElementDefinition (datatype)
- Full profiling details
- Detailed conformance rules
5.0.1 Introduction 
The core FHIR specification describes a set of resources, frameworks and APIs that are used in many different contexts in healthcare. However, there is wide variability between jurisdictions and across the healthcare ecosystem around practices, requirements, regulations, education and what actions are feasible and/or beneficial.

For this reason, the FHIR specification is a "platform specification" - it creates a common platform or foundation on which a variety of different solutions are implemented. As a consequence, this specification usually requires further adaptation to particular contexts of use.

Typically, these adaptations specify:

Rules about which resource elements are or are not used, and what additional elements are added that are not part of the base specification
Rules about which of FHIR's RESTful API, messaging and document features are used, and how
Rules about which terminologies are used in particular elements
Descriptions of how the Resource elements and API features map to local requirements and/or implementations