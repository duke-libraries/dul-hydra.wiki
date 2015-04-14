The batch ingest process is expecting a folder layout like that outlined below.  In some cases, but not all, the expected location of various files can be overridden in the [ingest manifest]( https://github.com/duke-libraries/dul-hydra/wiki/Batch-Ingest-Manifest-Files).

`<base>` represents the base directory being used to hold the folder layout (e.g., `/srv/fedora-working/ingest/KWL/`
```
 <base>
 |
 |--collection
 |
 |--component
 |
 |--item
 |
 |--manifests
 |
 |--target
```

The `manifests` directory contains the various manifests used for the ingest (e.g., `collection.yml`, `item.yml`, `component.yml`).

The `collection`, `component`, `item`, and `target` directories contain data pertinent to the ingest of that particular type of object.  (Not all ingests will include all types of objects.)  Each of these object type directories will contain at least the following directories:  (Note: In the current version of the batch ingest process, these directories must exist for each object type prior to the start of the ingest process.  Eventually this will be fixed so that the process creates any it needs that are not already there.)

```
<object-type>
 |
 |--log
 |
 |--master
 |
 |--qdc
```

In addition, any given object-type may also contain any or all of the following directories, as pertinent to that particular object type in this particular ingest:

```
 |
 |--checksum
 |
 |--contentdm
 |
 |--contentmetadata
 |
 |--digitizationguide
 |
 |--dpcmetadata
 |
 |--fmpexport
 |
 |--jhove
 |
 |--marcxml
 |
 |--tripodmets
```