During the pilot project, we employed the practices noted below relating to descriptive metadata.  As the pilot comes to an end, it it seems a good time to review these practices and decide what changes, if any, should be made for the initial production implementation.

# Storage of existing descriptive metadata
One of the goals for the repository project set forth in the pilot was to bring together in one place the digital content objects along with any pertinent descriptive and technical metadata relating to them.  For the content objects used in the pilot (the Vica and Kwilecki collections), three sources of existing descriptive metadata were identified: 
* Aleph (Vica collection and item records, Kwilecki collection record)
* CONTENTdm (Kwilecki collection and item records)
* Tripod2 (Vica collection and item records, Kwilecki collection and item records)

For the pilot, we downloaded the metadata from each source and stored it "as is" in a separate datastream in the appropriate collection or item object:
* Aleph data extracted as MarcXML and stored in a "marcXML" datastream
* CONTENTdm data extracted using custom XML export (basically the custom export format used for Tripod2) and stored in a "contentdm" datastream
* Tripod2 METS data copied from .../static/xml/mets/... on TUCASI_CIFS5 and stored in a "tripodMets" datastream

