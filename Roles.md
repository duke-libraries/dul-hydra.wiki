- **Contributor**
  - Can READ
  - Can add children

- **Cataloger**
  - Can READ, download
  - Can edit descriptive metadata (cannot edit rights or upload)

- **Ingester**
  - Has Cataloger and Contributor abilities
  - Can also upload
  - *This role is automatically granted to an object's creator* and is perhaps not often explicitly granted.

- **Curator**
  - Has Ingester, Cataloger and Contributor abilities
  - Can grant/revoke Ingester, Cataloger and Contributor roles
  - Can grant/revoke read and discover permissions (not edit) 
  - Can set or lift embargoes
  - Can modify license metadata

- **Owner**
  - Can EDIT
  - Can grant/revoke Curator, Ingester, Cataloger and Contributor roles
  - Only a repository administrator (superuser) can grant or revoke the Owner role

## Roles and Policies

Roles should be inheritable via governing Admin Policy objects in a similar fashion as permissions, as is the preferred method of granting roles.

## Roles and Child Objects

Child objects -- e.g., Items of Collections, or Components of Items -- should "inherit" the roles of their parents, either by Admin Policy (preferred) or explicit assignment. 