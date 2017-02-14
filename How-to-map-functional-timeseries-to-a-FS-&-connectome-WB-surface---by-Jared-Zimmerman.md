BBL Fall 2016 rotation project wiki:

Written by Jared Zimmerman 1/28/2017

This project implements the single-subject parcellation of the Yeo networks from Wang et al 2015 Nat. Neuro on PNC data.

Email Jared at ‘jaredz at mail dot med dot upenn dot edu’ or slack him @jaredz for any questions.



***

# **Project directory and software:**

The project directory is: `/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/`
Henceforth, $Project_Dir

The software for running the individual parcellations is compiled Matlab code that was downloaded from http://nmr.mgh.harvard.edu/bid/DownLoad.html on 9/30/2017.  It is installed on CFN @ `/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/IndiPar_v1.0/` and instructions on running it are in the user manual at `/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/User_Manual_for_IndiPar_v1.0.txt`

The script IndividualParcellation.sh is a wrapper to run the compiled Matlab code and must be run from within the IndiPar_v1.0 directory.  This doesn’t need to be added to your .bash_profile to run

Running this software requires installing the Matlab Compiler Runtime which comes distributed with the package, and I have installed it to: `/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/MCR_Installer/v85/ `

You do need to add the Matlab Compiler Runtime to your .bash_profile to run it by adding the following line:
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/MCR_Installer/v85/runtime/glnxa64:/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/MCR_Installer/v85/bin/glnxa64:/data/joy/BBL/projects/zimmermanSingleSubjectParcellation/software/IndiPar_v1.0_with_MCR_Package/MCR_Installer/v85/sys/os/glnxa64`

If you already have Matlab Compiler Runtime installed and added to your search path in another location make sure it is the same version as this.  I believe the script is dependent on the correct copy of the MCR in order to run, so swap for this one if you use another version.  Don’t ever add the MCR path to the Matlab search path, things will break and you will have to restart Matlab.

The scripts to do the processing, parcellation, and analysis of parcellation are found in $Project_Dir/software/utils and $Project_Dir/software/matlab and will be discussed below


##**Data directories:**

Data is in $Project_Dir/data/ that has subdirectories demos, func, struct, parc, which contain respectively the demographic and sample data, processed functional data, a symlinked directory to the Freesurfer recons of the structural data ($SUBJECTS_DIR), and the results of the parcellation.

###*Demos:*

The csv file `zimmerman_n697_fsQAt1QArestQAr_sample.csv` contains the n697 sample I used including demographic data and data quality metrics for these subject.  This was created with a matlab script used to select my sample based on demographic, resting-state, T1 and freesurfer recon QA data, which results in n=697 subjects who passed all QA.  This was prior to the late 2016 update of the Freesurfer QA process which likely added a couple hundred subjects.

###*Func:*

This folder contains preprocessed functional resting-state data for all subjects projected to the Freesurfer surface which are needed for running the IndiPar parcellation code.  It also contains intermediary files and registrations needed for projecting to the surface.  See below for more details on what’s been done to these data.

###*Struct:* 

Set this folder as your Freesurfer `$SUBJECTS_DIR` prior to doing any work with these individual parcellations.  This is like the proper PNC `$SUBJECTS_DIR` except that this directory is organized only by BBL id (i.e `$SUBJECTS_DIR/bblid/<recon data here>`) instead of by bblid and acquisition id (i.e. `$SUBJECTS_DIR/bblid/scanid/<recon data here>`).  For subjects with multiple T1 acquisitions the one with the best Freesurfer QC was chosen, see the `zimmerman_n697_fsQAt1QArestQAr_sample.csv` sample file for specifics

###*Parc:*

Full results of the parcellation for each subject are in `$Project_Dir/data/parc/ParcellationResults/` which is a directory automatically made by the IndividualParcellation.sh script.  See below for further details about the files in each subject folder in here.  `$Project_Dir/data/parc/input` is a symlinked directory that contains only links to the final processed residual time-series projected onto the Freesurfer fsaverage4 surface which are the inputs to the IndividualParcellation.sh script.


***
#**Overview of data processing workflow:**

I started by using the processed, denoised, unsmoothed resting-state functional data e.g. `/data/joy/BBL/studies/pnc/processedData/restbold/restbold_201607151621/100056/20101023x4008/regress/100056_20101023x4008_residualised.nii.gz`

Next it underwent the following manipulations before being input into the IndividualParcellation.sh script.

1.	Coregistration to freesurfer T1 native structural volume – Done with freesurfers bbregister
     
    	e.g. `$Project_Dir/data/func/100056/coreg/fs_ep2struct_fsl.dat`

2.	Projection from volume to freesurfer native surfaces – done with mri_vol2surf
3.	Smoothing with a 6mm FWHM on the surface – Done in same call of mri_vol2surf
     
    	e.g. `$Project_Dir/data/func/100056/surf/lh.sm6.residualised.mgh`

4.	Resampling from freesurfer native surface to freesurfer fsaverage4 atlas surface – done with mri_surf2surf
     
    	e.g. . `$Project_Dir/data/func/100056/surf/lh.fs4.sm6.residualised.mgh`

5.	Reshaping of the data matrix of e.g. lh.fs4.sm6.residualised.mgh from a nVerts x 1 x 1 x nVols matrix to a nVerts x nVols x 1 matrix – done with a matlab script `$Project_Dir/software/matlab/squeezeFuncSurf.m`
    
    	e.g. `$Project_Dir/data/func/100056/surf/lh.squeezed.fs4.sm6.residualised.mgh`


These steps are carried out in the shell script `$Project_Dir/software/utils/surfaceProjection.sh`  This process was run first on a sub-sample where n=100, and then run on the remaining n=597.  Copies of the `surfaceProjection.sh` script with the n100 sample subject list and n597 subject list are found in this directory too

Next, the final surface projected and smoothed residual time-series are symlinked to a directory to be input into the `IndividualParcellation.sh` script.  This is done with the script `$Project_Dir/software/utils/linkParcInput.sh`

Once the IndiPar input directory is made I ran the `$Project_Dir/software/utils/IndiPar_wrapper.sh` script to do the individual parcellations on every subject.

Following the parcellation I used freesurfer tools to extract anatomical measures from parcellation, most importantly surface area.  This is done with `mris_anatomical_stat`s, and then using `aparcstats2table` to make a table of all subjects.  I also projected the individualized surface parcellation back from freesurfer surface space to native volume space using `mri_label2vol`.  For these steps the freesurfer $SUBJECTS_DIR must be changed from $Project_Dir/data/struct to `$Project_Dir/data/parc/ParcellationResults`.  This is done in the scripts.

###Overview of all organizing and processing steps and scripts:

1.	Sample selection

	`$Project_Dir/software/matlab/selectSampleScript.m`

2.	Link freesurfer recon directory

	`$Project_Dir/software/utils/linkSubjectsDir.sh`

3.	Registration to FS native surface, Sampling to FS native surface and surface smoothing, resampling to fsaverage4 atlas surface, reshaping of data matrix

	`$Project_Dir/software/utils/surfaceProjection.sh`
  
4.	Running of the individual parcellation algorithm

	`$Project_Dir/software/utils/indiPar_wrapper.sh`

5.	Get parcellation statistics tables for every subject and project individual parcellation into the volume

	`$Project_Dir/software/utils/anatStatsAndParc2Vol.sh`

6.	Get surface area statistics table for all subjects

	`$Project_Dir/software/utils/aparcTable_wrapper.sh`



#Overview of data from IndividualParcellation.sh script:

Once the individual parcellation has been run, the ParcellationResults folder will contain subfolders for every subject which contain the results of the parcellation.  Here is an overview of all the files created by that and what they are.

**Note:** *The parcellation finds 18 networks in every subject, the 17 networks from Yeo et al. 2011 and an additional motor network which is supposed to represent the hand motor area.  Very frustratingly you will notice that there are files for 19 networks in the results folders. The first one, e.g. Network_1_?h.mgh is actually not network 1, but the medial wall, and Network_2_?h.mgh is Network 1, and so on until Network_19_?h.mgh which is the hand-motor knob network that has been added.  To increase the difficulty of this, if you open up the parcellation to view it (or just the normal Yeo parcellation) the medial wall will not be labeled and the networks will be labeled accordingly such that Network1 = Network1, and Network18 (mislabeled as pars_operculum in the parcellation) is the hand-motor network.  This is a problem that is programmed into the compiled matlab code and is quite frustrating.  Just remember that if looking at the composite parcellation e.g. ?h_parc_result.annot the networks are labeled appropriately, however if looking at the individual network or network confidence maps they are shifted such that Network_N_?h.mgh = Network N-1.*

In each subject folder within the ParcellationResults folder you will see the following files:
*	`?h_parc_results.annot`

	An annotation file defining the parcellation for left and right hemisphere (lh and rh respectively) on the native subject surface

*	`?h_parc_results_highconf.annot`

	This is an annotation file with the parcellation only including the vertices with “high confidence” on the native subject surface.  The threshold for “high” confidence is an unknown parameter in the compiled Matlab script, but the paper suggests it might be 1.1

*	`Network_N_?h.mgh`

	Binary map of network N in either the left or right hemisphere on the fsaverage4 atlas surface

*	`NetworkConfidence_N_?h.mgh`

	Map of network confidence measures for network N on either left of right hemisphere on the fsaverage4 atlas surface

	NetworkConfidence_N_?h.mgh > 0 = Network_N_?h.mgh

	Any analysis of network confidence should use these maps on the atlas surface

*	`NetworkConfidence_N_ind_?h.mgh`

	Map of network confidence measures for network N on either left of right hemisphere on the native subject surface

	This map has had an unknown smoothing kernel applied to it in the projection from fsaverage4 to native subject, and thus the actual confidence values should not be used

*	`bblid_indiParVol.nii.gz`

	A volume projection of the individual parcellation in subject native volume EPI space registered to the referenceVolume used in coregistration.

*	'/stats'

	This folder contains freesurfer anatomical stats tables for the left and right hemispheres and for both the full parcellations and the high confidence parcellations


