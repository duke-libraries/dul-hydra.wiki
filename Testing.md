Read Chapter 9 in POODIR (Metz)

Remove unused code and associated tests!

Consider removing:
- Tests of attribute setting
- Tests of relationship setting

Avoid persisting objects where possible 
```ruby
# E.g.
allow(obj).to receive(:persisted?) { true}
```

