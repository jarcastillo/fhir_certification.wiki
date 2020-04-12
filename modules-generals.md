# Resumen básico de los módulos

## Foundation Module
The Foundation Module is responsible for the overall infrastructure of the FHIR specification. Every implementer works with the content in the foundation module whichever way they use FHIR.

The Foundation Module maintains most of the basic documentation for the FHIR specification

## Implementation Support Module
This section provides information which will be useful for FHIR implementers, including information about available libraries, tools, and other similar resources, as well as where to seek help

## Security and Privacy Module
The Security and Privacy Module describes how to protect a FHIR server (through access control and authorization), how to document what permissions a user has granted (consent), and how to keep records about what events have been performed (audit logging and provenance). FHIR does not mandate a single technical approach to security and privacy; rather, the specification provides a set of building blocks that can be applied to create secure, private systems.

## Conformance Module
The Conformance Module represents metadata about the datatypes, resources and API features of the FHIR specification and can be used to create derived specifications.

## Terminology Module
The Terminology Module provides an overview and guide to the FHIR resources, operations, coded data types and externally-defined standard and FHIR-defined terminologies that are used for representing and communicating coded, structured data in the FHIR core specification and profiles. Collectively, these capabilities are used to provide the terminology service functionality required for supporting the use of coded data in FHIR resources throughout the specification as described in the other modules.

## FHIR Exchange Module
FHIR is designed as an interface specification - it specifies the content of the data exchanged between healthcare applications, and how the exchange is implemented and managed. FHIR defines the following methods for exchanging data between systems:

* RESTful API
* Messaging
* Documents
* Services
* Database / Persistent Storage

## Administration Module
The Administrative module covers the base data that is then linked into the other modules for clinical content, finance/billing, workflow, etc.
It is built on the FHIR technology platform modules.

## Clinical Module
This Clinical Module focuses on the FHIR Resources that represent core clinical information for a patient. The information contained in these Resources are those frequently documented, created or retrieved by healthcare providers during the course of clinical care.

## Diagnostic Medicine Module
The Diagnostics Module provides an overview and guide to the FHIR content that addresses ordering and reporting of clinical diagnostics including laboratory testing, imaging and genomics.

##  Workflow Module
The workflow module focuses on the coordination of activities within and across systems. This includes three primary aspects:

1. How do we ask for another person, device or system to do something?
2. How do we track the linkages and dependencies between activities - actions to their authorizations, complex activities to individual steps, protocols to plans to orders, etc.?
3. How do we define what activities are possible and the expected order and dependencies of the steps within those activities? I.e. process/orchestration definition

##  Medications Module
This module is concerned with resources and functionality in 3 main domains:

1. The ordering, dispensing, administration of medications and recording statements of medication use.
2. Recording of Immunizations given (or not given), evaluation of given immunizations and recommendations for an individual patient at a point in time.
3. The creation or querying for medications as part of drug information or drug knowledge.

## Financial Module
The Financial module covers the resources and services provided by FHIR to support the costing, financial transactions and billing which occur within a healthcare provider as well as the eligibility, enrollment, authorizations, claims and payments which occur between healthcare providers and insurers and the reporting and notification between insurers and subscribers and patients.

## Clinical Reasoning 
The Clinical Reasoning module provides resources and operations to enable the representation, distribution, and evaluation of clinical knowledge artifacts such as clinical decision support rules, quality measures, public health indicators, order sets, and clinical protocols. In addition, the module describes how expression languages can be used throughout the specification to provide dynamic capabilities.

Clinical Reasoning involves the ability to represent and encode clinical knowledge in a very broad sense so that it can be integrated into clinical systems