Fixity checks are executed daily on a limited number of repository objects. For each object a "fixity check event" is recorded in the database (not the repository) with the results of checksum validations of all its current datastreams (latest versions only).

Fixity should be checked on each object at 60-day intervals.

### Rake Task

```sh
$ rake dul_hydra:batch:fixity_check period=60DAYS limit=10000
```
