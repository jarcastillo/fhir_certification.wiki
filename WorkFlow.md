# Apuntes 

Workflow is an essential part of healthcare - orders, care protocols, referrals are the drivers of most activity within in-patient settings and a great deal of activity in community care as well

FHIR does not need to be used for the execution of workflow. Orders, care plans, lab results, hospital admissions, claim payments and other records can all be shared using FHIR resources without the process to solicit fulfillment of those orders or requesting payment of those claims being driven by a FHIR transaction. Interoperable support for workflow execution is a more advanced FHIR activity because it requires a higher degree of standardization

The workflow module focuses on the coordination of activities within and across systems. This includes three primary aspects:

- How do we ask for another person, device or system to do something?
- How do we track the linkages and dependencies between activities - actions to their authorizations, complex activities to individual steps, protocols to plans to orders, etc.?
- How do we define what activities are possible and the expected order and dependencies of the steps within those activities? I.e. process/orchestration definition

## Indice :

- Infraestructura:
