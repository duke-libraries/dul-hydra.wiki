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
* I am a staff member and I want to name the export set with the specific requesters' name.
* I am a staff member and I want to rename an export set.
* I am a staff member and I want to see a list of all export sets.
* I am a staff member and need a manifest created containing metadata about each file in the export set.
  * File name
  * Component title, if available
  * Item title
  * Collection title
  * README.txt
* I am a staff member and want to replace a mistakenly selected file in the zipped archive.

## Scenarios

GIVEN a content-bearing object having a source file name, 
WHEN I include the object in an export set, 
THEN the exported file name matches the source file name.

GIVEN a content-bearing object not having a source file name,
WHEN I include the object in an export set,
THEN the exported file name is generated from the PID, the datastream ID and the MIME type of the content.