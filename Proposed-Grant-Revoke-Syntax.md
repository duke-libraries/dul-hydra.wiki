```ruby
object.grant :read, :to => :user, :name => 'user@example.com'
# equivalent to
object.permissions = [{:type => 'user', :name => 'user@example.com', :access => 'read'}]

object.grant :edit, :to => :group, :name => ['editors', 'admins']
# equivalent to
object.permissions = [{:type => 'group', :name => 'editors', :access => 'edit'}, 
                      {:type => 'group', :name => 'admins', :access => 'edit'}] 

object.grant :read, :to => :public
# equivalent to
object.grant :read, :to => :group, :name => 'public'
# or
object.permissions = [{:type => 'group', :name => 'public', :access => 'read'}]

object.grant :edit, :to => :registered

# revoke is harder with the current API
object.revoke :edit, :from => :group, :name => 'former_editors'
# equivalent to
# (not very elegant)
edit_groups = object.edit_groups
edit_groups.delete('former_editors')
object.edit_groups = edit_groups

object.revoke :all, :from => :user, :name => 'user@example.com'
# equivalent to
# (have to do all this?)
object.revoke :discover, :from => :user, :name => 'user@example.com'
object.revoke :read, :from => :user, :name => 'user@example.com'
object.revoke :edit, :from => :user, :name => 'user@example.com'

object.revoke :all, :from => :all
# equivalent to
object.rightsMetadata.clear_permissions!
```