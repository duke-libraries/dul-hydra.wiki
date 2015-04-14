#Basic Folder and File Structure#

A top-level folder is created to contain directly or indirectly the files and metadata to be ingested into a particular collection.  This top-level collection folder contains a sub-folder for each item to be ingested for that collection.  Each item sub-folder contains the content files to be ingested for that item.

When the top-level collection folder is processed for ingest, an Item object will be created in the repository for each item sub-folder and a child Component object will be created for each file in the item sub-folder.  We could either require that the Collection object already exist or provide an option to have it created as part of the process.

#Metadata#

##Descriptive Metadata##

Descriptive metadata is contained in one or more delimited text files with the folder structure.  (Define "with the folder structure")

The first column in each row is reserved and is used to designate the object to which the metadata in the rest of the row applies.  (Does this refer to provided identifier, filename, or other?)

If the first column is blank, then the metadata in the row applies to the object represented by the folder containing the metadata file -- e.g., if the metadata file is in the top-level collection folder, then a blank first column means that the row contains metadata for the Collection object; if the file is in an item sub-folder, a blank first column means that the row contains metadata for the corresponding Item object.  (I like this.)

If the first column is not blank, it designates the object in the folder containing the metadata file to which the metadata applies.  If the metadata file is in the top-level collection folder, a non-blank first column must contain the name of an item sub-folder (meaning the metadata applies to that Item object).  If the metadata file is in an item sub-folder, a non-blank first column must contain the name of a file in that folder (meaning the metadata applies to that Component object).

##Structural Metadata##

An item sub-folder may optionally contain a structural metadata text file.  If present, this file contains a list of the names of the content files in the item sub-folder and is used to set the order of the Component objects for the Item.  If this file is not present, the Component objects are arbitrarily ordered for the Item (typically, the order in which they are actually ingested into the repository).

[There may be other aspects of structural metadata that we will want to add to this file.]

##Administrative Metadata##

[Should we make a provision for administrative metadata in the standard ingest format?]

#Additional Variants to Consider#

##Simplified Structure for Collections without Compound Items##

Consider providing a simplified version of the above structure for the case where each item contains a single file.  In this simplified version, the top-level collection folder would contain the content files directly.  Processing would create an Item with a single child Component for each file.