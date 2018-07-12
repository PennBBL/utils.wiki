###**Motivation:** 
This is the historical dicoms2nifti for use with comparing data to the GO sample.
The original dicoms2nifti.py script created by Chad Jackson serves as a tool for interaction between the CFN and xnat. For a specified scanid, it will download imaging sequence data found in xnat but not on CFN (within the parameters specified). 

###**Note** this assumes your sourcing the BBL bashrc file with the line 'source /data/joy/BBL/applications/bashrc' in your .bash_profile which has alias python='/share/apps/python/Python-2.7.9/bin/python' and the proper PYTHONPATH variables.
Other versions of python on the CFN cluster will not work with this.

###**Note** For scans uploaded after 11/01/2017 to the new xnat, use /data/joy/BBL/applications/scripts/bin/dicoms2nifti_bblxnat.py

###**Script Overview (version 3.0):**

/data/joy/BBL/applications/scripts/bin/dicoms2nifti.py

It has four main functions: 
 * Create directory structures for imaging sequence data (for a single scanid)
 * Download sequence dicoms from xnat to CFN (if the sequence is not found on CFN, and download is specified)
 * Convert dicoms to niftis to either save to CFN and/or XNAT
 * Upload data from CFN to xnat (caches the nifti back into XNAT) (and upload is specified)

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


**Note:** You must specify at least -download 1 or -upload 1, leaving both as the default of 0 will result in the following message 
`Please specify either -download 1 and/or -upload 1, otherwise this script has no real purpose`

* -scanid SCANID 
  * required flag
  * scanid for scan sequence you wish to find
  * Options (example): 9047, 009047, 09047
 
* -download DOWNLOAD 
  * required flag
  * argument specifying if you wish to download the sequence data from xnat to CFN
  * 1=yes, do download; 0=no, don't download
  * Default to 0
 
* [-upload UPLOAD]
  * argument specifying if you wish to upload the nifti from CFN to xnat, if it does not already exist in xnat (unless -check_existing is set to 0)
  * 1=yes, do upload; 0=no, don't upload
  * Default to 0
 
* [-outdir OUTDIR] 
  * argument specifying the full path of the directory you wish to download the data to (do not include subject id, it will either create a directory with the subject id you specify (bblid_scanid) or find an existing directory and output sequence data into that directory)
  * Options (example): /data/joy/BBL/studies/grmpy/rawData/
  * **Note:** There is no default for this argument, if you have download set to 1 you must have this argument specified
 
* [-tmpdir TMPDIR] 
  * argument specifying the full path of the directory you wish to use as your interim processing directory
  * Options (example): /data/joy/BBL-extend/tmp/
  * Default to /data/joy/BBL-extend/tmp/NIFTI (then creates a unique directory within there, example: /data/joy/BBL-extend/tmp/NIFTI/f8e70b70-2e0c-43cf-b27d-a06322a8632c)
 
* [-scantype SCANTYPE]
  * argument specifying which scantype you wish to find the sequence data for. This uses known sequence names and selects all of them based on SCANTYPE specified. Eg. bb1_restbold, bbl1_frac are both BOLD 
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all scantypes found for that scanid in xnat (all "matched" scantypes, unless -force_unmatched flag is set to 1)
 
* [-sequence_id SEQUENCE_ID]
  * argument specifying which sequence id you wish to find the data for. Example: 4 may correspond to MPRAGE, so if the sequence_id is set to 4 it will find the MPRAGE sequence
  * Options (example): 1, 4, 6
  * Default to all sequence ids found for that scanid in xnat (all "matched" sequence ids, unless -force_unmatched flag is set to 1)
 
* [-force_unmatched FORCE_UNMATCHED] 
  * argument specifying if you wish to find sequence data from xnat even if it is flagged as "unmatched" in xnat
  * "unmatched" is a designation created by the individual who uploads the sequence data to xnat. It usually signifies that one of the parameters for the sequence data is different than what is normal for that sequence (i.e. the TR is different)
  * 1=yes, also find unmatched sequences; 0=no, ignore unmatched sequences
  * Default to 0
 
