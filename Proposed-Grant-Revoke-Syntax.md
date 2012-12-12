```ruby
object.permissions.grant :read, :to => :user, :name => 'user@example.com'
# current API
object.permissions = [{:type => 'user', :name => 'user@example.com', :access => 'read'}]

object.permissions.grant :edit, :to => :group, :name => ['editors', 'admins']
# current API
object.permissions = [{:type => 'group', :name => 'editors', :access => 'edit'}, 
                      {:type => 'group', :name => 'admins', :access => 'edit'}] 

object.permissions.grant :read, :to => :public
# or
object.permissions.grant :read, :to => :group, :name => 'public'
# current API
object.permissions = [{:type => 'group', :name => 'public', :access => 'read'}]

# another example
object.permissions.grant :edit, :to => :registered

# revoke is harder with the current API
object.permissions.revoke :edit, :from => :group, :name => 'former_editors'
# current API (?)
edit_groups = object.edit_groups
edit_groups.delete('former_editors')
object.edit_groups = edit_groups

object.permissions.revoke :all, :from => :user, :name => 'user@example.com'
# or (have to do all this?)
object.permissions.revoke :discover, :from => :user, :name => 'user@example.com'
object.permissions.revoke :read, :from => :user, :name => 'user@example.com'
object.permissions.revoke :edit, :from => :user, :name => 'user@example.com'

# clear permissions
object.permissions.revoke :all, :from => :all
# or
object.permissions.clear!
# current API
object.rightsMetadata.clear_permissions!
```