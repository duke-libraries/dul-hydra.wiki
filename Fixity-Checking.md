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