Fixity checks will be implemented only on `content` datastreams, and only for the latest version of each datastream.

Each fixity check will be recorded in a new PreservationEvent object and associating it with the object having the content datastream validated.  The objects will be related thusly:

PreservationEvent isFixityCheckFor ContentBearingObject

This relationship is implemented in the HasContent