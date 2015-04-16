#Content Modeling#

- Collection: One collection object will be created for the NESCent materials.
- Item: An item object will be created for each NESCent project.
- Component: A component object will be created for file ingested.

#File System Layout#

A directory is created to contain the NESCent materials and metadata.  Within that directory, a sub-directory is created for each project.  The files associated with each project are placed within the appropriate project sub-directory.

The top directory also contains a delimited text file named `ddr-ingest-metadata.txt' containing descriptive metadata.  More information on the metadata file is found below.

Example File System Layout:

    NESCent
    |----ddr-ingest-metadata.txt
    |----Project1
    |    |----FileA.doc
    |    |----FileB.zip
    |    |----FileC.pdf
    |----Project2
    |    |----FileD.txt
    |    |----FileE.xls
    ...

