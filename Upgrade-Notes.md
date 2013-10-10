### 1.2

* Destroy users before running db migrations: `User.destroy_all`
* Run `rake db:migrate`
* Run `rake assets:clean assets:precompile`
* Reindex AdminPolicy objects at console: `AdminPolicy.find_each { |apo| apo.update_index }`

### 1.3