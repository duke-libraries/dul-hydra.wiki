## Datastream

Name: fixityCheck

Type: DulHydra::Datastreams::FixityCheckDatastream

## Content
```
<fixityCheck> <!-- maps to PREMIS event of eventType 'fixity check' -->
  <dateTime>2013-01-01T09:08:46-05:00</dateTime> <!-- PREMIS event/eventDateTime -->
  <outcome>pass</outcome> <!-- PREMIS event/eventOutcomeInformation/eventOutcome -->
  <outcomeDetail>         <!-- PREMIS event/eventOutcomeInformation/eventOutcomeDetail -->                       
    <datastream>          <!-- one element for each datastream having checksum enabled -->
      <id>DC</id>         <!-- datastream ID -->
      <asOfDateTime>2013-01-01T09:08:46-05:00</asOfDateTime> <!-- asOfDateTime used to retrieve datastream -->
      <validated>true</validated>                            <!-- result of datastream validateChecksum -->
    </datastream>
  </outcomeDetail>
</fixityCheck>
```
