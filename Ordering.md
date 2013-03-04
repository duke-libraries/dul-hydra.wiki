Module: DulHydra::Models::Orderable

has_metadata => "ordering", :type => DulHydra::Datastreams::OrderingDatastream

```
<orderings>
  <ordering use="Master Images">
    <label>Page</label>
    <position>1</position>
  </ordering>
</orderings>
```

Jim C's comments ...
* I think the notion of "use" (like "Master Image") is separate from the notion of a type of ordering so I wouldn't put it as an attribute of "ordering".  Rather, I would add an attribute of "type" to the "ordering" element, where "type" is something like "physical", "chronological", "logical", etc.  I would make "use" ("Master Image") an attribute of the outermost element or else its own element.  To me, it refers to the object as a whole, not to any particular ordering of it vis-a-vis other objects.
* I would use the concepts of "order", "orderlabel", and "label" from the METS structMap instead of "label" and "position" as noted above.  I don't think it's safe to assume we can just prefix the "position"/"order" with the "label" to get the right result.  The METS primer has a good example of roman numeral pages preceding arabic numeral pages to illustrate this.  And to take the Vica comic book as an example, if the comic book pages were numbered, which I don't think they are, we might have something like this for the Cover image
`<order>1</order> <orderlabel>cover</orderlabel> <label>Cover</label>`
and this for the first page of the comic book per se
`<order>3</order> <orderlabel>1</orderlabel> <label>Page 1</label>`
(We may not actually need the "orderlabel" element all that much but it seems good to me to at least make provision for it, since the METS folks include it.)
* I kind of like structures/structure/Structurable better than orderings/ordering/Orderable but I don't feel real strongly about it.
```
<structures use="Master Image">
  <structure type="physical">
    <order>1</order>
    <label>Page 1</label>
  </structure>
</structures>
```