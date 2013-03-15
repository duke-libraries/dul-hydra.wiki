Fixity checks will be implemented only on "content" datastreams, and only for the latest version of each datastream (i.e., not on all versions of the datastream).

Each fixity check will be recorded in a new [PreservationEvent](Preservation-Events) object (eventType = 'fixity check') and associated with the object having the content datastream validated via an isPreservationEventFor relationship.

## Routine and Reporting

Each content datastream will be validated every 60 days.  Report of successful completion of fixity check or error report will be delivered to repository manager and collection owner.  Both success and error reports should include date of task, and comma-separated list for import into Excel of PID, other id, title, stored checksum, and generated checksum for each content datastream tested, and results of the test (PASS, FAIL). 

### Task

dul_hydra:check_fixity [objects=100] [period=60]

