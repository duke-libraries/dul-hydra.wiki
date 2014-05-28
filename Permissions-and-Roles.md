## Summary

### Permissions (Hydra)

- Edit
- Read
- Discover

### Roles (DUL-specific)

- **Owner**
  - Can EDIT -- i.e., manage object or policy
- **Curator**
  - Has Ingester, Cataloger and Contributor abilities
  - Can grant Ingester, Cataloger and Contributor roles
  - Can grant read and discover permissions on object or policy
  - Can set or lift embargoes
  - Can modify license metadata
- **Ingester**
  - Has Cataloger and Contributor abilities
  - Can also upload
  - *This role is granted to an object's creator* (i.e., ingester)
- **Cataloger**
  - Can READ, download
  - Can edit descriptive metadata
- **Contributor**
  - Can READ
  - Can add children