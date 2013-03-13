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
* I am a staff member and I want to name the zip archive with the specific requesters' name.
* I am a staff member and I want to rename a zip archive.
* I am a staff member and I want to see a list of all zip archives in the repository.
* I am a staff member and need a manifest created containing metadata about each file in the zip archive.
  * Please list specific example of metadata to include
* I am a staff member and want to modify an image from the repository before it is zipped into an archive with other requested images.
  * Please list examples of specific modifications
* I am a staff member and want to replace a mistakenly selected file in the zipped archive.
* I am a staff member and want to save the zipped archive to the preferred storage mechanism of the requester (CD, DVD, FTP, Flash Drive, Hard Drive).

## Scenarios

GIVEN a content-bearing object having a source file name, 
WHEN I include the object in an export set, 
THEN the exported file name matches the source file name.

GIVEN a content-bearing object not having a source file name,
WHEN I include the object in an export set,
THEN the exported file name is generated from the PID, the datastream ID and the MIME type of the content.

GIVEN Patron requests incur a charge which needs to be collected before the images can be delivered,
WHEN a request has been completed the DPC contacts RL to inform them that the request has been completed, THEN Rubenstein Library staff handle communication with the patron.