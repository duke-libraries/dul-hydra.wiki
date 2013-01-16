## Datastream

Class: DulHydra::Datastreams::PremisEventDatastream

Implements the PREMIS Event entity as XML.

## Model

Name: PreservationEvent
Datastream: eventMetadata (DulHydra::Datastreams::PremisEventDatastream)

Records a preservation event according to the PREMIS Event metadata recommendation.

## Fixity Check

```
<event xmlns="info:lc/xmlns/premis-v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd"
    version="2.2">
  <!-- linkingObjectIdentifier example for fixity check (i.e., datastream version checksum validation) -->
  <linkingObjectIdentifier>
    <linkingObjectIdentifierType>datastream</linkingObjectIdentifierType>
    <linkingObjectIdentifierValue>info:fedora/changeme:123/datastreams/RELS-EXT?asOfDateTime=2013-01-15T15:07:31.533Z</linkingObjectIdentifierValue>
  </linkingObjectIdentifier>
  <eventType>fixity check</eventType> <!-- PREMIS-defined value -->
  <eventDetail>Datastream checksum validation</eventDetail> <!-- Standard local description -->
  <!-- eventIdentifier may not be strictly necessary since a UUID could be generated on export.
       Alternatively, the Fedora PID of the PreservationEvent object could be used. 
       As a default, however, an auto-generated UUID has the virtue of keeping the datastream decoupled
       from the model.
    -->
  <eventIdentifier>
    <eventIdentifierType>UUID</eventIdentifierType>
    <!-- UUID generated with SecureRandom#uuid -->
    <eventIdentifierValue>464c46dc-6522-4fa6-9f16-f166fabe196f</eventIdentifierValue>
  </eventIdentifier>
  <eventDateTime>2013-01-15T15:07:32.040Z</eventDateTime>
  <eventOutcomeInformation>
    <eventOutcome>PASSED</eventOutcome> <!-- "PASSED" or "FAILED" -->
  </eventOutcomeInformation>
</event>
```

## Indexing
```
<doc> 
  <!-- ... -->
  <!-- value of eventDateTime for last event -->
  <date name="fixity_check_date_dt">2013-01-08T20:46:42Z</date>
</doc>
```