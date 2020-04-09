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

FHIR is a closed specification. The specification defines what is possible and required for those portions of an API or exchange framework that wish to declare themselves as FHIR conformant, and that includes exchange resources that conform to the documented requirements of this specification. 
**Conformance with this specification does not provide any guarantee of patient or data safety. However, choosing to not conform to this specification carries additional risk in two ways**:

- FHIR has been subject to a level of review and vetting unlikely to be received by any non-conformant variation; variations may result in introduction of undetected risks
- FHIR-like solutions (based on FHIR, but not conformant) may set expectations by trading partners which are not met due to the non-conformance of the system and these un-met expectations may also result in risk
Systems can only claim FHIR Conformance for functionality described in the applicable CapabilityStatement.

**Systems can only claim FHIR Conformance for functionality described in the applicable CapabilityStatement.**
  - Resource CapabilityStatement:
    A Capability Statement documents a set of capabilities (behaviors) of a FHIR Server for a particular version of FHIR that may be used as a statement of actual server functionality or a statement of required or desired server implementation. 


    The capability statement is a key part of the overall conformance framework in FHIR. It is used as a statement of the features of actual software, or of a set of rules for an application to provide. This statement connects to all the detailed statements of functionality, such as StructureDefinitions and ValueSets. This composite statement of application capability may be used for system compatibility testing, code generation, or as the basis for a conformance assessment

   Specifically, capability statements are used in one of three ways:

   - Instance:implementation must be present and software may be present
     In this scenario, the capability statement describes the capabilities of a deployed and configured solution available at a particular access point or set of access points. The statement describes exactly how to interface with that deployed solution and thus provides for a degree of self-configuration of software solutions.
   - Capability: implementation must be absent, software must be present
   - Requirements: implementation and software must be absent
