## Requirements

* Users authorized to "act as superuser" should not be signed into `:superuser` scope by default.  Conversely, signing out of `:user` scope should sign out of `:superuser` scope (Devise default is to sign out of all scopes when signing out of default scope.)
* There are no scoped views.
* Signing in/out of `:superuser` scope should be a simple toggling.
* There is no explicit re-authentication because the user is always required to sign into `:user` scope (via [remote authentication](https://github.com/duke-libraries/devise-remote-user))

## Devise configuration

```ruby
# config block in config/initializers/devise.rb

# These setting may be commented out b/c defaults (don't have to uncomment)
config.scoped_views = false
config.default_scope = :user
config.sign_out_all_scopes = true

# This is the important part!
config.warden do |manager|
  # The signed-in superuser has to be serialized/deserialized
  # into/from session to persist across requests.  
  # This example assumes that your regular user model is `User`.
  manager.serialize_into_session(:superuser) { |superuser| superuser.id }
  manager.serialize_from_session(:superuser) { |id| User.find(id) }
end
```