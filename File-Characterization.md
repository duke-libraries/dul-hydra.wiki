Please discuss the technical characteristics you would like to see collected for ingested files.

**Jim**
I'd like to see the following:
* Format
* Version
* Validity (whether files conforms to the format specification. Tools only do this for some formats)
* Well-formedness (also only available for some formats)
* File locked (permissions set in format restricting access)

**Matthew**
I second everything on Jim's list. Also:
* Filetype/MIMEtype for collection profiling)
* MACtimes  Dates prior to and independent of repository.--not get-able from FITS unless that's been built-in more recently
* Filesize 

If we're running a tools such as FITS on ingest, how feasible is it to save that output as an additional datastream? I don't necessarily want everything FITS spits out to be indexed, but would like the ability to access that information at some later date.

**Winston**
* If Format (above) doesn't include Operating System, I think that could be useful.   (May have only the name of the application used to create the file)