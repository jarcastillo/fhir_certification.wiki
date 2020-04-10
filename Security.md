Fast Healthcare Interoperability Resources (FHIR) is not a security protocol, nor does it define any security related functionality. However, FHIR does define exchange protocols and content models that need to be used with various security protocols defined elsewhere. This section gathers all information about security in one section. A summary:

1. Time Keeping - all clocks should be synchronized using NTP/SNTP, and the design of the system should be robust against a system clock with the wrong value
2. Communications Security - all exchange of production data should be secured using TLS (e.g., https).
3. Authentication - Users/Clients must be authenticated. For web-centric, OAuth is recommended. When using OAuth, a profile of OAuth will be needed. Consider use of Smart-On-FHIR  where appropriate.
4. Authorization/Access Control - FHIR defines a Security Label infrastructure to support access control management. FHIR may also define a set of resources to administer access control management, but does not define any at present
5. Audit - FHIR defines provenance and audit event resources suitable for tracking the origins, authorship, history, status, and access of resources
6. Digital Signatures - FHIR includes several specifically reserved locations for digital signatures
7. Attachments - FHIR allows for binary resources and attachments. These have their own concerns
8. Labels - FHIR allows for set of security related tags that affect the way resources are handled
9. Data Management Policies - FHIR defines a set of capabilities to support data exchange. Not all the capabilities that FHIR enables may be appropriate or legal for use in some combinations of context and jurisdiction (e.g. HIPAA, GDPR). It is the responsibility of implementers to ensure that relevant regulations and other requirements are met
10. Narrative - Care must be taken when displaying the narrative from FHIR resources
Input Validation - Validate all input received from other actors to assure the data is well formed and does not contain content that would cause unwanted system behaviour. Testing ensures that the input is not susceptible to data input validation errors by using techniques such as fuzzing, invalid input attacks, and injection attacks.
11. Time critical concerns regarding security flaws in the FHIR specification should be addressed to the FHIR email list  for prompt consideration.

General Considerations 

A production FHIR system will need some kind of security sub-system that administers users, user authentication, and user authorization. Where this subsystem fits into the deployment architecture is a matter for system design:

