Initially, the preservationMetadata datastream will be used to record fixity checks as PREMIS events.

## Datastream

Name: preservationMetadata

Type: DulHydra::Datastreams::PreservationMetadataDatastream

## Indexing
```
<doc> 
  <!-- fragment -->
  <date name="fixity_check_date_dt">2013-01-08T20:46:42Z</date>
  <arr name="fixity_check_outcome_s">
    <str>PASSED</str>
  </arr>
</doc>
```

## PREMIS
```
<premis xmlns="info:lc/xmlns/premis-v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd"
    version="2.2">
  <event>
    <eventIdentifier>
      <eventIdentifierType>UUID</eventIdentifierType>
      <eventIdentifierValue>2d931510-d99f-494a-8c67-87feb05e1594</eventIdentifierValue>
    </eventIdentifier>
    <eventType>fixity check</eventType>
    <eventDateTime>2013-01-08T20:46:42Z</eventDateTime>
    <eventOutcomeInformation>
      <eventOutcome>PASSED</eventOutcome>
      <eventOutcomeDetail>
        <eventOutcomeDetailNote> <!-- JSON -->
[{"datastream_id":"DC","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"RELS-EXT","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"descMetadata","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"preservationMetadata","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"}]            
        </eventOutcomeDetailNote>
      </eventOutcomeDetail>
    </eventOutcomeInformation>
  </event>
</premis>
```