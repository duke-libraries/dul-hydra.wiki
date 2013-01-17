The Hydra-based batch ingest process uses YAML-format "manifest" files to enumerate the objects to be ingested as well as to provide various other pieces of information needed for the ingest process.  In a typical, relatively simple case (e.g., the Vica collection), there might be three manifest files -- one for the collection, one for the items, and one for the components (e.g., images).

Some of the elements noted below can occur either at the "manifest" (i.e., top) level or at the individual object level.  Typically, object-level elements override those at the manifest level.

For convenience, we use the following directive at the top of each manifest file so that we can refer to the "keys" using either strings or symbols.  Without it, strings are needed.
`--- !map:HashWithIndifferentAccess`

