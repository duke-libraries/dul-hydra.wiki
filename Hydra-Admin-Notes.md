Use `reflections` class method to get hash of relationships names

```ruby
property_names = AFModel.reflections.values.map { |r| r.options[:property] }
solr_names = property_names.map { |p| ActiveFedora::SolrService.solr_name(p, :symbol) }
```
