# V2.x

HL7 v2 Similarities and Differences 
- Event-based: FHIR supports an event-based messaging paradigm similar to the HL7 v2 messaging structure (though, unlike HL7 v2, FHIR supports other paradigms as well including documents, REST and other service models). Refer to the Message Header resource.

- Granularity: HL7 v2's "Segment" structure provides re-usable chunks of data that roughly correspond to FHIR's idea of resources. However, HL7 v2 segments can't be independently manipulated. Additionally, not all segments have the characteristics of independent identity held by FHIR resources. Due to differences in scope and approach to extensibility, HL7 v2 segments and data types are frequently cluttered with data elements that are not used by (or even understood by) the majority of implementations.

Segments can be composed into repeating and/or optional collections called "groups" to represent full healthcare business objects. For example, the "Order" component of an OMP (Pharmacy/Treatment Order Message) includes:

- an ORC segment dealing with workflow aspects of the order
- an RXO segment dealing with pharmacy-specific order aspects
- optional TQ1 and TQ2 segments describing the timing of the order
- optional NTE segments dealing with supplemental notes or rendering of the order
- optional RXR segments describing route information


The HL7 v2 approach to granularity emphasizes re-use of "patterns" of information.
Extensibility: HL7 v2 provides an extensibility mechanism through the use of "Z-segments"