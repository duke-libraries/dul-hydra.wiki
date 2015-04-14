The batch manifest file and any files which it references are considered the authoritative source against which a batch ingest is validated.  The list of objects in the batch manifest file is considered the authoritative list of objects which should have been ingested in the batch.

The batch ingest validation process verifies the following for all objects in a given batch:
* that there is an object (in the manifest file) that does not appear in the master file
* that the master file entry for an object (in the manifest file) does not have a Fedora PID recorded
* that the object can be retrieved from Fedora and conforms to the expected content model (e.g., Collection, Item, Component)
* that all object datastreams with stored checksums pass Fedora's internal checksum validation test
* that the object retrieved from Fedora contains all the datastreams referenced for it in the manifest file and each of those datastreams contains content of some form
* that, if an external checksum exists for the content datastream (of a Component), the checksum of the datastream in Fedora matches the external checksum

Possible additional validations to add:
* that the object passes Fedora's own internal validation check
* that, if an object has a parent-child relationship with another object, that relationship is correctly represented in Fedora
