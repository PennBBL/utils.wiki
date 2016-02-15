###**Motivation:** 

The dicoms2nifti.py script created by Mark Elliott (**AND CHAD??**) serves as a tool for interaction between monstrum and xnat. For a specified scanid, it will download imaging sequence data found in xnat but not on monstrum (within the parameters specified). 

###**Script Overview (version 1) OR IS IT VERSION 3.0.1???:**

/import/monstrum/BBL_scripts/dicoms2nifti.py

It has four main functions: 
 * Create directory structures for imaging sequence data (for a single scanid)
 * Download sequence data from xnat to monstrum (if the sequence is not found on monstrum)
 * Convert dicoms to niftis
 * Upload data from monstrum to xnat (**DOES THIS JUST UPLOAD THE NIFTI BACK IN???**)

###**Usage:**

`usage: dicoms2nifti.py [-h] -scanid SCANID -download DOWNLOAD 
    [-upload UPLOAD]
    [-outdir OUTDIR] 
[-tmpdir TMPDIR] 
[-scantype SCANTYPE]
[-sequence_id SEQUENCE_ID]
[-force_unmatched FORCE_UNMATCHED] 
[-seqname SEQNAME]
[-skip_oblique SKIPOBLIQUE] 
[-configfile CONFIGFILE]
[-check_existing FINDEXISTING]
[-download_example_dicom DLDICOM]
[-download_dicoms DLALLDICOMS] 
[-version]
`
 * -scanid SCANID 
  * required flag
  * scanid for scan sequence you wish to find
  * Options (example): 9047, 009047
 
* -download DOWNLOAD 
  * **required???**
  * argument specifying if you wish to download the sequence data from xnat to monstrum
  * 1=yes, 0=no
 
* [-upload UPLOAD]
  * argument specifying if you wish to upload the **????** data from monstrum to xnat
  * 1=yes, 0=no
  * Default to 
 
* [-outdir OUTDIR] 
  * argument specifying the directory you wish to download the data to
  * Options (example): /import/monstrum/conte_815814/subjects/ **CHECK ON SUBJECT SPECIFIC**
  * Default to current working directory
 
* [-tmpdir TMPDIR] 

 
* [-scantype SCANTYPE]
  * argument specifying which scantype you wish to find the sequence data for **IS THIS DIFFERENT THAN SEQNAME??**
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all scantypes found for that scanid in xnat
 
* [-sequence_id SEQUENCE_ID]

 
* [-force_unmatched FORCE_UNMATCHED] 
  * argument specifying if you wish to find sequence data from xnat even if it is flagged as "unmatched" in xnat
  * "unmatched" is a designation created by the individual who uploads the sequence data to xnat. It usually signifies that one of the parameters for the sequence data is different than what is normal for that sequence (i.e. the TR is different)
  * 1=yes, 0=no
  * Default to 0 (no)
 
* [-seqname SEQNAME]
  * argument specifying which sequence you wish to find the data for 
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all sequence names found for that scanid in xnat
 
* [-skip_oblique SKIPOBLIQUE] 

 
* [-configfile CONFIGFILE]

 
* [-check_existing FINDEXISTING]
  * Default to 
 
* [-download_example_dicom DLDICOM]
  * argument specifying if you wish to download an example dicom (**WILL BE THE FIRST DICOM??**)
  * 1=yes, 0=no
  * Default to
 
* [-download_dicoms DLALLDICOMS] 
  * argument specifying if you wish to download all the dicoms for the sequence, not just an example dicom
  * 1=yes, 0=no
  * Default to 0 (no)
 
* [-version]