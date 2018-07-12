Basic usage:
This is the current (latest) dicoms2nifti for data processing use. This will not create niftis in the same way as the GO sample was processed.
Dicoms2nifti_v4.3.py is a wrapper for Mark Elliott's sequeunce2nifti.sh (and dicom2nifti.sh) It takes dicoms from XNAT, downloads them, and passes them to sequence2nifti based on the qluxtype in the sequence. Qluxtype is setup by Karthik during the initial Project creation in XNAT. The Qluxtype options are (the words in all CAPS followed by a ) ):
    

    # Call special script. NOTE: expects dicom files from BOTH series created by this sequence!
    B0MAP)                      cmd="${EXECDIR}dico_b0calc_v3.sh $comment -Samx2 $outfile $@"  ;;
    B0MAP_RPI)                  cmd="${EXECDIR}dico_b0calc_v3.sh $comment -FSamx2 $outfile $@" ;;
    
    # Use ANTs brain extraction mask
    B0MAP_ANTS)                 cmd="${EXECDIR}dico_b0calc_v3.sh $comment -SAmx2 $outfile $@"  ;;
    B0MAP_ANTS_RPI)             cmd="${EXECDIR}dico_b0calc_v3.sh $comment -FSAmx2 $outfile $@" ;;
    
    # BOLD
    BOLD)                       cmd="${EXECDIR}dicom2nifti.sh $comment -e $outfile $@" ;;
    BOLD_RPI)                   cmd="${EXECDIR}dicom2nifti.sh $comment -Fe $outfile $@" ;;

    # deoblique
    BOLD_DEOBLIQUE)             cmd="${EXECDIR}dicom2nifti.sh $comment -tde $outfile $@"  ;;
    BOLD_DEOBLIQUE_RPI)         cmd="${EXECDIR}dicom2nifti.sh $comment -tdFe $outfile $@" ;;

    # Must use dcm2nii since it gets bvals/bvecs. MIGHT be a problem with obliques   
    DTI|DTI_RPI)                cmd="${EXECDIR}dicom2nifti.sh $comment -ue $outfile $@" ;;
    
    # this works for oblique DTI - first convert w/ dcm2nii just for bvals/bvecs, then remake Nifti w/ to3d
    DTI_OBLIQUE)                ${EXECDIR}dicom2nifti.sh -u $outfile $@
                                cmd="${EXECDIR}dicom2nifti.sh $comment -e $outfile $@" ;;
    DTI_OBLIQUE_RPI)            ${EXECDIR}dicom2nifti.sh -u $outfile $@
                                cmd="${EXECDIR}dicom2nifti.sh $comment -Fe $outfile $@" ;;

    # Concatenate multiple series of DTI dicoms, create single 4D w/ concatenated data, bval and bvec files   
    DTI_CONCAT|DTI_CONCAT_RPI)  cmd="${EXECDIR}dicom2nifti.sh $comment -ume $outfile $@" ;;
        
    # Use dcm2nii since DWI are not mosaic'd (to3d doesn't figure out 4D w/o mosaic)   
    DWI|DWI_RPI)                cmd="${EXECDIR}dicom2nifti.sh $comment -ue $outfile $@" ;;
    
    # convert navigators from moco_mprage (strange dicoms - only dcm2nii works!)
    NAV_MPRAGE|NAV_MPRAGE_RPI)  cmd="${EXECDIR}dicom2nifti.sh $comment -ue $outfile $@" ;;
    
    # for pCASL, don't want slice time correction
    PCASL)                      cmd="${EXECDIR}dicom2nifti.sh $comment -e $outfile $@" ;;
    PCASL_RPI)                  cmd="${EXECDIR}dicom2nifti.sh $comment -Fe $outfile $@" ;;
    # Use dcm2nii since 3Dpcasl are not mosaic'd (to3d doesn't figure out 4D w/o mosaic) 
    PCASL3D|PCASL3D_RPI)        cmd="${EXECDIR}dicom2nifti.sh $comment -ue $outfile $@" ;;
    
    # convert a structural and leave in native orientation
    STRUCTURAL)                 cmd="${EXECDIR}dicom2nifti.sh $comment -e $outfile $@" ;;  
    STRUCTURAL_RPI)             cmd="${EXECDIR}dicom2nifti.sh $comment -Fe $outfile $@" ;;
    
    # allow for multiple volumes and make T2 or T2* maps - need dcm2nii
    MULTIECHO_STRUCT)           cmd="${EXECDIR}dicom2nifti.sh $comment -um2e $outfile $@" ;;
    MULTIECHO_STRUCT_RPI)       cmd="${EXECDIR}dicom2nifti.sh $comment -um2Fe $outfile $@" ;;


