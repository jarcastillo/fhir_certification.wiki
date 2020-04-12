# Apuntes principales

A resource is an entity that:

- has a known identity (a URL) by which it can be addressed
- identifies itself as one of the types of resource defined in this specification
- contains a set of structured data items as described by the definition of the resource type
- has an identified version that changes if the contents of the resource change

It's represented by differentes types of formats:
 - XML
 - JSON
 - RDF: Resource Description Framework

In the FHIR documentation resources are represented in many ways

- a hierarchical table that presents a logical view of the content
- a UML diagram that summarizes the content graphically
- a pseudo-XML syntax that provides a visual sense of what the end resource instances will look like in XML
- a pseudo-JSON syntax that provides a visual sense of what the end resource instances will look like in JSON
- a pseudo-Turtle syntax that provides a visual sense of what the end resource instances will look like in Turtle

The following optional elements and properties are defined for all resources:

- An identity
- Meta data
- A base language
- A reference to "Implicit Rules"

Resource Identity 
There are two different ways to identify a resource:

- By a "Location" URL that identifies where is can be accessed (based on the "Logical ID"). This location will be change as it is copied/moved around
- By some inherent identifier ("Business Identifier" or "Canonical URL") that is part of the resource and remains fixed as it is copied/moved around

Each resource has an id element which contains the "logical id" of the resource assigned by the server responsible for storing it. When a resource is copied from one server to another server, the copy might or might not keep the same logical id on the new server. This depends on replication and server policy. For further details, see Managing Resource Identity (including "Consistent Resource Identification"). Ids can be up to 64 characters long, and contain any combination of upper and lowercase ASCII letters, numerals, "-" and ".".

Besides logical id, many resources representation carries common identifiers that identify the underlying concept (also called "real world entity") consistently across all contexts of use. This is known as the business identifier, and is found in the identifier element, which has the type Identifier.

Some resource types have a defined element url which is the 'canonical URL' that always identifies the resource. This is a special kind of Business Identifier. Note that the element actually contains a URI, but is named url for legacy reasons.

The canonical URL serves as a stable logical identifier for the resource, and is the preferred way to reference a conformance or knowledge resource.

## Language
Each resource may have a language element that specifies the base language of the content using a code defined in BCP 47 . The language element is provided to support indexing and accessibility (e.g. text-to-speech use the language tag).

If a language is specified, it should also be specified on the Narrative Text. The html language tag in the narrative is used when processing the narrative. The language tag on the resource is provided so that applications processing the data in the resource can specify the language of any alternate presentations generated from the data.

Any resource that is a DomainResource (all resources except Bundle, Parameters and Binary) may include a human-readable narrative that contains a summary of the resource and may be used to represent the content of the resource to a human.

If narrative is present with a status other than 'empty', it SHALL reflect all content needed for a human to understand the essential clinical and business information for the resource. It SHALL be safe to render only the narrative of the resource without displaying any of the resource's discrete/encoded information. Resource definitions and/or profiles on resources MAY define what content should be represented in the narrative to ensure clinical safety.

## Resource Metadata 
Each resource contains an element "meta", of type "Meta", which is a set of metadata that provides technical and workflow context to the resource. The metadata items are all optional, though some or all of them may be required in particular implementations or contexts of use.

## There are 3 different versions of interest for a resource:

- The Record Version: changes each time the resource changes (usually managed by a server)
- The Business version: changes each time the content in the resources changes (managed by a human author or by business policy)
- The FHIR Version: the version of FHIR in which the resource is represented (controlled by the author of the resource)

## Tags, Profiles, and Security Labels 
These 3 metadata attributes are part of the resource, but are never used to keep information that needs to be understood when interpreting the content of a resource; their function is limited to finding and controlling access to the resource, and connecting resources to technical or clinical workflow.

### Tag
Tags are used to associate additional operational information with the Resources, such as workflow management. A typical use of tagging would be to maintain an informal list of resources that need review.

### Profile Tags 
A profile assertion represents a claim that the resource conforms to the identified StructureDefinition, which makes rules about what content is allowed to be in a resource. 

### Security Labels 
A security label is attached to a resource to provide specific security metadata about the information in the resource. 


## References

Many of the defined elements in a resource are references to other resources. Using these references, the resources combine to build a web of information about healthcare.

References are always defined and represented in one direction - from one resource (source) to another (target). The corresponding reverse relationship from the target to the source exists in a logical sense, but is not typically represented explicitly in the target resource

Because resources are processed independently, relationships are not considered to be transitive. For example, if a Procedure resource references a Patient as its subject, and has a Procedure resource as its reason, there is no automatic rule or implication that the condition has the same patient for its subject. Instead, the subject of the condition must be established directly in the Condition resource itself. 

References are made to resource based on their identity; 

Resources contain two types of references to other resources:

