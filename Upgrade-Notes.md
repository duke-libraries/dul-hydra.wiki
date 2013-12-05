### 1.3

* Must have copy of `grouper.yml` in config directory. 
* Must have copy of `ability_group_map.yml` in config directory. 
* Must have copy of `folder_ingest.yml` in config directory.
* Run `RAILS_ENV=production rake db:migrate`
* Run `rake assets:precompile`

### 1.2

* Destroy users before running db migrations: `User.destroy_all`
* Run `rake db:migrate`
* Run `rake assets:clean assets:precompile`
* Reindex AdminPolicy objects at console: `AdminPolicy.find_each { |apo| apo.update_index }`
* PreservationEvents are handled differently in v1.2 than they are in v1.1. They were ActiveFedora objects in v1.1 and are ActiveRecord objects in v1.2.  We have not created a mechanism for converting v1.1 PreservationEvents into v1.2 PreservationEvents.  Our strategy instead is to be delete the v1.1 objects and re-ingest them under v.1.2.
 * Delete all non-AdminPolicy objects (except, of course, for the Fedora system objects): `RAILS_ENV=production rake repo:delete_range namespace='ns' start=mmmm stop=nnnn`
 * Reset Fedora PID starting point if desired
   * Delete the only row in the Fedora database pidGen table: `delete from pidGen`
   * Restart Fedora
 * (Re-)Ingest objects
