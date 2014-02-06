Cf. [Upgrading Rails 3.2 to 4.0](http://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-3-2-to-rails-4-0)

* Remove `config.action_dispatch.best_standards_support` from any environments that have it (e.g., config/environments/development.rb)
* Remove `config.whiny_nils` from any environments that have it (e.g., config/environments/development.rb and config/environments/test.rb)
* Set `config.eager_load` as follows in respective config/environments/*.rb:
  * development - false
  * test - false
  * production - true
* Remove `config.active_record.auto_explain_threshold_in_seconds` from any environments that use it (e.g., config/environments/development.rb)
* Remove `config.active_record.mass_assignment_sanitizer` from any environments that use it (e.g., config/environments/development.rb and config/environments/test.rb)
* Create entry for SECRET_KEY_BASE in local_env.yml -- can use `rake secret` to generate value

 