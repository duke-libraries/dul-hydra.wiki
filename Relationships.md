## Component belongs_to Item / Item has_many Components

A one-directional isPartOf relationship from Component -> Item such that a Component belongs to one and only one Item, and an Item has many (0 or more) component parts.

Component model:

`belongs_to :item, :property => :is_part_of, :class_name => 'Item'`

Item model:

`has_many :components, :property => :is_part_of, :inbound => true, :class_name => 'Component'`