This latest script will run automatically from XNAT in the following way if qluxtype is setup correctly as one of the above options--


     /data/joy/BBL/applications/scripts/bin/dicoms2nifti_v4.3_newscans.py -auto 1 -outdir /import/monstrum/study/subjects -scanid XXXX 


Also, a CD can be converted in the following manner:


     /data/joy/BBL/applications/scripts/bin/dicoms2nifti_v4.3_newscans.py -manual 1 -manualdir /Volumes/CDXXXXX -outdir /import/monstrum/study/subjects/CDXXXXX

A directory with a single sequence can be converted as follows:


     /data/joy/BBL/applications/scripts/bin/dicoms2nifti_v4.3_newscans.py -localdicoms1 *.dcm -typeme STRUCTURAL_RPI -outname XXXX_sequence.nii

  
     #The output directory structure is currently (when given /tmp as outdir):
     /tmp/126837_5544/11_DTI_2x32_35/nifti
     /tmp/126837_5544/11_DTI_2x32_35/dicoms
     ....
     
     If dicoms2nifti_v4.3.py does not run using the auto flag from XNAT is is likely the the qluxtype is set incorrectly. You can check the qluxtype using xnat_find_sequence.py $seqeuncename $scanid for example:
     xnat_find_sequence.py mprage 005544 returns:
     005544,126837,mprage,STRUCTURAL
     where STRUCTURAL is the qluxtype of the sequence named 'mprage'
  
     If you encounter an incorrect qluxtype which doesnt match one of the above for a relevant data type, send a message to the XNAT admin as it is an easy fix using a previously developed script (xnat_change_qluxtype.py)

