### 3.1

- In config/environments/production.rb, remove line `DulHydra::Services::Antivirus.load!`
- In local_env.yml, add appropriate setting for METADATA_FILE_CREATORS_GROUP.

### ddr-models 1.3.0

- In local_env.yml, add appropriate setting for COLLECTION_CREATORS_GROUP.
- Ensure that clamd is running.
- Configure Ddr::Antivirus to use `:clamd` adapter.

### ddr-models 1.1

Reindex all repository objects due to change in how permalinks are indexed

### ddr-models 1.0

Run SQL update:

```sql
update events set type = concat("Ddr::Events::", type);
```

### 3.0

#### Prerequisites ####

**Upgrade to ruby 2.1**

* Update RVM **[DONE - installed ruby-2.1.3]**
```sh
$ rvm get stable
$ rvm install 2.1
$ rvm use 2.1
$ rvm gemset use dul-hydra --create
```
* In project root create or update .ruby-version (content: "ruby-2.1.2" or whatever version gets installed) and .ruby-gemset ("dul-hydra").  These files should also be added to ~/.gitignore_global.  **[DONE]**
* If you're in the project root, CD out and back.  This will tell RVM to create a new gemset. Then ... **[DONE]**
```sh
$ bundle install
$ gem install passenger
$ passenger-install-apache2-module
```
* Update the puppet Apache config in SVN with the new passenger directives **[DONE]**

**External file storage**

* Update Fedora policy enforcement!!! **[DONE - and Tomcat restarted]**
* Create base directory for external files on server (not mounted volume) -- this is what we will point to in the config. Chown to effective user. **[DONE]**
* Create base directory for external files on mounted volume. Chown to effective user. **[DONE]**
* Create 0-9a-f subdirs on the mounted volume **[DONE]**
```sh
$ mkdir a b c d e f 0 1 2 3 4 5 6 7 8 9
```
* Create 0-9a-f symlinks on server pointing to subdirs on mounted volume **[DONE]**
* Environment variables (set in config/local_env.yml via puppet): **[DONE]**
  * `EXTERNAL_FILE_STORE` - base directory for external file store on server.
  * `EXTERNAL_FILE_SUBPATH_PATTERN` - Pattern for external file subpath generation (e.g., `-/-/--/--`)

**Database**

* Create dummy delayed_jobs table so that migration dropping it will work. **[DONE]**
```sh
mysql> create table delayed_jobs (name varchar(100));
```

**MySQL2 gem upgrade** **[DONE]**
```sh
$ bundle update mysql2
```

**NOID**

Set env var `MINTER_STATEFILE`. **[DONE]**

#### Upgrade Procedures

##### After application stopped but before code is updated

* Run script to dump Admin Policy objects **[DONE]**
```sh
$ rails runner -e production ~/bin/dump_admin_policies.rb
```

* Stop Resque pool manager and workers **[DONE]**
```sh
$ kill -9 [pid of pool manager]
```

##### After code is updated

* `bundle install` **[DONE]**

* `RAILS_ENV=production rake db:migrate` **[DONE]**

* Run script to convert OM descMetadata datastreams to RDF. **[DONE]**
```sh
$ rails runner -e production ~/bin/convert_om_desc_metadata_to_rdf.rb
```

* Run script to replace Admin Policy objects with Collection objects. **[DONE]**
```sh
$ rails runner -e production ~/bin/admin_policy_to_collection.rb
```

* CAN REMOVE MAINTENANCE REDIRECT FROM APACHE **[DONE]**

* RE-ENABLE FIXITY CHECK CRON JOB **[DONE]**

* Re-start Resque Pool **[DONE]**
```sh
resque-pool --daemon --environment production
```

* (Can be delayed) Run script to assign permanent ID's to all objects without them. **[DONE]**
```sh
$ rails runner -e production ~/bin/assign_permanent_ids.rb
```

* (Can be delayed) Run script to delete Admin Policy objects **[DONE]**
```sh
$ rails runner -e production ~/bin/delete_admin_policies.rb
```

* (Optional; can be delayed) Run script to double-check admin policy to collection migration **[DONE]**
```sh
$ rails runner -e production ~/bin/double-check-admin-policy-to-collection-migration.rb
```

### 2.0

**Prerequisites** (may be done before updating code)

* ClamAV
  * Install `clamav` and `clamav-devel` packages.
* Redis/Resque
  * Install `redis` package.
  * Copy config files:
