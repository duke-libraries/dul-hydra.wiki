See also https://github.com/projecthydra/active_fedora/wiki/Relationships.

## Parent/Child methods and indexing

All "child" objects (child belongs_to parent) should have aliases:

    #parent
    #parent=

All "parent" objects (parent has_many children) should have alias:

    #children
