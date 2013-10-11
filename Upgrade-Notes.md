### 1.2

* Destroy users before running db migrations: `User.destroy_all`
* Run `rake db:migrate`
* Run `rake assets:clean assets:precompile`
* Reindex AdminPolicy objects at console: `AdminPolicy.find_each { |apo| apo.update_index }`
* Delete all non-AdminPolicy objects (except, of course, for the Fedora system objects): `RAILS_ENV=production rake repo:delete_range namespace='duke' start=1 stop=nnnn`, where `nnnn` is the highest numbered `duke:*` object
* Reset Fedora PID starting point
  * Delete (only) row in fedora3.pidGen table in MySQL database: `delete from pidGen`
  * Restart Fedora
* Ingest Kwilecki and Vica collections 

### 1.3