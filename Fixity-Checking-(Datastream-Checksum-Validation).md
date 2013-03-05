Fixity checks will be implemented only on "content" datastreams, and only for the latest version of each datastream.

Each fixity check will be recorded in a new [PreservationEvent](Preservation-Events) object (eventType = 'fixity check') and associating it with the object having the content datastream validated via an isPreservationEventFor relationship.

### Task

dul_hydra:check_fixity objects=N

