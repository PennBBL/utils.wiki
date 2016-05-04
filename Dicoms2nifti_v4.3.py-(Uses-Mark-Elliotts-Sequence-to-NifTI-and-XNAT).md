Basic usage:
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


     /import/speedy/scripts/bin/dicoms2nifti_v4.3.py -auto 1 -outdir /import/monstrum/study/subjects -scanid XXXX 


Also, a CD can be converted in the following manner:


     /import/speedy/scripts/bin/dicoms2nifti_v4.3.py -manual 1 -manualdir /Volumes/CDXXXXX -outdir /import/monstrum/study/subjects/CDXXXXX

A directory with a single sequence can be converted as follows:


     /import/speedy/scripts/bin/dicoms2nifti_v4.3.py -localdicoms1 *.dcm -typeme STRUCTURAL_RPI -outname XXXX_sequence.nii

  
     #The output directory structure is currently (when given /tmp as outdir):
     /tmp/126837_5544/11_DTI_2x32_35/nifti
     /tmp/126837_5544/11_DTI_2x32_35/dicoms
     ....
     
     If dicoms2nifti_v4.3.py does not run using the auto flag from XNAT is is likely the the qluxtype is set incorrectly. You can check the qluxtype using xnat_find_sequence.py $seqeuncename $scanid for example:
     xnat_find_sequence.py mprage 005544 returns:
     005544,126837,mprage,STRUCTURAL
     where STRUCTURAL is the qluxtype of the sequence named 'mprage'
  
     If you encounter an incorrect qluxtype which doesnt match one of the above for a relevant data type, send a message to the XNAT admin as it is an easy fix using a previously developed script (xnat_change_qluxtype.py)


