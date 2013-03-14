### Delete an object from Fedora

    $ rake repo:delete pid=changeme:1

### Delete a range of objects from Fedora

**Example.** Delete `changeme:1` through `changme:10`:

    $ rake repo:delete_range namespace=changeme start=1 stop=10

### Run rake spec using a specific seed

    $ rake spec SPEC_OPTS="--order random:16727"