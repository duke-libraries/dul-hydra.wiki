*** THIS PAGE IS SUPERSEDED ***

## Datastream

Class: `DulHydra::Datastreams::PremisEventDatastream`

Records a preservation event according to the [PREMIS](http://www.loc.gov/standards/premis/) v2.2 Event entity metadata recommendation.

## Model

Name: PreservationEvent

Datastream: eventMetadata (`DulHydra::Datastreams::PremisEventDatastream`)

Has a `belongs_to` relationship via `for_object` (through `isPreservationEventFor`) to the object on which the event was performed.

## Vocabulary

http://id.loc.gov/vocabulary/preservationEvents

## Relationships

The intention is for the relationship in Fedora to be generic, and to use the `eventType` value of the PREMIS event metadata to distinguish different types of events.  This attribute should be indexed for maximum performance.

`isPreservationEventFor` - The primary relation from the PreservationEvent to the object on which the preservation event was performed.

`hasPreservationEvent` - Relation from the object on which the preservation event was performed to the PreservationEvent object.

Predicate Mappings:

```
http://id.loc.gov/vocabulary/preservationEvents#:
    :is_preservation_event_for: isPreservationEventFor
    :has_preservation_event: hasPreservationEvent
```

## Model Mixin

Module: `DulHydra::Models::HasPreservationEvents`

Adds a `has_many` inbound relationship (through `isPreservationEventFor`) via `preservation_events` accessor to related PreservationEvent objects.

## Indexing

TODO

## Fixity Check Example

A fixity check in this context is a Fedora object datastream checksum validation.

```xml
<event xmlns="info:lc/xmlns/premis-v2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="2.2" xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd">
  <eventDetail>DulHydra version 0.8.3</eventDetail>
  <eventIdentifier>
    <eventIdentifierType>UUID</eventIdentifierType>
    <eventIdentifierValue>1e96913f-d00f-4386-9568-1da69bf42124</eventIdentifierValue>
  </eventIdentifier>
  <eventDateTime>2013-05-17T20:06:21.902Z</eventDateTime>
  <eventType>fixity check</eventType>
  <eventOutcomeInformation>
    <eventOutcome>success</eventOutcome>
    <eventOutcomeDetail>
      <eventOutcomeDetailNote>{"DC":{"dsLabel":"Dublin Core Record for this object","dsVersionID":"DC1.0","dsCreateDate":"2013-05-17T17:14:06Z","dsState":"A","dsMIME":"text/xml","dsFormatURI":"http://www.openarchives.org/OAI/2.0/oai_dc/","dsControlGroup":"X","dsSize":404,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+DC+DC1.0","dsLocationType":null,"dsChecksumType":"SHA-256","dsChecksum":"745bbf4ce024d7b6fb15e6816355eb7ea71bc727e6bf600f391b62af3876a0a2","dsChecksumValid":true},"RELS-EXT":{"dsLabel":"Fedora Object-to-Object Relationship Metadata","dsVersionID":"RELS-EXT.1","dsCreateDate":"2013-05-17T17:14:10Z","dsState":"A","dsMIME":"application/rdf+xml","dsFormatURI":null,"dsControlGroup":"X","dsSize":560,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+RELS-EXT+RELS-EXT.1","dsLocationType":null,"dsChecksumType":"SHA-256","dsChecksum":"6ba4516c9fed5f27f962f8ffdf838bec3c4cfefbfad7ab4a7407030b5fea451e","dsChecksumValid":true},"descMetadata":{"dsLabel":"Descriptive Metadata for this object","dsVersionID":"descMetadata.1","dsCreateDate":"2013-05-17T17:14:09Z","dsState":"A","dsMIME":"text/xml","dsFormatURI":null,"dsControlGroup":"X","dsSize":367,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+descMetadata+descMetadata.1","dsLocationType":null,"dsChecksumType":"SHA-256","dsChecksum":"c917dd7a892ae6f65c3e3e72be1aacecd0f85ac3142a7b6c48de0c3480360fae","dsChecksumValid":true},"content":{"dsLabel":"Content file for this object","dsVersionID":"content.0","dsCreateDate":"2013-05-17T17:14:08Z","dsState":"A","dsMIME":"image/tiff","dsFormatURI":null,"dsControlGroup":"M","dsSize":19214904,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+content+content.0","dsLocationType":"INTERNAL_ID","dsChecksumType":"SHA-256","dsChecksum":"bb8a2c351d7671ef3fce624f4c7b4a0be09950e2d79a9a6fc5e6afe2f118cc47","dsChecksumValid":true},"digitizationGuide":{"dsLabel":"Digitization Guide Data for this object","dsVersionID":"digitizationGuide.0","dsCreateDate":"2013-05-17T17:14:09Z","dsState":"A","dsMIME":"application/xml","dsFormatURI":null,"dsControlGroup":"M","dsSize":419,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+digitizationGuide+digitizationGuide.0","dsLocationType":"INTERNAL_ID","dsChecksumType":"SHA-256","dsChecksum":"a34b517dc488086058556f6483b6d6a6f23c3959c77222aec03cd4774cca77f4","dsChecksumValid":true},"thumbnail":{"dsLabel":"Thumbnail for this object","dsVersionID":"thumbnail.0","dsCreateDate":"2013-05-17T17:14:10Z","dsState":"A","dsMIME":"image/png","dsFormatURI":null,"dsControlGroup":"M","dsSize":15680,"dsVersionable":true,"dsInfoType":null,"dsLocation":"duke:2205+thumbnail+thumbnail.0","dsLocationType":"INTERNAL_ID","dsChecksumType":"SHA-256","dsChecksum":"30c56c3c03e8f8ba0bf9979ea32337d9b8ff35fb56d5a01c0ebd8f145c9fe609","dsChecksumValid":true}}</eventOutcomeDetailNote>
    </eventOutcomeDetail>
  </eventOutcomeInformation>
  <linkingObjectIdentifier>
    <linkingObjectIdentifierType>object</linkingObjectIdentifierType>
    <linkingObjectIdentifierValue>info:fedora/duke:2205</linkingObjectIdentifierValue>
  </linkingObjectIdentifier>
</event>
```