## Integration Tests

### Logging in a user 

Add to spec file:

```ruby
RSpec.configure do |c|
  Warden.test_mode!
end
```

Login user:

```ruby
login_as(user, :scope => :user, :run_callbacks => false) 
```

After test:

```ruby
Warden.test_reset!
```
