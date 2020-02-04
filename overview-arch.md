# Apuntes principales

At its core, FHIR contains two primary components:

1. Resources - a collection of information models that define the data elements, constraints and relationships for the “business objects” most relevant to healthcare.
2. APIs – a collection of well-defined interfaces for interoperating between two applications. Although not required, the FHIR specification targets RESTful interfaces for API implementation. 

**FHIR resources and RESTful APIs represent the “Physical Models” and “Interface Implementations” within the Platform Specific Specifications layer of the Information Models and the Behavioral Models Viewpoints, respectively.**

## Architecture Frameworks and FHIR Alignment
 - TOGAF: FHIR addresses aspects of architecture views related to information model definition and data exchange [ver](https://www.opengroup.org/togaf)
 - ZachMan: FHIR fits within the What and the How dimensions of the Architect, Engineer and Technician Perspectives [ver](https://www.zachman.com/)
- SAIF: FHIR resources and RESTful APIs represent the “Physical Models” and “Interface Implementations” within the Platform Specific Specifications layer of the Information Models and the Behavioral Models Viewpoints, respectively [ver](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=3)

## FHIR and Architectural Principles 
FHIR’s primary purpose is to address interoperability with well-structured, expressive data models and simple, efficient data exchange mechanisms. In addition, FHIR aligns to the following architectural principles:

1. Reuse and Composability – FHIR resources are designed with the 80/20 rule in mind – focus on the 20% of requirements that satisfy 80% of the interoperability needs. FHIR resources are highly composable in that resources commonly refer to other resources. This further promotes reuse and allows for complex structures to be built from more atomic resources.
2. Scalability – Aligning FHIR APIs to the REST architectural style ensure that all transactions are stateless which reduces memory usage, eliminates the needs for “sticky” sessions within a server farm and therefore supports horizontal scalability.
3. Performance – FHIR resources are lean and suitable for exchange across the network.
4. Data Fidelity – FHIR is strongly typed and has mechanisms built in for clinical terminology linkage and validation. 
5. Implementability – One of the driving forces for FHIR is the need to create a standard with high adoption across disparate developer communities. FHIR is easily understood and readily implemented using industry standards and common mark-up and data exchange technologies.