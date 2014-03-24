All modules are in DulHydra::Models namespace

*** INCOMPLETE -- SEE app/model/concerns/dul_hydra IN SOURCE CODE ***

### Describable
  * Provides a descriptive metadata datastream
  * Provides `title` and `identifier` accessors

### AccessControllable
  * Provides a Hydra-compliant rightsMetadata datastream

### Governable
  * Provides a `belongs_to` relationship to AdminPolicy objects
  * See [Enabling Admin Policy Use and Enforcement](Enabling-Admin-Policy-Use-and-Enforcement)

### HasContent
  * Provides a `content` datastream

### HasPreservationEvents
  * Provides a `has_many` relationship to PreservationEvent objects
  * See [Preservation Events](Preservation-Events) for more information.