## Role Definitions and Abilities

### Searcher

- Can DISCOVER (i.e., find through "gated discovery")

### Reader

- Acquires Searcher role
- Can READ (metadata and object properties)

### Downloader

- Acquires Reader role
- Can DOWNLOAD (i.e., access the object "content")

### Contributor

- Acquires Reader role
- Can ADD CHILDREN (e.g., Items to a Collection, Components to an Item)

### Auditor

- Acquires Reader, Downloader roles
- Can READ event logs

### Cataloger

- Acquires Reader, Downloader roles
- Can EDIT DESCRIPTIVE METADATA (but not content)

### Ingester

*This role is automatically granted to an object's creator*

- Acquires Cataloger and Contributor roles
- Can UPLOAD

### Curator

- Acquires Ingester role
- Can grant/revoke Ingester, Cataloger and Contributor roles
- Can set or lift embargoes
- Can modify license metadata

### Owner

*Only a repository administrator can grant or revoke the Owner role*

- Acquires Curator role
- Can EDIT
- Can grant/revoke Curator, Ingester, Cataloger and Contributor roles

## Roles and Policies

Roles should be inheritable via governing Admin Policy objects in a similar fashion as permissions, and is the preferred method of granting roles.
