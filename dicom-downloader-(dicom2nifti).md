###**Motivation:** 

The dicoms2nifti.py script created by Mark Elliott (**AND CHAD??**) serves as a tool for interaction between monstrum and xnat. For a specified scanid, it will download imaging sequence data found in xnat but not on monstrum (within the parameters specified). 

###**Script Overview (version 1) OR IS IT VERSION 3.0.1???:**

/import/monstrum/BBL_scripts/dicoms2nifti.py

It has four main functions: 
 * Create directory structures for imaging sequence data (for a single scanid)
 * Download sequence data from xnat to monstrum (if the sequence is not found on monstrum, and download is specified)
 * Convert dicoms to niftis
 * Upload data from monstrum to xnat (**DOES THIS JUST UPLOAD THE NIFTI BACK IN???**) (and upload is specified)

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
  * required flag
  * argument specifying if you wish to download the sequence data from xnat to monstrum
  * 1=yes, do download; 0=no, don't download
  * Default to 0
 
* [-upload UPLOAD]
  * argument specifying if you wish to upload the **????** data from monstrum to xnat
  * 1=yes, do upload; 0=no, don't upload
  * Default to 0
 
* [-outdir OUTDIR] 
  * argument specifying the full path of the directory you wish to download the data to (do not include subject id, it will either create a directory with the subject id you specify (bblid_scanid) or find an existing directory and output sequence data into that directory)
  * Options (example): /import/monstrum/conte_815814/subjects/
  * **Note:** There is no default for this argument, if you have download set to 1 you must have this argument specified
 
* [-tmpdir TMPDIR] 
  * argument specifying the full path of the directory you wish to use as your temporary **ANALYSIS??** directory
  * Options (example): /import/monstrum/conte_815814/tmp/
  * Default to /import/monstrum/tmp/NIFTI/ (then creates a unique directory within there, example: /import/monstrum/tmp/NIFTI/f8e70b70-2e0c-43cf-b27d-a06322a8632c)
 
* [-scantype SCANTYPE]
  * argument specifying which scantype you wish to find the sequence data for **IS THIS DIFFERENT THAN SEQNAME??**
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all scantypes found for that scanid in xnat (all "matched" scantypes, unless -force_unmatched flag is set to 1)
 
* [-sequence_id SEQUENCE_ID]

 
* [-force_unmatched FORCE_UNMATCHED] 
  * argument specifying if you wish to find sequence data from xnat even if it is flagged as "unmatched" in xnat
  * "unmatched" is a designation created by the individual who uploads the sequence data to xnat. It usually signifies that one of the parameters for the sequence data is different than what is normal for that sequence (i.e. the TR is different)
  * 1=yes, also find unmatched sequences; 0=no, ignore unmatched sequences
  * Default to 0
 
* [-seqname SEQNAME]
  * argument specifying which sequence you wish to find the data for 
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all sequence names found for that scanid in xnat (all "matched" sequence types, unless -force_unmatched flag is set to 1)
 
* [-skip_oblique SKIPOBLIQUE] 
 * argument specifying if the script should check obliqueness or not, if it checks for obliqueness and finds an oblique, it will stop processing for that sequence. Example:
`Checking obliqueness 1\-1e-016\0\1e-016\0.99813479839876\-0.0610485399126
oblique found -0.061
Oblique Found - Stopping now on this sequence.
`
 * 1=yes, skip oblique check; 0=no, check obliqueness 
 * Default to 0
 
* [-configfile CONFIGFILE]
  * this argument speficies the full path to the configuration file you would like to use
  * Options (example): /import/monstrum/Users/megq/.xnat.cfg
  * Default to the configuration file in your home directory on monstrum
 
* [-check_existing FINDEXISTING]
  * Default to 
 
* [-download_example_dicom DLDICOM]
  * argument specifying if you wish to download an example dicom (**WILL BE THE FIRST DICOM??**)
  * 1=yes, download example dicom; 0=no, don't download example dicom
  * Default to
 
* [-download_dicoms DLALLDICOMS] 
  * argument specifying if you wish to download all the dicoms for the sequence, not just an example dicom
  * 1=yes, download all dicome; 0=no, don't download all dicoms
  * Default to 0
 
* [-version]


**Note:** You must specify at least -download 1 or -upload 1, leaving both as the default of 0 will result in the following message 
`Please specify either -download 1 and/or -upload 1, otherwise this script has no real purpose`
