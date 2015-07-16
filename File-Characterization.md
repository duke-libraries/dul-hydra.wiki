Please discuss the technical characteristics you would like to see collected for ingested files.

Default ordering of tools: Jhove, Droid, Tika, NLNZ

**Jim**
I'd like to see the following:
* Format  -  Indexed. Jhove preferred in conflict.
* Version  -  Indexed. Jhove preferred in conflict.
* Validity (whether files conforms to the format specification. Tools only do this for some formats)  -  Indexed. Jhove single source.  (value does not indicate validity result.)
* Well-formedness (also only available for some formats)  Indexed. Jhove single source.  (value does not indicate validity result.)
* File locked (permissions set in format restricting access)  -  Tika possible source.  Exiff isProtected may refer to this.  
* Pronom format identifier  -  Indexed. Droid single source.
* Creating application name - JHove
* creatingos

**Matthew**
I second everything on Jim's list. Also:
* Filetype/MIMEtype for collection profiling)  -  Jhove.
* MACtimes  Dates prior to and independent of repository.--still want these, but would have to submit them as metadata along with the files for ingest. When this metadata exists, it exists in DFXML as well as an Excel Spreadsheet (which could be converted to CSV).  -  Tika seems to do that. lastmodified rather than fslastmodified probably. created element in file info section.
* Filesize - Comes from 
* Audio-Visual metadata - FITS has on their roadmap wrapping in MediaInfo for a/v characterization. I'm not sure we would want to index any metadata specific to A/V, but would want to store it. If FITS doesn't wrap this tool into the set in a timely fashion, how feasible would it be to work MediaInfo, or a similar tool (ffmpeg comes to mind) into ingest as a separate service?

If we're running a tools such as FITS on ingest, how feasible is it to save that output as an additional datastream? I don't necessarily want everything FITS spits out to be indexed, but would like the ability to access that information at some later date.

How feasible is it to submit other technical metadata as additional datastreams? For disk images, I often have DFXML reports that give granular metadata about the filesystem(s) and contents present on a particular disk image.

**DCS replies:** Our current plan is to persist the FITS XML output in a tool-specific datastream (probably called `fitsOutput` or something), precisely to address the concerns you mention: access to the full report, and not simply calling it `technicalMetadata`, which would imply a single source.  Although we haven't worked out an implementation, it's certainly possible and reasonable to include logic in our models that would consider multiple potential sources of technical metadata. Creating a separate service for MediaInfo might be reasonable, if the FITS integration is unduly delayed and the issue is properly prioritized.

**Winston**
* If Format (above) doesn't include Operating System, I think that could be useful.   (May have only the name of the application used to create the file)

**Mike**

**Basic Digital Object Information**  

ObjectIdentifier(Container)  
objectIdentifierType Local Photograph Accession Number  
objectIdentifierValue  
fileSize  
FormatDesignation(Container)  
formatName TIFF  
formatVersion 6.0  
FormatRegistry(Container)  
byteOrder little_endian  
Compression(Container)  
compressionScheme  
compressionSchemeLocalList  
compressionSchemeLocalValue  
compressionRatio  
Fixity(Container)  
messageDigestAlgorithm	SHA256  
messageDigest  
messageDigestOriginator	Duke University Libraries  
  
**Basic Image Information**  
  
BasicImageCharacteristics(Container)  
ImageWidth  
ImageHeight  
PhotometricInterpretation(Container)  
colorSpace  
ColorProfile(Container)   
iccProfileName  
iccProfileVersion  
iccProfileURL  
localProfileName  
localProfileURL  
embeddedProfile  
EncodingOptions(Container)  
tiles  
qualityLayers  
resolutionLevels  
MrSID(Container)  
zoomLevels  
Djvu(Container)  
djvuFormat  
  
**Image Capture Metadata**  
  
SourceInformation(Container)  
sourceType  
SourceID(Container)  
sourceIDType Duke University accession system  
sourceIDValue Local system control number  
SourceSize(Container)  
sourceXDimension  
sourceXDimensionUnit px  
sourceYDimension  
sourceYDimensionUnit px 
sourceZDimension  
sourceZDimensionUnit  
GeneralCptureInformation(Container)  
dateTimeCreated  
imageProducer Digital Production Center  
captureDevice Zeutschel 14000 A0  
ScannerCapture(Container)  
scannerManufacturer Zeutschel  
ScannerModel(Container)  
scannerModelName 14000  
scannerModelNumber  
scannerModelSerialNo  
maximumOpticalResolution 400 dpi  
sensor ccd  
ScanningSystemSoftware(Container)  
scanningSoftwareName Omni Scan  
scanningSoftwareVersionNo 12.0.2  
DigitalCameraCapture (Container)  
digitalCameraManufacturer  
DigitalCameraModel(Container)  
digitalCameraModelName  
digitalCameraModelNumber  
digitalCameraModelSerialNo  
sensor  
ProcessingSoftware(Container)  
processingSoftwareName Adobe Photoshop  
processingSoftwareVersion CS2  

**David**

For "documents", identify and index the encoding (a.k.a. character set) -- e.g., ISO-8859-1, UTF-8, or the dreaded Windows-1252.