# Apuntes 

Workflow is an essential part of healthcare - orders, care protocols, referrals are the drivers of most activity within in-patient settings and a great deal of activity in community care as well

FHIR does not need to be used for the execution of workflow. Orders, care plans, lab results, hospital admissions, claim payments and other records can all be shared using FHIR resources without the process to solicit fulfillment of those orders or requesting payment of those claims being driven by a FHIR transaction. Interoperable support for workflow execution is a more advanced FHIR activity because it requires a higher degree of standardization.Rather than merely standardizing the data to exchange, interoperable workflow execution requires standardization of the processes, roles and activities across the different systems.

FHIR defines 3 category resources involved in activities, each one has "patterns" These patterns provide standard elements that are typical for most resources of each category:

1. Definitions: Resources that define something that can potentially happen in a patient and time-independent manner
   - ActivityDefinition: This resource allows for the definition of some activity to be performed, independent of a particular patient, practitioner, or other performance context.
   - OperationDefinition: A formal computable definition of an operation (on the RESTful interface) or a named query (using the search interaction).
   - PlanDefinition: This resource allows for the definition of various types of plans as a sharable, consumable, and executable artifact. The resource is general enough to support the description of a broad range of clinical artifacts such as clinical decision support rules, order sets and protocols.
   - Questionnaire: A structured set of questions intended to guide the collection of answers from end-users.
   - Measure: The Measure resource represents a structured, computable definition of a health-related measure such as a clinical quality measure, public health indicator, or population analytics measure
2. Request: Resources that ask for or express a desire/intention for something to be done
   - Appointment: A booking of a healthcare event among patient(s), practitioner(s), related person(s) and/or device(s) for a specific date/time. This may result in one or more Encounter(s).
   - AppointmentResponse: A reply to an appointment request for a patient and/or practitioner(s), such as a confirmation or rejection
   - CarePlan: Describes the intention of how one or more practitioners intend to deliver care for a particular patient, group or community for a period of time, possibly limited to care for a specific condition or set of conditions.
   - Claim: A provider issued list of professional services and products which have been provided, or are to be provided, to a patient which is sent to an insurer for reimbursement
   - CommunicationRequest:A request to convey information; e.g. the CDS system proposes that an alert be sent to a responsible provider, the CDS system proposes that the public health agency be notified about a reportable condition.
   - Contract: Legally enforceable, formally recorded unilateral or bilateral directive i.e., a policy or agreement.
   - CoverageEligibilityRequest: The CoverageEligibilityRequest provides patient and insurance coverage information to an insurer for them to respond, in the form of an CoverageEligibilityResponse, with information regarding whether the stated coverage is valid and in-force and optionally to provide the insurance details of the policy
   - DeviceRequest: Represents a request for a patient to employ a medical device. The device may be an implantable device, or an external assistive device, such as a walker.
   - EnrollmentRequest: This resource provides the insurance enrollment details to the insurer regarding a specified coverage. (This resource is consider still as draft)
   - ImmunizationRecommendation: The ImmunizationRecommendation resource is intended to cover communication of a specified patient's immunization recommendations and status across all healthcare disciplines in all care settings and all regions
   - MedicationRequest: An order or request for both supply of the medication and the instructions for administration of the medication to a patient. The resource is called "MedicationRequest" rather than "MedicationPrescription" or "MedicationOrder" to generalize the use across inpatient and outpatient settings, including care plans, etc., and to harmonize with workflow patterns.
   - NutritionOrder: A request to supply a diet, formula feeding (enteral) or oral nutritional supplement to a patient/resident.
   - ServiceRequest: A record of a request for service such as diagnostic investigations, treatments, or operations to be performed
   - Task:A task resource describes an activity that can be performed and tracks the state of completion of that activity. It is a representation that an activity should be or has been initiated, and eventually, represents the successful or unsuccessful completion of that activity.
   - SupplyRequest: A record of a request for a medication, substance or device used in the healthcare setting.
   - VisionPrescription: An authorization for the provision of glasses and/or contact lenses to a patient.
3. Events: Resources that express that something has been done and which can potentially be done because of a request

# WorkFlow excecution
FHIR supports the execution of those processes as well. However, FHIR does not define a "one size fits all" solution for workflow architecture. FHIR supports a variety of interoperability paradigms and most of them (REST, Messaging and Services) provide support for driving workflow execution

#Workflow definition

The definition of protocols, order sets, guidelines and other structures that define what sorts of activities should occur, what order they should occur on, what dependencies they have, in what circumstances they should start or end, etc. is handled by a pair of resources:

- PlanDefinition: defines the interrelationships of steps and the rules around their execution
- ActivityDefinition: defines an activity to be performed as a single step