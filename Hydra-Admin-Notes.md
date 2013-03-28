Use `reflections` class method to get hash of relationships names

```ruby
property_names = []
AFModel.reflections.each_value do |r|
  property_names << r.options[:property]
end

solr_names = property_names.map { |p| ActiveFedora::SolrService.solr_name(p, :symbol) }
```
