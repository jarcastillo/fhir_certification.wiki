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

## FHIR Decomposition

Component definitions:

- FHIR Information Model
  - Base Classes: Element and Resource
  - Definitions for Base Classes: ElementDefinition and StructureDefinition
  - Data Types
- FHIR Conformance Model
  - Capability Statement
  - Profile
- FHIR Terminology
  - Code System
  - Value Set
- FHIR Usage
  - REST API

Imagen Parche [ver](http://hl7.org/fhir/layout.png)

##  Architectural Considerations

- Resources should have a clear boundary; one that matches one or more logical transaction scopes
- Resources should differ from each other in meaning, not just in usage (e.g., each different way to use a lab report should not result in a different resource)
- Resources need to have a natural identity
- Most resources should be very common and used in many different business transactions
- Resources should not be specific or detailed enough to preclude support for a wide range of business transactions
- Resources should be mutually exclusive [this is a very important consideration that helps to reduce redundancy and ambiguity]
- Resources should use other resources, but they should be more than just compositions of other resources; each - - resource should introduce novel content
- Resources should be organized into a logical framework based on the commonality of the resource and what it links to (see resource framework below)
- Resources should be large enough to provide meaningful context; resources that contain only a few attributes are likely too small to provide meaningful business value
- Resources should reflect general usage:
  - if most systems treat something as a single concept, that suggests a single resource; if most systems treat something as distinct concepts, then that suggests multiple resources
  - if two different uses of a "resource" would result in wildly different interpretations of what constitutes "core" then that suggests two resources might be appropriate.
- There is a bias towards fewer resources rather than more


## Organizing FHIR Resources 
It is impractical to model the entirety of health data in a single information model. Every modeling initiative in healthcare from HL7 version 2 message specifications to FHIR resources decomposes the healthcare domain into smaller, more manageable sub-domains or information model snippets. With FHIR, each resource is essentially a snippet of the larger healthcare information domain

It is impractical to model the entirety of health data in a single information model. Every modeling initiative in healthcare from HL7 version 2 message specifications to FHIR resources decomposes the healthcare domain into smaller, more manageable sub-domains or information model snippets. With FHIR, each resource is essentially a snippet of the larger healthcare information domain.

When breaking down the healthcare information model into smaller chunks (or resources for FHIR), it is important to have a framework and set of guidelines to promote consistency and integrity within the resource structures and in the way resources reference each other. The framework shown below includes health information model sub-categories organized into layers based on their degree of commonness. The layers and categories are useful for identifying which parts of healthcare information are the most common and therefore need to be the most consistently defined and tightly governed. The categories at the top layers are the most common and contain the FHIR resources that support the largest number of common healthcare transactions.

Descriptions of the layers in the framework:

1. Foundation Resources: Foundation resources are the most rudimentary, foundational resources. They are often used for infrastructural tasks. Although not prohibited, they are not always referenced by other resources.
2. Base Resources: Layer two consists of base resources. These are often the leaf nodes of a resource graph. In other words, they are often referenced by other resources, but don't typically reference other resources themselves. These resources are typically the most commonly used, and therefore require the highest degree of consistency and architectural rigor. Governance is greatest for resources in layers one and two.
3. Clinical Resources: Layer 3 includes the resources that are clinical in nature but are also very common across many use cases. This includes resources for clinical observations, clinical treatment, care provision, and medications. These resources can be used by themselves, but typically build on the resources in layer two. For example, an observation resource will reference the patient resource from layer two. These resources are also frequently contextualized when they are referenced by resources in layers three, four and five.
4. Financial Resources: Layer four is dedicated to financial resources. Logically, financial resources build on clinical and base resources. For example, a billing resource will reference clinical events and activities as well as base resources like a patient.
5. Specialized Resources: In layer five, we find more specialized resources for less common use cases. These resources almost always reference resources in lower layers. Given that FHIR places priority on satisfying the most common use cases, there are fewer resources in this layer.
6. Resource Contextualization: Layer 6 does not contain resources. However, it does extend the composition framework made up by the first five layers of resources. Layer 6 includes profiles and graphs. Profiles are used to extend, constrain, or otherwise contextualize resources for a given purpose. Graphs are compositions of resources, or webs of resource, that contain attributes of their own.

Para mas claridad [ver](http://hl7.org/fhir/framework-2.png) 

The framework serves three primary purposes:

1. - Organize resource for navigation and identification
2. - Classify resources into categories based on common sense groupings or patterns describing expected structures and/or behaviors amongst resources in the same category
3. - Disseminate resources across layers to stratify relative common-ness with the most common resources in the top layers