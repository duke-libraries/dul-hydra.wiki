## Datastream

Name: fixityCheck

Type: DulHydra::Datastreams::FixityCheckDatastream

## Content
```
<fixityCheck datetime="2013-01-08T20:46:42Z">
  <outcome>PASSED</outcome>
  <outcomeDetail> <!-- JSON format, lines breaks added here for readability -->
[{"datastream_id":"DC","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"RELS-EXT","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"descMetadata","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"fixityCheck","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"}]
  </outcomeDetail>
</fixityCheck>
```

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
<premis:premis xmlns:premis="info:lc/xmlns/premis-v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd"
    version="2.2">
  <premis:event>
    <premis:eventIdentifier>
      <premis:eventIdentifierType>UUID</premis:eventIdentifierType>
      <premis:eventIdentifierValue>2d931510-d99f-494a-8c67-87feb05e1594</premis:eventIdentifierValue>
    </premis:eventIdentifier>
    <premis:eventType>fixity check</premis:eventType>
    <premis:eventDateTime>2013-01-08T20:46:42Z</premis:eventDateTime>
    <premis:eventOutcomeInformation>
      <premis:eventOutcome>PASSED</premis:eventOutcome>
      <premis:eventOutcomeDetail>
        <premis:eventOutcomeDetailNote>
[{"datastream_id":"DC","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"RELS-EXT","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"descMetadata","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"},
 {"datastream_id":"fixityCheck","datetime":"2013-01-08T20:46:42Z","checksum":"VALID"}]            
        </premis:eventOutcomeDetailNote>
      </premis:eventOutcomeDetail>
    </premis:eventOutcomeInformation>
  </premis:event>
</premis:premis>
```