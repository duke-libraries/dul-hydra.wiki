Fixity checks will be implemented only on "content" datastreams, and only for the latest version of each datastream.

Each fixity check will be recorded in a new PreservationEvent object and associating it with the object having the content datastream validated via an isFixityCheckFor relationship.  (Should we use isPreservationEventFor?)