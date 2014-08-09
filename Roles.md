Proposed Role Definitions and Abilities

### Searcher

- Can discover (i.e., find through "gated discovery")
- Can view thumbnail

### Reader

- Acquires Searcher role
- Can read metadata and object properties

### Downloader

- Acquires Reader role
- Can download content file

### Contributor

- Acquires Reader role
- Can add children (e.g., Items to a Collection, Components to an Item)

### Auditor

- Acquires roles:
  - Reader
  - Downloader
- Can: 
  - Read event logs
  - Run fixity checks
  - Run virus checks

### Cataloger

- Acquires roles:
  - Reader
  - Downloader
- Can edit descriptive metadata
- Cannot upload content file

### Ingester

*This role is automatically granted to an object's creator*

- Acquires roles:
  - Cataloger
  - Auditor
  - Contributor
- Can upload content file

### Curator

- Acquires Ingester role
- Can: 
  - Grant/revoke lesser roles
  - Set or lift embargoes
  - Modify license metadata
  - Deaccession (i.e., "delete")
  - Restore previous version

### Owner

*Only a repository administrator can grant or revoke the Owner role*

- Acquires Curator role
- Can grant/revoke lesser roles

## Roles and Policies

Roles should be inheritable via governing Admin Policy objects in a similar fashion as permissions, and is the preferred method of granting roles.

## Simple Mapping of Roles to Abilities

* Searcher - discover, download_thumbnail 
* Reader - read_metadata, download_thumbnail
* Downloader - read_metadata, download
* Contributor - read, download, add_children
* Auditor - read, download, virus_scan, fixity_check
* Cataloger - read, download, edit_metadata
* Ingester - read, download, add_children, add_attachment, edit_metadata, upload
* Curator - read, download, add_children, add_attachment, edit, upload, grant_role

Abilities

* discover (search index)
* download_thumbnail
* read_metadata
* download_content
* audit (virus_scan, fixity_check)
* read_policy_and_permissions (rightsMetadata, AdminPolicy)
* edit_metadata
* add_children
* add_attachment
* upload_content
* **curate**
* edit_permissions (rightsMetadata)
* edit_policy (defaultRights)
* grant_role
* manage
