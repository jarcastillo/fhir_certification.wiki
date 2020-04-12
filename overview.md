# Apuntes principales

1. FHIR can be used as a stand-alone data exchange standard, but can and will also be used in partnership with existing widely used standards.
2. FHIR aims to simplify implementation without sacrificing information integrity. It leverages existing logical and theoretical models to provide a consistent, easy to implement, and rigorous mechanism for exchanging data between healthcare applications. 
3. FHIR has built-in mechanisms for traceability to the HL7 RIM and other important content models
4. Components of resources:
   - Metadata Set, Common to all
   - Readable Human part (Text Html)
   - A common way to define and represent them, building them from data types that define common reusable patterns of elements
5. Approach: The philosophy behind FHIR is to build a base set of resources that, either by themselves or when combined, satisfy the majority of common use cases.
6. FHIR modeling uses a composition approach. FHIR, specific use cases are usually implemented by combining resources together through the use of resource references, it is common that resources will be combined and tailored to meet use case specific requirements. Two special kinds of resources are used to describe how resources are defined and used
   - Capability Statement: describes the interfaces that an implementation exposes for exchange of data
   - StructureDefinition - provide additional rules that serve to constrain the optionality, cardinality, terminology bindings, data types and extensions defined in the resources used by the implementation
7. The Specification: Broadly, the FHIR specification is broken up into a set of modules:
   - Level 1: Basic framework on which the specification is built 
     - Foundation: The basic definitional infrastructure on which the rest of the specification is built
   - Level 2:  Supporting implementation and binding to external specifications
     - Implementer Support: Services to help implementers make use of the specification
     - Security & Privacy: Documentation and services to create and maintain security, integrity and privacy
     - Conformance: How to test conformance to the specification, and define implementation guides
     - Terminology: Use and support of terminologies and related artifacts
     - Linked Data: Defined methods of exchange for resources
   - Level 3: inking to real world concepts in the healthcare system
     - Administration: Basic resources for tracking patients, practitioners, organizations, devices, substances, etc.
   - Level 4: Record-keeping and Data Exchange for the healthcare process
     - Clinical: Core clinical content such as problems, allergies, and the care process (care plans, referrals) + more
     - Medications: Medication management and immunization tracking
     - Diagnostics: Observations, Diagnostic reports and requests + related content
     - Workflow: Managing the process of care, and technical artifacts to do with obligation management
     - Financial: Billing and Claiming support
   - Level 5:  Providing the ability to reason about the healthcare process
     - Clinical Reasoning: Clinical Decision Support and Quality Measures
8. While intended to be consumable by a variety of audiences, the FHIR specification is targeted to the implementation community - those who will actually write the software that uses the specification. For this reason, information that is not essential to the implementation process, such as considered alternatives, points of contention, future plans, etc. have been excluded from this specification.
9. The FHIR Confluence Pages:  The FHIR project team also maintains a set of Confluence pages  where development processes, methodology and design decisions are documented. Implementers and others can also contribute to Confluence to provide additional guidance and supplemental information not found in the specification. Note that Confluence content is not authoritative and is not relevant for determining conformance to the FHIR specification. As well, some Confluence content might not be up to date with the most recent version of the FHIR specification.