[ver](http://hl7.org/fhir/security-layout.png)

In this diagram, the red lines represent FHIR interfaces. From the perspective of the FHIR API, the client (consumer of FHIR services) may either interact with a security system that manifests as a FHIR server, and which depends on a subsequent FHIR interface to provide the actual storage, or either the client or server interacts with the security system independently. In each of these 3 scenarios, the different components may be assembled into applications or network components differently, but the same logical layout applies. The FHIR specification assumes that a security system exists, and that it may be deployed in front of or behind the FHIR API.

The security system includes the following subsystems:

- Authentication: identifies and authenticates the user
- Access Control decision engine: decides whether FHIR operations are allowed
- Audit Log: records actions to allow for subsequent review and detection of intrusion or inappropriate usage

FHIR does specify is a way to apply security labels to resources so that a security system may use these (along with the contents of the resources if appropriate) to determine whether a user is authorized to perform a particular FHIR operation or not.

# Security and Privacy Considerations 

The appropriate protections for Privacy and Security are specific to the risks to Privacy and the risks to Security of that data being protected. This concept of appropriate protections is a very specific thing to the actual data. 

- Anonymous READ Access Resources 
These resources tend to not contain any individual data, or business sensitive data. Most often these Resources will be available for anonymous access, meaning there is no access control based on the user or system requesting. 

- Business Sensitive Resources 
These Resources tend to not contain any individual data, but do have data that describe business or service sensitive data.

- Individual Sensitive 
These Resources do NOT contain Patient data, but do contain individual information about other participants. These other individuals are Practitioners, PractionerRole, CareTeam, or other users. These identities are needed to enable the practice of healthcare. 

- Patient Sensitive 
These Resources make up the bulk of FHIR and therefore are the most commonly understood. These Resources contain highly sensitive health information, or are closely linked to highly sensitive health information. These Resources will often use the security labels to differentiate various confidentiality levels within this broad group of Patient Sensitive data.

- Not classified 
Some Resources can be used for a wide scope of use-cases that span very sensitive to very non-sensitive. These Resources do not fall into any of the above classifications, as their sensitivity is highly variable. These Resources will need special handling. These Resources often contain metadata that describes the content in a way that can be used for Access Control decisions.

# Authorization/Access Control

A holder of data should not allow the data to be communicated unless there are enough assurances that the other party is authorized to receive it. This is true for a client creating a resource through a PUT/POST, as much as it is true for a server returning resources on a GET. The presumption is that without proper authorization, to the satisfaction of the data holder, the data does not get communicated.

Two of the classic Access Control models are: Role-Based Access Control (RBAC), and Attribute-Based Access Control (ABAC).

- In Role-Based Access Control (RBAC), permissions are operations on an object that a user wishes to access. Permissions are grouped into roles. A role characterizes the functions a user can perform. Roles are assigned to users.

- In Attribute-Based Access Control (ABAC), a user requests to perform operations on objects. That user's access request is granted or denied based on a set of access control policies that are specified in terms of attributes and conditions. FHIR readily enables ABAC, as instances of a Resource in FHIR (again, Resources are object types) can have attributes associated with them.

The rules behind the access control decision are often very complex, and potentially depend on information sourced from:

Client, such as user identity, user role, location, level of assurance
Resource, such as confidentiality, sensitivity, type of data, date ranges covered by the data, author of the data
Patient, such as the patient identity, patient relationship to the user, patient consent policies
Context of the transaction, system identity, time-of-day, purpose of use, workflow state, and transport security

# Security Labels 

A security label is a concept attached to a resource or bundle that provides specific security metadata about the information it is fixed to. The Access Control decision engine uses the security label together with any provenance resources associated with the resource and other metadata (e.g. the resource type, resource contents, etc.) to

- approve read, change, and other operations
- determine what resources can be returned
- determine what handling caveats must be conveyed with the data
- Security Labels enable more data to flow as they enable policy fragments to accompany the resource data.

The intent of a security label is that the recipient of resources or bundles with security-tags is obligated to enforce the handling caveats of the tags and carry the security labels forward as appropriate.

Local agreements and implementation profiles for the use security labels should describe how the security labels connect to the relevant consent and policy statements, and in particular:

- Which Security Labels are able to be used
- What to do if a resource has an unrecognized security label on it
- Authoring obligations around security labels
- Operational implications of security labels

A security label is represented as a Coding, with the following important properties:

system	The coding scheme from which label is taken (see code system URI, and below)
code	a code from the coding scheme that identifies the security label and code is a value from the code system
display	The display form for the code (mostly for use when a system doesn't recognize the code)
An example XML Patient Resource with a "Restricted" tag associated with it, as represented in an HTTP response:
```
<Patient xmlns="http://hl7.org/fhir">
  <meta>
    <security>
      <system value="http://terminology.hl7.org/CodeSystem/v3-Confidentiality"/>
      <code value="R"/>
      <display value="Restricted"/>
    </security>
  </meta>
...  [snip] ...
</Patient>
```
A JSON search result that includes a resource that the receiving application must delete all copies of the resource after using it:
```
{
  "resourceType" : "Bundle",
  "type" : "searchset",
  ... other headers etc.....
  "entry" : [
     ... other entries ....
     {
       "resource": {
         "id" : "1",
         "meta" : {
           "security" : [{
             "system" : "http://terminology.hl7.org/CodeSystem/v3-ActCode",
             "code" : "DELAU",
             "display" : "delete after use"
           }]
         }
         ... other content etc.....
       }
     },
     ... other entries ....
  ]
}
```

# Security and Privacy Module 

The Security and Privacy Module describes how to protect a FHIR server (through access control and authorization), how to document what permissions a user has granted (consent), and how to keep records about what events have been performed (audit logging and provenance). FHIR does not mandate a single technical approach to security and privacy; rather, the specification provides a set of building blocks that can be applied to create secure, private systems.

- Security 
  FHIR is focused on the data access methods and encoding leveraging existing Security solutions. Security in FHIR needs to focus on the set of considerations required to ensure that data can be discovered, accessed, or altered only in accordance with expectations and policies. Implementation should leverage existing security standards and implementations to ensure that:

  - All communications can be encrypted to prevent unauthorized access.
  - No information leaks when errors occur
  - No active script content can be injected into narrative resources
  - Full audit trails can be constructed and used to detect anomalous access patterns

- Privacy 
 Privacy in FHIR includes the set of considerations required to ensure that individual data are treated according to an individual's Privacy Principles and Privacy-By-Design. FHIR includes implementation guidance to ensure that:

  - Individual preferences can be communicated through standards-based protocols (e.g., OAuth, User-Managed Access) or using an explicit FHIR representation (Consent)
  - Resources can be tagged to indicate the sensitivity or confidentiality of the data they represent (Security Labels)
  - Data access records and audit logs can be shared with individuals, e.g. for accounting of disclosures (Audit Event)

- Common Use Cases
  - Authorization and Access Control: Use case - A FHIR server should ensure that API access is allowed for authorized requests and denied for unauthorized requests.
  - Query Parameters Considerations Use-Case - When a user has restricted rights but attempts to do a query they do not have rights to, they should not be given the data. 
  - User Identity and Access Context: Use case - "Access to protected Resources are enabled though user Role-Based, Context-Based, and/or Attribute-Based Access Control."
  -  Audit Logging: Use case: "A FHIR server should keep a complete, tamper-proof log of all API access and other security- and privacy-relevant events"; using a AuditEvent FHIR Resource
  - Accounting of Disclosures and/or Access Report 
Use case: "A Patient should be offered a report that informs about how their data is Collected, Used, and Disclosed." ; using a AuditEvent FHIR Resource
  - Privacy Consent: Use case - "Documentation of a Patient's Privacy Consent Directive - rules for Collection, Use, and Disclosure of their health data."; Using a FHIR consent resource
  - Provenance:  Use case - "All FHIR Resources should be capable of having the Provenance fully described."
    Approach: FHIR provides the Provenance resource suitable for use by FHIR clients and servers to record the full provenance details: who, what, where, when, and why. 
    The provenance FHIR resources is related directly whit the digital Signature