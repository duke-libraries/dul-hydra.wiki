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

```
<event xmlns="info:lc/xmlns/premis-v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd"
    version="2.2">
  <linkingObjectIdentifier>
    <!-- 
         linkingObjectIdentifier should provide precise datastream and version information
         (using the create date of the datastream, since that's what the Fedora API uses
          to retrieve datastream versions) 
    -->
    <linkingObjectIdentifierType>datastream</linkingObjectIdentifierType>
    <linkingObjectIdentifierValue>info:fedora/changeme:123/datastreams/content?asOfDateTime=2013-01-15T15:07:31.533Z</linkingObjectIdentifierValue>
  </linkingObjectIdentifier>
  <eventType>fixity check</eventType> <!-- LoC/PREMIS vocabulary term -->
  <eventDetail>Datastream checksum validation</eventDetail> <!-- local description -->
  <!-- 
       eventIdentifier may not be strictly necessary since a UUID could be generated on export.
       Alternatively, the Fedora PID of the PreservationEvent object could be used. 
       As a default, however, an auto-generated UUID has the virtue of keeping the datastream decoupled
       from the model, and is easily implemented in the datastream template.
    -->
  <eventIdentifier>
    <eventIdentifierType>UUID</eventIdentifierType>
    <!-- UUID generated with SecureRandom#uuid -->
    <eventIdentifierValue>464c46dc-6522-4fa6-9f16-f166fabe196f</eventIdentifierValue>
  </eventIdentifier>
  <!--eventDateTime conforms to PREMIS recommendation as well as Solr date/time format -->
  <eventDateTime>2013-01-15T15:07:32.040Z</eventDateTime> 
  <eventOutcomeInformation>
    <eventOutcome>PASSED</eventOutcome> <!-- local controlled vocabulary terms "PASSED" or "FAILED" -->
  </eventOutcomeInformation>
</event>
```