# Conformance

The FHIR specification describes a set of resources and several different frameworks for exchanging resources between different systems. Because of its general nature and wide applicability, the rules made in this specification are fairly loose. As a consequence, this specification allows that different applications might not be able to interoperate because of how they use optional features. Applications claiming conformance to this specification make the claim in respect of a specific exchange framework, and in regard to specific details about their usage of those frameworks and resource contents.

Applications claim conformance to one (or more) of the following exchange frameworks:

- "RESTful FHIR": the RESTful API (link data layer)
- "FHIR messaging": Message based exchange (events that allows or requiere messages as interoperability framework)
- "FHIR documents": Document based exchange (events that allows or requiere documents as interoperability framework)

The conformance layer itself is implemented using the following key resources:

- Value Set: _Defines a set of coded values (see "Using Codes" for more details)_
- StructureDefinition: _Makes rules about how a resource (or type) and its data elements are used in a particular context, including defining how extensions are used. A structure definition references value sets for the coded elements in a resource_
- CapabilityStatement: _A statement of the kinds of resources and operations provided and/or consumed by an application. The Capability Statement references profiles to describe specific use of resources by the application_
- Implementation Guide:	_A single coherent collection of capability statements, profiles, extensions, value sets, and documentation describing a set of interoperable applications_