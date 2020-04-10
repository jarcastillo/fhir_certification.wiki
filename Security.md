Fast Healthcare Interoperability Resources (FHIR) is not a security protocol, nor does it define any security related functionality. However, FHIR does define exchange protocols and content models that need to be used with various security protocols defined elsewhere. This section gathers all information about security in one section. A summary:

Time Keeping - all clocks should be synchronized using NTP/SNTP, and the design of the system should be robust against a system clock with the wrong value
Communications Security - all exchange of production data should be secured using TLS (e.g., https).
Authentication - Users/Clients must be authenticated. For web-centric, OAuth is recommended. When using OAuth, a profile of OAuth will be needed. Consider use of Smart-On-FHIR  where appropriate.
Authorization/Access Control - FHIR defines a Security Label infrastructure to support access control management. FHIR may also define a set of resources to administer access control management, but does not define any at present
Audit - FHIR defines provenance and audit event resources suitable for tracking the origins, authorship, history, status, and access of resources
Digital Signatures - FHIR includes several specifically reserved locations for digital signatures
Attachments - FHIR allows for binary resources and attachments. These have their own concerns
Labels - FHIR allows for set of security related tags that affect the way resources are handled
Data Management Policies - FHIR defines a set of capabilities to support data exchange. Not all the capabilities that FHIR enables may be appropriate or legal for use in some combinations of context and jurisdiction (e.g. HIPAA, GDPR). It is the responsibility of implementers to ensure that relevant regulations and other requirements are met
Narrative - Care must be taken when displaying the narrative from FHIR resources
Input Validation - Validate all input received from other actors to assure the data is well formed and does not contain content that would cause unwanted system behaviour. Testing ensures that the input is not susceptible to data input validation errors by using techniques such as fuzzing, invalid input attacks, and injection attacks.
Time critical concerns regarding security flaws in the FHIR specification should be addressed to the FHIR email list  for prompt consideration.