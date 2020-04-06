# FHIR Life Cycle

A resource lifecycle management (the resource itself ant the content they have) can be see it as:

- Resource Status: how resource status codes work
- Current List: issues associated with retrieving "current X list" of resources
- Entered in Error: information about how erroneous entry is handled for the resources

## Resource Status
Many FHIR resources have a status element that represents the lifecycle state of the resource or the clinical process represented by the resource

To understand existing status elements, and to help create extensions and resources involving resource states, we note that status value sets follow one of the following life cycles:

- Clinical workflow process life cycle
- Request/Order life cycle
- Entity status life cycle
- Clinical status life cycle 

### Clinical Workflow Process Life Cycle

Describes the lifecycle states of complex activities common in healthcare. Typically, these states follow a chronological life cycle that leads from initiation to the conclusion of the action. A characteristic (but non-exhaustive) set of states for the clinical workflow process life cycle include:

- planned: resources for the activity are being allocated but the activity has not begun
- cancelled: the planned activity did not start and will not take place
- in-progress: the activity has begun
- on-hold (suspended): the activity has been temporarily interrupted
- stopped (aborted, failed): the activity has not been completed but no future action is planned
- completed (finished): the activity has been completed

### Request/Order Life Cycle 
Some resources in FHIR represent orders or requests. The request lifecycle can be generalized in terms of four stages: creating the request, sending the request, receiving acceptance or refusal of the request, and fulfillment of the request. A characteristic (but non-exhaustive) set of states for the request/order pattern include:

- proposed: An actor (e.g. a clinical decision support system) has proposed an action to be requested
- draft: The request is in preliminary form, prior to being requested
- requested: The request has been made
- rejected: The request receiver has declined the request
- accepted: The request receiver has accepted the request
- in-progress: Work to fulfill the request has begun
- on-hold (suspended): Work on the request has been interrupted
- stopped (aborted): The activity has not been completed but no future action is planned
- completed: Work on the requested task has been completed, and no further action is required
- cancelled: The request has been withdrawn

### Entity Availability Life Cycle 
The entity availability life cycle indicates if the resource, or the entity described by the resource, is ready for use, not yet ready for use, or has been retired from use. A characteristic (but non-exhaustive) set of states for the entity availability life cycle include:

- draft: The entity is being prepared but is not yet in use
- active: The entity is in use
- suspended: The entity is not in use at the moment, but may return to active status
- amended: The entity has undergone a revision but is still active
- retired (superseded): The entity is no longer in use.

### Clinical Status Life Cycle 
Clinical status is somewhat different than the previous status values, since it does not deal with workflow or lifecycle. Instead, it indicates how evidence is affecting a clinical interpretation.

## Current Resource Lists 
Many clinical systems maintain current lists of some kind of resources for a patient. Some of the commonly maintained lists include:

- Current Problem List: a list of the problems that are of concern for care of the patient
- Current Medication List: a list of the medications that a patient is known to be on at the current time

Because of the way that resources are used, there is no simple way to determine, from examination of a resource, whether it is 'current' or not. Take, as an example, the Condition resource. In a typical EHR, condition resources might be published on the RESTful interface for the following reasons:

- to represent an item in a patient's curated problem list
- to represent a complaint or a diagnosis from an encounter record
- to represent a problem for investigation provided by a diagnostic system as part of a ServiceRequest/DiagnosticReport pair
- the resources were received from another system as part of a referral package, and were current for that system when they were received

## Entered in Error Summary 
The entered-in-error state indicates the resource was created accidentally and should be ignored. This state can apply to resources created by manual entry. It is usually not associated with the Clinical Workflow Process life cycle, but can be associated with the Request/Order and the Entity Availability life cycles.