* [-seqname SEQNAME]
  * argument specifying which sequence name you wish to find the data for. Searches based on sequence name in dicom_hdr eg frac2back, dti, pcasl
  * Options (example): DTI, MPRAGE, T2BULB
  * Default to all sequence names found for that scanid in xnat (all "matched" sequence types, unless -force_unmatched flag is set to 1)
 
* [-skip_oblique SKIPOBLIQUE] 
 * argument specifying if the script should stop processing for a sequence if obliqueness is found
 * 1=yes, stop processing if oblique found; 0=no, continue processing even if oblique found
 * Example: 
   * -skip_oblique 1
`Checking obliqueness 1\-1e-016\0\1e-016\0.99813479839876\-0.0610485399126
oblique found -0.061
Oblique Found - Stopping now on this sequence.
`
      * -skip_oblique 0
`Checking obliqueness 1\-1e-016\0\1e-016\0.99813479839876\-0.0610485399126
oblique found -0.061
Oblique Found - Proceeding.
`
 * Default to 1
 
* [-configfile CONFIGFILE]
  * argument specifying the full path to the configuration file you would like to use
  * Options (example): /home/cjackson/.xnat.cfg
  * Default to the configuration file in your home directory on CFN
 
* [-check_existing FINDEXISTING]
  * argument specifying if you wish the script to check for an existing nifti in xnat before processing the sequence data
  * 1=yes, check for existing nifti; 0=no, don't check for an existing nifti
  * Example: 
    * -check_existing 1
`Checking for existing Nifti - DTI sequence: 7
Checking for an already existing nifti with scanid 009047, sequence id 7
Downloading existing nifti with scanid 009047, sequence id 7, to /data/joy/BBL/studies/grmpy/rawData/18004/********x9047/7_B0map_v4_matchedFOV_m/nifti/`
      * -check_existing 0
`No existing Nifti - DTI sequence: 7
Downloading Dicoms with scanid 009047, sequence id 7, to /data/joy/BBL-extend/tmp/NIFTI/4fdb160c-c8ac-4385-bf6a-bf3c5b57db24/009047/7_Dicoms/`
  * Default to 1
 
* [-download_example_dicom DLDICOM]
  * argument specifying if you wish to download an example dicom (a single dicom from the sequence)
  * 1=yes, download example dicom; 0=no, don't download example dicom
  * Default to 1
 
* [-download_dicoms DLALLDICOMS] 
  * argument specifying if you wish to download all the dicoms for the sequence, not just an example dicom
  * 1=yes, download all dicoms; 0=no, don't download all dicoms
  * Default to 0
 
* [-version]
  * argument specifying if should print to screen the version of the script that you are running
  * to view version simply add flag "-version", nothing needs to be written after it
  * Example:
      * Command: `/data/joy/BBL/applications/scripts/bin/dicoms2nifti.py -scanid 09047 -download 1 -outdir /data/joy/BBL/studies/grmpy/rawData -version`
      * Output: `dicoms2nifti.py 3.0`
  * Default to not show version
  * **Note:** if you use the flag -version, the script will not actually run, it will simply print out the version number to your screen

###**Example:**  

Downloading one subject (all matched sequences, all dicoms, download and upload)

    /data/joy/BBL/applications/scripts/bin/dicoms2nifti.py -scanid 9686 -download_dicoms 1 -download 1 -upload 1 -outdir /data/joy/BBL/studies/grmpy/rawData  

Downloading multiple subjects (only MPRAGE, including unmatched MPRAGE sequences, download and upload) 

    #scanid_list.txt contains a list of scanids you wish to download
    subjects=/home/cjackson/scanid_list.txt  

    #loop through scanid_list.txt (i.e. through subjects) and get scanid as a variable called "scanid"  
    for i in `cat $subjects`; do  
    scanid=`echo $i`  
    
    #download MPRAGE data for each subject  
    /data/joy/BBL/applications/scripts/bin/dicoms2nifti.py -scanid $scanid -download 1 -upload 1 -outdir /data/joy/BBL/studies/grmpy/rawData/ -force_unmatched 1 -seqname MPRAGE  

    #end loop through subjects  
    done