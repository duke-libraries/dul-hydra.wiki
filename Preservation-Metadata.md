Initially, the preservationMetadata datastream will be used to record fixity checks as PREMIS events.

## Datastream

Name: preservationMetadata

Type: DulHydra::Datastreams::PreservationMetadataDatastream

## Indexing
```
<doc> 
  <!-- ... -->
  <!-- value of eventDateTime for last event -->
  <date name="fixity_check_date_dt">2013-01-08T20:46:42Z</date>
</doc>
```

## PREMIS
```
<premis xmlns="info:lc/xmlns/premis-v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="info:lc/xmlns/premis-v2 http://www.loc.gov/standards/premis/v2/premis.xsd"
    version="2.2">
  <event>
    <linkingObjectIdentifier>
      <!-- linkingObjectIdentifierType is a Datastream ID -->
      <linkingObjectIdentifierType>RELS-EXT</linkingObjectIdentifierType>
      <!-- linkingObjectIdentifierValue is the CreateDate of the datastream version
           (each datastream, even if unversionable, has at least one version). 
           Use this value for the asOfDateTime parameter of Fedora getDatastream API call
           to retrieve the datastream version corresponding to this event. -->
      <linkingObjectIdentifierValue>2013-01-15T15:07:31.533Z</linkingObjectIdentifierValue>
    </linkingObjectIdentifier>
    <eventType>fixity check</eventType> <!-- PREMIS-defined value -->
    <eventDetail>Datastream version checksum validation</eventDetail>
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
</premis>
```