```sh
cp -p config/redis.yml.sample config/redis.yml
cp -p config/resque-pool.yml.sample config/resque-pool.yml
```
  * Configure redis service to start at server start-up.
```
$ sudo /sbin/chkconfig --level 2345 redis on
```
* Additions to `config/local_env.yml`:
  * HELP_URL 
  * CONTACT_EMAIL

#### Upgrade Procedures (after code is updated)

* Stop delayed_job
```sh
$ script/delayed_job stop
```
* Run 
```sh
$ bundle install
```
* Add to `config/environments/production.rb`:
```ruby
DulHydra::Services::Antivirus.load!
```
* Start resque pool:
```sh
$ resque-pool --daemon --environment production
```
* Run rake tasks 
  * `db:migrate`
  * `assets:clean`
  * `assets:precompile`
* Restart httpd
* IMPORTANT! Fixity checks should not run until the post-upgrade procedures are complete. Due to internal changes in how fixity checks generate event records, the Solr index could become out of sync with the data (i.e., not reflecting the latest fixity check).

**Post-upgrade**

* Run script to convert inline descMetadata datastreams to managed and add the Duke terms XML namespace:
```sh
$ RAILS_ENV=production rails runner ~/bin/add_duke_terms_to_desc_metadata.rb > log/add_duke_terms_to_desc_metadata.log
```
* Create roles based on the legacy ability group map at `config/ability_group_map.yml`.
* Fix converted EventLog records:
```
mysql> update events set type = 'UpdateEvent' where type = 'update';
mysql> update events set type = 'CreationEvent' where type = 'create';
```
* PreservationEvents to Events - 1 - Pre-conversion info: 
```ruby
# Rails console
Event.count
PreservationEvent.count
PreservationEvent.where(event_type: "fixity check").count
PreservationEvent.where(event_type: "validation").count
PreservationEvent.where(event_type: "ingestion").count
PreservationEvent.where.not(event_type: ["ingestion", "validation", "fixity check"]).count # should be 0
```
* PreservationEvents to Events - 2 - Run SQL script:
```sh
$ mysql < db/sql/PreservationEventsToEvents.sql
```
* PreservationEvents to Events - 3 - Check conversion:
```ruby
# Rails console
Event.count # should = before Event.count + PreservationEvent.count
IngestionEvent.count
ValidationEvent.count
FixityCheckEvent.count
```
  * Sanity check
```
mysql> select distinct type from events order by type;
+------------------+
| type             |
+------------------+
| CreationEvent    |
| FixityCheckEvent |
| IngestionEvent   |
| UpdateEvent      |
| ValidationEvent  |
+------------------+
```
* Reindex all records:
```sh
$ RAILS_ENV=production rake dul_hydra:solr:index_all
```
* Re-enable fixity checking if it was temporarily disabled.

**Cleanup**

* Delayed Job
  * Uninstall `delayed_job_active_record` and `delayed_job` gems.
  * Delete `monitor.sh`, `delayed_job` and `run_delayed_job` from `script` directory if present.
  * Drop `delayed_jobs` table from the database.
* Delete `config/ability_group_map.yml`.

### 1.4

* Rails has been upgraded to version 4 -- see [Upgrading-to-Rails-4](Upgrading-to-Rails-4).
* Install the [dependencies for hydra-derivatives](https://github.com/projecthydra/hydra-derivatives#dependencies)
  * Install FITS in /srv/fits-[version] and soft link /srv/fits.
  * Add /srv/fits to PATH
* Make sure there is a copy of any relevant metadata file profile files (e.g,. `contentdm_export.yml`) in config/metadata_file_profiles directory.  See `config/metadata_file_profiles/metadata_file_profile.yml.sample` for a sample file.
* Run `rake db:migrate`
* Run `rake dul_hydra:upgrade:export_sets`
* Run `rake dul_hydra:upgrade:original_file_names`
* Run `rake assets:precompile`
* Add `SUPERUSER_GROUP` with the appropriate value to `config/local_env.yml`
* Update the production environment config (`config/environments/production.rb`):
  * REMOVE `ActionMailer::Base.default`.
  * ADD `config.action_mailer.default_options`, setting `:from` and `:reply_to` appropriately.

### 1.3

* Must have copy of `local_env.yml` in config directory.  Content must include `SECRET_TOKEN` key having value generated by `rake secret`.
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