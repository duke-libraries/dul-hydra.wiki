```ruby
object.grant :read, :to => :user, :name => 'user@example.com'
# equivalent to:
object.permissions = [{:type => 'user', :name => 'user@example.com', :access => 'read'}]

object.grant :edit, :to => :group, :name => 'editors'

object.grant :read, :to => :public
# equivalent to:
object.grant :read, :to => :group, :name => 'public'
# or:
object.permissions = [{:type => 'group', :name => 'public', :access => 'read'}]

object.grant :edit, :to => :registered

object.revoke :edit, :from => :group, :name => 'former_editors'
# equivalent to
edit_groups = object.edit_groups
edit_groups.delete('former_editors')
object_edit_groups = edit_groups

object.revoke :all, :from => :user, :name => 'user@example.com'
object.revoke :all, :from => :all
```