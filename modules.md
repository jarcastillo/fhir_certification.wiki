# Resumen básico de los módulos

## Implementation Support Module
This section provides information which will be useful for FHIR implementers, including information about available libraries, tools, and other similar resources, as well as where to seek help

## Foundation Module
The Foundation Module is responsible for the overall infrastructure of the FHIR specification. Every implementer works with the content in the foundation module whichever way they use FHIR.

The Foundation Module maintains most of the basic documentation for the FHIR specification

## Administration Module
The Administrative module covers the base data that is then linked into the other modules for clinical content, finance/billing, workflow, etc.
It is built on the FHIR technology platform modules.

## Clinical Module
This Clinical Module focuses on the FHIR Resources that represent core clinical information for a patient. The information contained in these Resources are those frequently documented, created or retrieved by healthcare providers during the course of clinical care.

## Diagnostic Medicine Module
The Diagnostics Module provides an overview and guide to the FHIR content that addresses ordering and reporting of clinical diagnostics including laboratory testing, imaging and genomics.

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