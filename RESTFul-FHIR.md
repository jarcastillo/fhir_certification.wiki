# Apuntes importante

FHIR is described as a 'RESTful' specification based on common industry level use of the term REST. In practice, FHIR only supports Level 2 of the REST Maturity model  as part of the core specification, though full Level 3 conformance is possible through the use of extensions.

Each "resource type" has the same set of interactions defined that can be used to manage the resources in a highly granular fashion. Applications claiming conformance to this framework claim to be conformant to "RESTful FHIR" (see Conformance).

Note that in this RESTful framework, transactions are performed directly on the server resource using an HTTP request/response. The API does not directly address authentication, authorization, and audit collection (in sync and async way)

The API describes the FHIR resources as a set of operations (known as "interactions") on resources where individual resource instances are managed in collections by their type. Servers can choose which of these interactions are made available and which resource types they support. 

### Servers SHALL provide a Capability Statement that specifies which interactions and resources are supported.

#### Interactions

- Instance Level Interactions	
  - read	Read the current state of the resource
  - vread	Read the state of a specific version of the resource
  - update	Update an existing resource by its id (or create it if it is new)
  - patch	Update an existing resource by posting a set of changes to it
  - delete	Delete a resource
  - history	Retrieve the change history for a particular resource
- Type Level Interactions
  - create	Create a new resource with a server assigned id
  - search	Search the resource type based on some filter criteria
  - history	Retrieve the change history for a particular resource type
- Whole System Interactions
  -capabilities	Get a capability statement for the system
  - batch/transaction	Update, create or delete a set of resources in a single interaction
  - history	Retrieve the change history for all resources
  - search	Search across all resource types based on some filter criteria

# Style Guide

VERB [base]/[type]/[id] {?_format=[mime-type]}

- base: The Service Base URL
- mime-type: The Mime Type
- type: The name of a resource type (e.g. "Patient")
- id: The Logical Id of a resource
- vid: The Version Id of a resource
- compartment: The name of a compartment
- parameters: URL parameters as defined for the particular interaction

### All URLs (and ids that form part of the URL) defined by this specification are case sensitive. Clients SHOULD encode URLs using UTF-8, and servers SHOULD decode them assuming they are UTF-8

# Identity

Systems often need to compare two URLs to determine whether they refer to the same underlying object or not. For the purposes of this specification, the following rules apply:

- The query part of the URL (anything after ?) is ignored
- The comparison of the document portion of the URL (i.e. not the server/port) is case sensitive
- The protocols http: and https: SHALL NOT be used to refer to different underlying objects
- If a port is specified, then the ports must be identical or the objects are different (due to the prevalence of port mapping and/or interface engines running on different ports). Ports should only be explicit when they have explicit meaning to the server

For example: http://myserver.com/Patient/1 and https://myserver.com/Patient/1 refer to the same underlying object, while http://myserver.com:81/Patient/1 is a distinct entity from either of the above.

## create/update/patch/transaction 
These interactions are performed using POST, PUT or PATCH, and it may be appropriate for a server to return either only a status code, or also return the entire resource that is the outcome of the create or update (which may be different to that provided by the client).

The client can indicate whether the entire resource is returned using the HTTP return preference :

- Prefer: return=minimal
- Prefer: return=representation
- Prefer: return=OperationOutcome

The first of these asks to return no body. The second asks to return the full resource. The third asks the server to return an OperationOutcome resource containing hints and warnings about the operation rather than the full resource. Servers SHOULD honor this header. 

## Content Types and encodings 
The formal MIME-type for FHIR resources is application/fhir+xml or application/fhir+json. The correct mime type SHALL be used by clients and servers:

- XML: application/fhir+xml
- JSON: application/fhir+json
- RDF: application/fhir+turtle (only the Turtle format is supported)

### The conditional create, update, patch and delete are trial use until further experience is gained with their use. Their status will be reviewed in a future version of FHIR.

### The create interaction creates a new resource in a server-assigned location. If the client wishes to have control over the id of a newly submitted resource, it should use the update interaction instead. 

### The capabilities interaction retrieves the information about a server's capabilities - which portions of this specification it supports.

# FHIR Exchange Module 

FHIR is designed as an interface specification - it specifies the content of the data exchanged between healthcare applications, and how the exchange is implemented and managed. FHIR defines the following methods for exchanging data between systems:

- RESTful API
  Most common way to use the standar (Stateles Web service that support FHIR resources)
- Messaging
  Exchange between systems by sending routed messages from system to system. Example HL7 v.2
  
  In FHIR messaging, a "request message" is sent from a source application to a destination application when an 
 event happens. Events mostly correspond to things that happen in the real world. The request message consists 
 of a Bundle identified by the type "message", with the first resource in the bundle being a MessageHeader resource.
  
  The destination application processes the request and returns one or more response messages which are also a bundle of resources identified by the type "message", with the first resource in each bundle being a MessageHeader resource with a response section that reports the outcome of processing the message and any additional response resources required.
  
   This specification ignores the existence of interface engines and message transfer agents that exist between the source and destination. Either they are transparent to the message/transaction content and irrelevant to this specification, or they are actively involved in manipulating the message content (in particular, the source and destination headers are often changed)

   - Message Exchange Patterns 
     Each FHIR request message has one or more response messages. There must be at least one response message so that the sender can know that the message was properly received. Multiple response messages SHALL NOT be returned for messages of consequence, and SHOULD not be returned for notifications.

     In principle, source applications are not required to wait for a response to a transaction before issuing a new transaction. However, in many cases, the messages in a given stream are dependent on each other, and must be sent and processed in order. In addition, some transfer methods may require sequential delivery of messages.

   - Synchronous 
     For this reason, a synchronous exchange pattern - where the sender sends a message, and waits on the same channel for a single response, and then sends the next message - is the easiest to understand and manage:

     - the sender sends a message to the receiver (the server)
     - the server processes it, and then returns a response
     - Usually (though not always) the sender waits for the response to the current message before sending the next message
     This kind of messaging exchange is the most common because it's the simplest to understand.

   - Asynchronous 
     However synchronous message exchange does not cater for multiple response messages, which may arise when processing queries, and also imposes through-put limitations which may become relevant at high volumes. Additionally, it might not be practical or appropriate to wait for response messages. In these cases, the asynchronous message pattern should be used.

     In Asynchronous messaging, the server acknowledges receipt of the message immediately, and responds to the sender separately. The server may respond more than once to any given message.

- Documents
- Services
- Database / Persistent Storage