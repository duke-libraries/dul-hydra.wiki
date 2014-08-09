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

* Searcher - discover
* Reader - read
* Downloader - download
* Contributor - read, add_associated_objects
* Cataloger - read, download, edit (not permissions)
* Ingester - read, download, edit (not permissions), upload
* Curator - manage, grant lesser roles
* Owner - manage, grant roles

Abilities

* discover (search index)
* download_thumbnail
* read_metadata
* download_content
* read_permissions (rightsMetadata, AdminPolicy)
* edit_metadata
* add_children (add_associated)
* add_attachments (add_associated)
* add_targets (add_associated)
* upload_content
* edit_permissions
* grant_roles
* manage

Simpler

* discover (=> can download thumbnail)
* read (=> except permissions, cannot download content)
* download (content)
* add_associated_objects (only on "many" side of has_many)
* upload (content)
* edit (=> can read, but not edit permissions)
* grant_role
* manage

Roles

* Contributor
* Metadata Editor
* Asset Manager
* Curator