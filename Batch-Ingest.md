Duke University Libraries has a number of digitized collections (primarily, still images) whose digital master files are stored on a file system and for which metadata (descriptive and technical) exists in various formats and locations.  The initial goal of our batch ingest process is to facilitate the ingest of these master files and associated metadata into a preservation repository.  Public access to these collections is handled through a separate system so we are not currently concerned either with public access or with ingest of access derivatives.

# History (v1.0)
Version 1.0 of the batch ingest process accomplished the intended goal but with code that was not well-designed.

# Re-Design (v1.1)
A major re-factoring of the process is underway for v1.1.  At the time of this writing, the refactoring work in progress can be found in the batch-ingest branch.  

## Ingest Batch Objects
A key aspect of the new design is the introduction of an **IngestBatchObject** ActiveRecord model just prior to the actual ingest action.  (IngestBatchObject extends a BatchObject model, with an eye toward possible later development of an UpdateBatchObject model.)  Each IngestBatchObject object represents a single object that is to be ingested into the repository.  It is intended to contain all the information needed to properly create the corresponding ActiveFedora object, including attributes for (ActiveFedora) model and object label, as well as related BatchObjectDatastream and BatchObjectRelationship objects containing information about the datastreams and relationships to be created during the ingest.  The IngestBatchObject model also includes an attribute for storing the Fedora PID assigned to the object at ingest.

BatchObjectDatastream 
