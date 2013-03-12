## Dependencies

* mime-types
* paperclip
* rubyzip

## Initialization

Run `bundle install`

Run `rake db:migrate` and `rake db:test:prepare`

## User Stories

* I am a staff member and I want to delete the zip file, but retain the export set for possible future re-generation.
* I am a staff member and I want to re-generate the zip archive for an export set.
* I am a repository administrator and I want to remove old zip archives but retain the export sets.
