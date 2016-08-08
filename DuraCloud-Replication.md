```
info:fedora/duke:112223/adminMetadata/adminMetadata.1

{Object internal URI}/{Datastream ID}/{Datastream Version ID}

echo -n "info:fedora/duke:112223/adminMetadata/adminMetadata.1" | md5sum
0000d8aba0226ded336332a8e5c4bc05
```

Ruby

```ruby
URI.encode_www_form_component("info:fedora/duke:112223/adminMetadata/adminMetadata.1")
# "info%3Afedora%2Fduke%3A112223%2FadminMetadata%2FadminMetadata.1" 
```

File (relative to FEDORA_HOME/data/datastreamStore)

0/0/00/info%3Afedora%2Fduke%3A112223%2FadminMetadata%2FadminMetadata.1