- Resource references - general references between resources
  The general references are handled by the Reference type. which contains at least one of a reference (literal reference), an identifier (logical reference), and a display (text description of target). In addition, it may contain a target type.
  - Target Type 
     In resources, a Reference always point to another resource, which has a fixed and known type. If appropriate, this type can be specified in the reference itself.
     ```
     "subject": {
     "reference" : "http://someserver/some-path",
     "type" : "Patient"
     }
    ´´´
     When the type is provided directly, it SHALL agree with the type determined by resolving the resource.

  - Literal References 
   The reference is the key element - resources are identified and addressed by their URL. It contains a URL that 
  is either
  - an absolute URL
  - a relative URL, which is relative to the Service Base URL, or, if processing a resource from a bundle, which is relative to the base URL implied by the Bundle.entry.fullUrl (see Resolving References in Bundles)

  - Logical References 
     In many contexts where FHIR is used, applications building a resource may know an identifier for the target of the reference, but there is no way for the application to convert this to a literal reference that directly references an actual resource. This situation may arise for several reasons:

    - There is no server exposing any such resource. This is often the case with national identifiers (e.g. US SSN or NPI), and such identifiers are widely used
    - The server that exposes the resource is not available to the source application, so it has no way to resolve an identifier to a reference
    - The application is not in a RESTful environment - it is creating a message or a document
   ```
    A logical reference to the Patient with an SSN of 000111111:

    <patient>
      <identifier>
       <system value="http://hl7.org/fhir/sid/us-ssn" />
       <value value="000111111" />
     </identifier>
   </patient>
   ```

   - Reference Description: 
     Irrespective of whether a literal and/or logical reference is provided, or neither, the display element may be used to provide a very short description of the target resource.
    ```
    <custodian>
     <reference value="Organization/123" />
     <display value="HL7, Inc" />
    </custodian>
    ```
   This text can be used by any application that cannot resolve the reference to fill out the text portion of a 
   hyperlink referring to the target resource, for instance. It can also save time fetching a target resource  
   and determining how to convert it to a very short textual description.

- Canonical references - references to resources by their canonical URL 
  - Canonical URLs 
    Many resource types have a defined element "url" which is the canonical URL that always identifies the resource across all contexts of use. Typically, terminology, conformance or knowledge resources have canonical URLs. The canonical URL is the preferred way to reference a resource instance for the resource types on which it is defined. See Canonical Resource Identity for further information.

References to canonical URLs use the canonical type to refer to the url element on the conformance/knowledge resources (which has the type uri):

<valueSet value="http://hl7.org/fhir/ValueSet/my-valueset"/>
References of type canonical may include a version, in order be precise about which version of the resource is being referred to. To do this, append the version to the reference with a '|' like this:

<valueSet value="http://hl7.org/fhir/ValueSet/my-valueset|0.8"/>
This is a version specific reference to a value set. Note that this refers to the ValueSet.version not the ValueSet.meta.versionId. Searching for this on a FHIR server would look like this:

GET fhir/ValueSet?url=http://hl7.org/fhir/ValueSet/my-valueset&version=0.8

# Canonical Reference and Fragments

Canonical references may include a fragment when the reference is to a contained resource. When the target of a canonical reference is a contained resource, the canonical reference will have a fragment as part of the URL:

  <valueSet value="http://fhir.acme.com/Questionnaire/example|1.0#vs1"/>
This is a reference to the value set with id "vs1" in version 1.0 of the identified questionnaire. The common case for this is internal references:

  <answerValueSet value="#vs1"/>

# Rendering References in Resource Narratives 
References between resources create a challenge when rendering resource narratives: the narrative includes information from the target resources. As an example, consider an Observation with a patient reference:
```
{
  "resourceType" : "Observation",
  "subject" : {
    "reference" : "Patient/example"
  }
}
```
When represented in XHTML, this reference will generally become something like:
```
  <p>Patient: <a href="Patient/example">Peter James CHALMERS (12345)</a></p>  
```

This implies that the system generating the resource narrative will need to resolve the reference and generate a summary, or that the reference will contain the information (generated by an application that is able to resolve the reference):
```
{
  "resourceType" : "Observation",
  "subject" : {
    "reference" : "Patient/example",
    "display" : "Peter James CHALMERS (12345)"
  }
}
```

# Contained Resources 

In some circumstances, the content referred to in the resource reference does not have an independent existence apart from the resource that contains it - it cannot be identified independently, and nor can it have its own independent transaction scope. Typically, such circumstances arise where resources are being assembled by a secondary user of the source data, such as a middleware engine. 

In these circumstances, the resource is placed directly in-line in the resource. This SHOULD NOT be done when the content can be identified properly, as once the identification is lost, it is extremely difficult (and context dependent) to restore it again. The FHIR version of a contained resource SHALL always be the same as the resource that contains it.

# Extensibility

This exchange specification is based on generally agreed common requirements across healthcare - covering many jurisdictions, domains, and different functional approaches. It is common for specific implementations to have valid requirements that are not part of these agreed common requirements. Incorporating all valid requirements would make this specification very cumbersome and difficult to implement. Instead, this specification expects that additional valid requirements will be implemented as extensions.

As such, extensibility is a fundamental part of the design of this specification. Every element in a resource can have extension child elements to represent additional information that is not part of the basic definition of the resource. Applications should not reject resources merely because they contain extensions, though they may need to reject resources because of the specific contents of the extensions.

- The url is a mandatory attribute / property and identifies a retrievable extension definition that defines the content and meaning of the extension
- The url SHALL be a URL, not a URN (e.g. not an OID or a UUID), and it SHALL be the canonical URL of a StructureDefinition that defines the extension. Except for child extensions defined within complex extensions, the URL SHALL be an absolute URL.

# Modifier Extensions 
There are some cases where the information provided in an extension modifies the meaning of the element that contains it. Typically, this means information that qualifies or negates the primary meaning of the element that contains it.