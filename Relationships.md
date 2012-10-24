## Component belongs_to Item / Item has_many Components

A one-directional isPartOf relationship from Component -> Item such that a Component belongs to one and only one Item, and an Item has many (0 or more) component parts.

Component model:

`belongs_to :item, :property => :is_part_of, :class_name => 'Item'`

Item model:

`has_many :components, :property => :is_part_of, :inbound => true, :class_name => 'Component'`

Example from Rails console:

    > c = Component.create
     => #<Component:-3317198817906593687 @pid="changeme:7" > 
    > i = Item.create
     => #<Item:-4257014214250004127 @pid="changeme:8" > 
    > i.components << c
     => [#<Component:-3317198817906593687 @pid="changeme:7" >] 
    > c.item
     => #<Item:-3138316514265547563 @pid="changeme:8" > 
