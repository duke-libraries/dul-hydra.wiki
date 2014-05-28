## Role Definitions and Abilities

### Browser

- Can DISCOVER

### Reader

- Acquires Browser role
- Can READ (but not download)

### Consumer

- Acquires Reader role
- Can READ, DOWNLOAD

### Contributor

- Acquires Reader role
- Can ADD CHILDREN (to objects that have children)

### Cataloger

- Acquires Consumer role
- Can EDIT DESCRIPTIVE METADATA (but not content)

### Ingester

- Acquires Cataloger and Contributor roles
- Can UPLOAD
- *This role is automatically granted to an object's creator* and is perhaps not often explicitly granted.

### Curator

- Acquires Ingester role
- Can grant/revoke Ingester, Cataloger and Contributor roles
- Can set or lift embargoes
- Can modify license metadata

### Owner

- Acquires Curator role
- Can EDIT
- Can grant/revoke Curator, Ingester, Cataloger and Contributor roles
- Only a repository administrator (superuser) can grant or revoke the Owner role

## Roles and Policies

Roles should be inheritable via governing Admin Policy objects in a similar fashion as permissions, as is the preferred method of granting roles.

## Roles and Child Objects

Child objects -- e.g., Items of Collections, or Components of Items -- should "inherit" the roles of their parents, either by Admin Policy (preferred) or explicit assignment. 