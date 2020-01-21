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
