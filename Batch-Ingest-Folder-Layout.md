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
