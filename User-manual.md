The intention of this user manual is to just to provide some guidance regarding the execution of the extension. To get a proper understanding of the underlaying algorithms, please refer to the [paper](http://dx.doi.org/10.1002/jmri.25585).

# Execution pipeline

The SPAL extension has **8 main modules** to be executed in order, this are:

   - 1 -   [Bias correction](#Bias-correction)
   - 2 -   [Intravolume movement correction](#intravolume-movement-correction)
   - 3 -   [1st outlier rejection and reference volume extaction](#1st-outlier-rejection-and-reference-volume-extaction)
   - 4.1 - [Initial uterus rigid registration](#initial-uterus-rigid-registration)
   - 4.2 - [Brain rigid registration](#brain-rigid-registration)
   - 4.3 - [Non-rigid uterus registration](#non-rigid-uterus-registration)
   - 5 -   [2nd outlier rejection](#2nd-outlier-rejection)
   - 6 -   [Time activity curves generation](#time-activity-curves-generation)

In addition, **2 extra modules** have been included under the 'Utils' section:

   - [Average MRI time serie](#Average-MRI-time-serie)
   - [Dicom2nii conversion](#Dicom2nii-conversion)

## Bias correction
The bias correction module performs the following **computations**:
   - Calculate the average volume of the valid volumes inside the selected averaging frame
   - Estime the bias field of the average volume using N4 ITK bias correction algorithm
   - Use this bias field to correct each volume in the input BOLD series

The **input arguments** of the module are:
   - **_Input BOLD volume_**: path to a 4D .nii/.nii.gz file representing the raw BOLD serie.
   - **_Input uterus mask_**: path to a 3D .nii/.nii.gz file representing the uterus mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for uterus
   - **_Output folder_**: path to the folder to store the results of the execution
   - **_Output filename_**: name for the output bias corrected BOLD serie (default = bc_vols)

   - **_First/Last volume of the averaging frame_**: defines the range of volumes that will be inspected to calculate the average volume, including the first and last volumes selected. The first volume in the series corresponds to volume number 0. If the last volume selected exceeds the maximum number of volumes, all volumes from the first volume are selected for averaging.

   - The remaining parameters define some options for N4 ITK bias field correction. See Slicer's [doc](https://www.slicer.org/wiki/Documentation/4.3/Modules/N4ITKBiasFieldCorrection) for more information.

The **outputs** of the module are:
   - The **bias corrected BOLD serie**, as a 4D .nii.gz file
   - The estimated **bias field** of the average volume, as a 3D .nii.gz file

## Intravolume movement correction
The intra-volume movement correction module performs the following **computations** for each volume in the serie:
   - Split each volume in two subvolumes containing the odd and even slices. 
   - Perform groupwise non-rigid registration (using Elastix) between those two subvolumes.
   - Interpolate the registered volumes to recover initial volume resolution 
   - Combine the interpolated registered subvolumes by voxelwise averaging to generate the motion corrected volume.

This modules makes use of _intraMCnonRigidParameters.txt_, _IdentityTemplate.txt_, _CombinationTemplate.txt_ and _Inversion.txt_ elastix parameter files in the '_config' folder. Do NOT modify the name of this files. If you have some experience with Elastix, feel free to modify the registration parameters of the parameter files to suit your needs.

The **input arguments** of the module are:
   - **_Input BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a BOLD serie. This should be the bias corrected BOLD from the previous step.
   - **_Output folder_**: path to the folder to store the results of the execution
   - **_Output filename_**: name for the output intra motion corrected BOLD serie (default = intra_mc_vols)

The **outputs** of the module are:
   - The **intra motion corrected BOLD serie**, as a 4D .nii.gz file
   - The **odd jacobians of traformations**, as a 4D .nii.gz file with half the number of slices of the BOLD series. Each volume in this jacobian series store the odd jacobian of transformation of the corresponding volume in the original series. The output name of this file will be jacOdd_{Output filename}.nii.gz
   - The **even jacobians of traformations**, as a 4D .nii.gz file with half the number of slices of the BOLD series. Each volume in this jacobian series store the even jacobian of transformation of the corresponding volume in the original series. The output name of this file will be jacEven_{Output filename}.nii.gz

## 1st outlier rejection and reference volume extaction
## Initial uterus rigid registration
## Brain rigid registration
## Non-rigid uterus registration
## 2nd outlier rejection
## Time activity curves generation
## Average MRI time serie 
## Dicom2nii conversion