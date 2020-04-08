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

  content to be exchanged is wrapped by a Composition that provides the context of the content, and that has a fixed presentation for a human reader.

   Typically, exchanging documents is associated with exchanging clinical information across clinical governance borders, while data-based exchange using the RESTful API is appropriate within where there are well established clinical governance arrangements.

   All documents have the same structure: a Bundle of resources of type "document" that has a Composition resource as the first resource in the bundle, followed by a series of other resources, referenced from the Composition resource, that provide supporting evidence for the document. 
   
   The composition resource is the foundation of the clinical document. It:

   - provides identity and its purpose, and sets the context of the document
   - carries key information such as the subject and author, and who attests to the document
   - divides the document up into a series of sections, each with their own narrative

   The document bundle SHALL include only:

   - The Composition resource, and any resources directly or indirectly (e.g. recursively) referenced from it
   - A Binary resource containing a stylesheet (as described below) 
   - Provenance Resources that have a target of Composition or another resource included in the document

   There are two key identifiers in the document:

   - The document identifier (mandatory). This is found in Bundle.identifier and is globally unique for this instance of the document, and is never re-used, including for other documents derived from the same composition
   - The Composition identifier (optional). This is found in Composition.identifier, and is the same for all documents that are derived from this composition

   Once assembled into a bundle, the document is immutable - its content can never be changed, and the document id can never be reused. Note that the document may be represented in either XML or JSON and interconverted between these or have its character encoding changed, all the while remaining the same document.

- Services
  Though FHIR resources are primarily designed for the RESTful HTTP-based implementation, it is not necessary to use a RESTful interface when exchanging the resources; one way that they can be exchanged is in the context of services. Service Oriented Architecture (SOA) is an architecture pattern using services to encapsulate and provide discrete pieces of application functionality to each other. Services communicate by invoking public interfaces and exchanging information (as parameters and outputs) in accordance with a well-defined service contract.

  Implementation Approaches 
  Given that there are a set of available services that can be applied directly or used as a pattern in conjunction with FHIR, it merits consideration that there are alternative ways to bring together FHIR and SOA, each of which has benefits and drawbacks. Three specific styles of implementation have been identified:

   - FHIR + REST ("RESTful FHIR"), the predominant approach for implementing FHIR today  
   - FHIR + WS* represents FHIR implementations using the web services stack as the communication protocol instead of REST. This would include use of FHIR resources as payload parameters in SOAP calls, for example
   - FHIR + SOA Pattern illustrates the impact of applying interaction patterns, exception handing and role definition, guided by SOA practices, atop an implementation technology (SOAP, REST, or others)

   Relating SOA and FHIR: Rationale 
   At its core, FHIR is based upon the elemental capabilities of Create, Read, Update, Delete (CRUD), allowing access to resources where interaction is primarily based upon these operations. Of note, multi-step or complex processing levies requirements upon the calling, client application. Sequencing of events, particularly when those events involve orchestration of complex or dynamic processes, can benefit from the application of SOA techniques and patterns. This is common where multi-step processing is involved, and particularly important when adjustments to a process flow can be made based upon situational context.

   SOA in a FHIR Environment considers the benefits of applying SOA patterns and best-practices to a FHIR implementation community. In these cases, developers are faced with implementation decisions that have the potential to benefit from existing case studies, design patterns, or guidance that may either help provide consistency among FHIR implementations, or which may address gaps - either known or unidentified - resulting from implicit assumptions around a FHIR implementation.

   FHIR in a SOA Environment considers the implications of using FHIR in a large, established enterprise that has or is making investments in SOA infrastructure. In these cases, shared services, enterprise policies, and existing infrastructure is common, and FHIR implementations would need to fit within the fabric of that environment.

   Finally, it merits mention that not every FHIR implementation benefits from SOA, and vice-versa. The goal of this section is to help implementers navigate based upon their specific considerations to help determine if and to what extent these approaches provide benefits.
  
- Database / Persistent Storage

   Another way to make use of the resources defined by FHIR is to store them natively in a database or persistent store, where different applications or modules write and read the resources as part of their implementation.