- Migrate user information in events to the user_key column so that the table can be disassociated from the users table.

```ruby
Ddr::Events::Event.where.not(user_id: nil).each do |event|
  user = User.find(event.user_id)
  if user
    event.user = user
    event.save!
  end
end
```