See these other options, including the -upload flag to push niftis back into XNAT:

     chadtj@link:~% dicoms2nifti_v4.3.py -h
     usage: tool [-h] [-localdicoms1 LOCALDICOM1 [LOCALDICOM1 ...]]
            [-localdicoms2 LOCALDICOM2 [LOCALDICOM2 ...]]
            [-organize_only ORGANIZE_ONLY] [-outname OUTNAME] [-typeme TYPEME]
            [-scanid SCANID] [-outdir OUTDIR] [-configfile CONFIGFILE]
            [-forceme FORCEME] [-daysago DAYSAGO] [-auto AUTO]
            [-upload UPLOAD] [-manual MANUAL] [-autotype AUTOTYPE]
            [-manualdir MANUALDIR] [-exampledicomonly EXAMPLEDICOMONLY]
            [-check_existing CHECK_EXISTING] [-version]

     Python Pipeline Dicoms 2 Processed NiFti Action Script

     optional arguments:
     -h, --help            show this help message and exit
    -version              show program's version number and exit

     Optional:
    -localdicoms1 LOCALDICOM1 [LOCALDICOM1 ...]
                        Specify first local dicom in dir to Convert using ME script
    -localdicoms2 LOCALDICOM2 [LOCALDICOM2 ...]
                        Specify second local dicom in dir to Convert using ME script
    -organize_only ORGANIZE_ONLY
                        Organize and quit. Only used with manual, manualdir, and outdir flag
    -outname OUTNAME      Specify output nifti name for ME script
    -typeme TYPEME        ME script local dicoms type:
                        B0MAP           Convert b0map (NOTE: expects dicoms from 2 series!)    
                        B0MAP_RPI       Convert b0map, force RPI result    
                        BOLD            Convert BOLD data, preserving obliqueness if any    
                        BOLD_RPI        Convert BOLD data, force RPI result    
                        BOLD_DEOBLIQUE  Convert BOLD data, deobliquing if needed    
                        DTI             Convert DTI data, extract bvals & bvecs    
                        DTI_CONCAT      Convert DTI data from multiple series, concatenating 4D Nifti + bvec and bval files    
                        DTI_OBLIQUE     Convert DTI data, extract bvals & bvecs, preserve obliqueness if any    
                        DWI             Convert DWI data (e.g. non-mosaic"d 3-scan trace)    
                        NAV_MPRAGE      Convert the navigator series from moco_mprage    
                        PCASL           Convert pCASL data    
                        PCASL_RPI       Convert pCASL data, force RPI result    
                        STRUCTURAL      Convert Structural data (e.g. MPRAGE)    
                        STRUCTURAL_RPI  Convert Structural data and force result to be RPI
    -scanid SCANID        MR Session (ScanID) of the Dicoms to Convert
    -outdir OUTDIR        Name of the output directory if downloading the NiFTi
    -configfile CONFIGFILE
                        Enter path to your XNAT config file if desired.
    -forceme FORCEME      Force Mark Elliott style conversion. See options above to specify typeme
    -daysago DAYSAGO      Get scans from past X days, requires auto
    -auto AUTO            Use Qluxtype from XNAT to do local style dicom2nifti conversion. Requires Scanid, outdir
    -upload UPLOAD        Should this NifTi be uploaded into XNAT? 1 to upload, 0 to keep locally. Default: 0
    -manual MANUAL        Manually Sort through a directory or CD and process niftis, manualdir required. Default: 0
    -autotype AUTOTYPE    Specify type of scan by searching qluxname. Default: 0
    -manualdir MANUALDIR  Directory to manually process dicoms through. Default: 0
    -exampledicomonly EXAMPLEDICOMONLY
                        Leave only 1 example dicom behind instead of all dicoms. Default: 1
    -check_existing CHECK_EXISTING
                        Check for existing nifti? 1 for yes, 2 for no. This is only useful with -auto flag. Default: 1


    If you need to write a query to find all the qluxtype, scanid, project, qluxname pairings you can write a script like this to query:
    import sys
    from pyxnat import Interface
    central = Interface(config='/import/monstrum/Users/chadtj/.xnat.cfg')
    F = central.select('xnat:mrSessionData',['xnat:mrSessionData/SESSION_ID','xnat:mrSessionData/PROJECT','xnat:mrSessionData/SUBJECT_ID','xnat:mrSessionData/INSERT_USER','xnat:mrSessionData/DATE']).where([('xnat:mrSessionData/PROJECT', 'LIKE', '%NODRA%'),'OR',('xnat:mrSessionData/PROJECT', 'LIKE', '%FNDM%'),'OR',('xnat:mrSessionData/PROJECT', 'LIKE', '%DAY2%'),'OR'])
    for line in F:
	     Y = line.get('session_id')
             R = central.select('bbl:Sequence',['bbl:Sequence/QLUX_QLUXNAME','bbl:Sequence/SUBJECT_ID','bbl:Sequence/imageSession_ID', \
	'bbl:Sequence/EXPT_ID','bbl:Sequence/QLUX_QLUXTYPE','bbl:Sequence/PROTOCOL', 'bbl:Sequence/PROJECT','bbl:Sequence/MR_SERIESDESCRIPTION']).where([('bbl:Sequence/imageSession_ID','=',str(Y)),'AND'])
	for line2 in R:
		print line2.get('session_id')+","+line2.get('qlux_qluxname')+','+line2.get('qlux_qluxtype')  