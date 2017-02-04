This page describes how to map the volume measure on to the surface by modifying an existing ".dlabel.nii" file in Workbench. 

First, you need to download the matlab-cifti package from  https://github.com/robertoostenveld/cifti-matlab, which allows you to read and save cifti file. However, the support for .dlabel.nii file is not satisfying. For a tutorial of updating scalar and time series datafile, you can refer to https://mandymejia.wordpress.com/2015/08/10/a-laymans-guide-to-working-with-cifti-files/. 

Theoretically there should be no problem here and you can export the ".dlabel.nii" file to a table, modify it and load it back (credit to Jaredz). However, sometimes the labels for your ".gii" or ".nii" template are not exactly aligned with the ".dlabel.nii" file. You need to read in the ".dlabel.nii" and ".xii" first and pair the label first. Sometimes the ".dlabel.nii file contains the subcortical area and please take care of where they are located. 


