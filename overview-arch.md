# Apuntes Principales

The FHIR specification is targeted to individuals and organizations developing software and architecting interoperable solutions that will be using FHIR. The FHIR specification does not attempt to define good or best clinical practices, nor does it provide guidance on user interfaces or workflows. Guidance in these areas may be useful, but it is outside of FHIR's scope.

Because of FHIR's focus on implementation, many aspects of the specification deal with the technical underpinnings of the exchange of clinical information between electronic systems. 

**Resources**

From a clinical perspective, the most important parts of the FHIR specification to understand are the Resources. Think of Resources as paper "forms" reflecting different types of clinical and administrative information that can be captured and shared. The FHIR specification defines a generic "form template" for each type of clinical information - so one for allergies, one for prescriptions, one for referrals, etc

Each Resource defines a small amount of highly-focused data. A single resource doesn't say very much, but a collection of Resources taken together creates a useful clinical record. Information systems map the actions that a user takes (look up patient records, make a note in their history, etc.) to operations on the relevant resources.

**Extensibility and Profiling**

The paper forms (Resources) in FHIR are somewhat generic. They have to be usable in different countries and by different types of clinicians in different contexts (human care, veterinary care, public health, research, etc.). _**Recognizing that a one size fits all approach is not appropriate in the healthcare space**_, FHIR provides the ability to adjust the forms (Resources) to be able to handle the needs of different implementation spaces by defining "extensions" as well as enforcing constraints

_Remember drug example_

To keep the base forms that everyone uses from being overly complex, FHIR has a rule that, in most cases, a resource will only include data elements if there's an expectation that most implementations will use that particular data element. That doesn't mean the data must always exist

_Remember Hair example_

Resources are fairly broad (Observation uses in a lot of clinical context such as lab, diagnoses, vital signs etc..) for narrows areas FHIR allows the creation of Profiles but is in early stages

**Narrative**

Allows to clinicians see the whole picture by getting and add narrative information intended for human comprehension

**Interfaces**

FHIR Does have 4 mechanism for exchange of information, those are:

1. REST: What matter here is the approach of the architecture of restful services (read, update, create, delete, operation, etc..)
2. Documents: Collection of information Example CDA (Composition Resource) Intended to be stored
3. Messages: Bases upon events (ADT v2 or Lab order) in the sending systems and is expected some operation with the transfer data in the receiving system. (MessageHeader resource) no required to be stored.
4. Services: light-weight of doing messaging.

**At the top of each resource page is a link to the home page for the work group responsible for that particular resource.**