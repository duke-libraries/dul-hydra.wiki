Items in admin set "dvs"

`{!join%20from=internal_uri_ssi%20to=is_member_of_collection_ssim}admin_set_ssi:dvs`

```ruby
Ddr::Index::Query do
  raw "{!join from=internal_uri_ssi to=is_member_of_collection_ssim}admin_set_ssi:dvs"
  fields :is_member_of_collection, :id, :permanent_id, Ddr::Index::Fields.descmd
end
```

Components in admin set "dvs"

`{!join%20from=internal_uri_ssi%20to=collection_uri_ssim}admin_set_ssi:dvs`

