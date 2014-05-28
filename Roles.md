- **Contributor**
  - Can READ
  - Can add children

- **Cataloger**
  - Can READ, download
  - Can edit descriptive metadata (cannot edit rights or upload)

- **Ingester**
  - Has Cataloger and Contributor abilities
  - Can also upload
  - *This role is granted to an object's creator* (i.e., ingester)

- **Curator**
  - Has Ingester, Cataloger and Contributor abilities
  - Can grant/revoke Ingester, Cataloger and Contributor roles
  - Can grant/revoke read and discover permissions (not edit) on object or policy
  - Can set or lift embargoes
  - Can modify license metadata

- **Owner**
  - Can EDIT
  - Can grant/revoke Curator, Ingester, Cataloger and Contributor roles
  - Only a repository administrator can grant or revoke the Owner role
