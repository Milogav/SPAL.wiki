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

   - [Average MRI time serie](#average-mri-time-serie)
   - [Dicom2nii conversion](#dicom2nii-conversion)

NOTE: Some of the modules take plenty of time to finish, specially the intravolume (2) and intervolume (4.1, 4.2, 4.3) movement correction steps. To check the execution progress, inspect periodically during the execution the corresponding log files stored in the 'Logs' dir in the output folder. The name of these files will be _log_step{module number}.txt_ 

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

This module makes use of _intraMCnonRigidParameters.txt_, _IdentityTemplate.txt_, _CombinationTemplate.txt_ and _Inversion.txt_ elastix parameter files located in the '_config' folder. Do NOT modify the name of this files. If you have some experience with Elastix, feel free to modify the registration parameters of the parameter files to suit your needs.

The **input arguments** of the module are:
   - **_Input BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a BOLD serie. This should be the bias corrected BOLD from the previous step.
   - **_Output folder_**: path to the folder to store the results of the execution
   - **_Output filename_**: name for the output intra motion corrected BOLD serie (default = intra_mc_vols)

The **outputs** of the module are:
   - The **intra motion corrected BOLD serie**, as a 4D .nii.gz file
   - The **odd jacobians of traformations**, as a 4D .nii.gz file with half the number of slices of the BOLD series. Each volume in this jacobian series store the odd jacobian of transformation of the corresponding volume in the original series. The output name of this file will be jacOdd_{Output filename}.nii.gz
   - The **even jacobians of traformations**, as a 4D .nii.gz file with half the number of slices of the BOLD series. Each volume in this jacobian series store the even jacobian of transformation of the corresponding volume in the original series. The output name of this file will be jacEven_{Output filename}.nii.gz

## 1st outlier rejection and reference volume extaction
This module performs the following **computations**:
   - Check if the voxel values of the odd and even jacobians within each ROI fall between the input compression/expansion range. If any voxel value is outside this range, the volume where the voxel is, is rejected for the ROI. If some voxel < 0 within the whole uterus ROI, the volume is rejected.
   - Extract the reference volume among the non-rejected volumes as the one having the lowest mean squared error with respect the valid volume series. The reference volume will be used as the fixed volume for the following registration steps.

The **input arguments** of the module are:
   - **_Intra-MC BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a intravolume motion corrected BOLD serie resulting from the previous step.
   - **_Uterus/Brain/Liver/Placenta mask_**: path to a 3D .nii/.nii.gz file representing the ROI mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for the ROI voxels. Uterus mask is a mandatory argument. Remaining region masks are optional. Type 'None' in the path selector to specify that a specific ROI mask is not available or considered. Defaults are 'None'
   - **_Brain/Liver/Placenta compression/expansion range_**: two numbers separated by a single space specifying the compress and expansion thresholds, respectively, for the ROI. Defaults: [0.8,1.2] for brain, [0.7,1.3] for liver and [0.5,1.5] for placenta.
   - **_Odd/Even jacobian from Intra-MC_**: paths to a 4D .nii/.nii.gz file representing the odd and even jacobian serie resulting from the previous step.
   - **_Output folder_**: path to the folder to store the results of the execution.
   - **_Output name for outliers's folder_**: name for the output folder in which the indexes of the rejected volumes for each of the ROIs will be stored. This folder is created in the output path specified. The indexes are stored as textfiles. Default =  'Outliers'
   - **_Prefix for reference volume filename_**: prefix for the filename in which the reference volume will be stored. The final output name for this file will be {prefix}_{volume index}.nii.gz. Default =  'refVol'

The **outputs** of the module are:
   - The extracted **reference volume**, as a 3D .nii.gz file
   - The **indexes of the outlier volumes for each ROI**, as textfiles in the outlier's folder with name {ROI}Outliers_1.txt

## Initial uterus rigid registration
This module performs an initial rigid alignment of the volumes in the BOLD series. This is done by applying a rigid registration over the uterus region of each of the volumes in the series to the reference volume extracted in the previous step. The results of this module serve as the initialization transforms for the registrations in the next steps.

The module makes use of _rigidUterusParameters.txt_ elastix parameter file located in the '_config' folder. Do NOT modify the name of this file. If you have some experience with Elastix, feel free to modify the registration parameters of the parameter file to suit your needs.

The **input arguments** of the module are:
   - **_Intra-MC BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a intravolume motion corrected BOLD serie resulting from the intravolume movement correction module.
   - **_Reference volume_**: path to a 3D .nii/.nii.gz file representing the reference volume extracted in the previous step, to be used as the fixed volume for registration.
    - **_Input uterus mask_**: path to a 3D .nii/.nii.gz file representing the uterus mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for uterus
    - **_Output folder_**: path to the folder to store the results of the execution.
    - **_Output filename_**: name for the output initial rigidly aligned BOLD serie within the uterus mask (default = inter_mc_uterusRigid)
    - **_Output transforms folder name_**: name for the folder in which the rigid transforms for each volumes will be stored (Default = RigidTransforms). This files will be used in the next steps, do NOT modify the filenames. The rigid transform file for the reference volume index will not be present, as the registration of the reference volume to the reference volume is skipped for obvious reasons.

The **outputs** of the module are:
   - The initial **rigid aligned BOLD series within uterus**, as a 4D .nii.gz file
   - The **rigid transforms files** for each volume, stored in the rigid transform folder inside the output folder, with names rigidTrf_vol{volume index}.

## Brain rigid registration
This module performs a rigid registration of each volume in the BOLD series to the reference volume within the brain mask, using as initial transformation the corresponding rigid transformation estimated by the _initial uterus rigid registration_ module.

The module makes use of _rigidBrainParameters.txt_ elastix parameter file located in the '_config' folder. Do NOT modify the name of this file. If you have some experience with Elastix, feel free to modify the registration parameters of the file to suit your needs.

The **input arguments** of the module are:
   - **_Intra-MC BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a intravolume motion corrected BOLD serie resulting from the intravolume movement correction module.
   - **_Reference volume_**: path to a 3D .nii/.nii.gz file representing the reference volume previously extracted, to be used as the fixed volume for registration.
    - **_Input brain mask_**: path to a 3D .nii/.nii.gz file representing the brain mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for brain.
    - **_initial rigid uterus transforms folder_**: path to the folder containing the rigid initialization transforms estimated by the initial uterus rigid registration module.
    - **_Output folder_**: path to the folder to store the results of the execution.
    - **_Output filename_**: name for the output rigidly aligned BOLD serie within the brain mask (default = inter_mc_brainRigid)

The **outputs** of the module are:
   - The final **rigid aligned BOLD series within brain ROI**, as a 4D .nii.gz file

## Non-rigid uterus registration
This module performs a non-rigid registration of each volume in the BOLD series to the reference volume within the uterus mask, using as initial transformation the corresponding rigid transformation estimated by the _initial uterus rigid registration_ module.

The module makes use of _nonRigidUterusParameters.txt_ elastix parameter file located in the '_config' folder. Do NOT modify the name of this file. If you have some experience with Elastix, feel free to modify the registration parameters of the file to suit your needs.

The **input arguments** of the module are:
   - **_Intra-MC BOLD volume_**: path to a 4D .nii/.nii.gz file representing the a intravolume motion corrected BOLD serie resulting from the intravolume movement correction module.
   - **_Reference volume_**: path to a 3D .nii/.nii.gz file representing the reference volume previousy extracted, to be used as the fixed volume for registration.
    - **_Input uterus mask_**: path to a 3D .nii/.nii.gz file representing the uterus mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for uterus.
    - **_initial rigid uterus transforms folder_**: path to the folder containing the rigid initialization transforms estimated by the initial uterus rigid registration module.
    - **_Output folder_**: path to the folder to store the results of the execution.
    - **_Output filename_**: name for the output non-rigidly aligned BOLD serie within the uterus mask (default = inter_mc_uterusNonRigid)

The **outputs** of the module are:
   - The final **non-rigid aligned BOLD series within uterus ROI**, as a 4D .nii.gz file
   - The **jacobian** of the transformation, as a 4D .nii.gz file with name 'jac_{Output filename}.nii.gz'

## 2nd outlier rejection
The 2nd outlier rejection module performs a voxel intensity based volume rejection. For each volume in the series, a voxel will be labeled as outlier if the absolute difference of this voxel and the same voxel in the contiguous volume is higher than a mean voxel value within the ROI in the contiguous volume. If a volume has a certain amount of outlier voxels for a ROI, it will be labelled as an outlier volume. For specific details, please refer to the [paper](http://dx.doi.org/10.1002/jmri.25585).

The **input arguments** of the module are:
   - **_Non-rigid (uterus) inter-MC bold_**: path to a 4D .nii/.nii.gz file representing the non-rigid intervolume motion corrected BOLD serie resulting from the previous step.
   - **_Rigid (brain) inter-MC bold_**: path to a 4D .nii/.nii.gz file representing the rigid intervolume motion corrected BOLD serie resulting from the brain rigid registration step. This argument is optional. Type 'None' in the path selector to specify that this volume and/or the brain mask are not available or not to be considered. Default is 'None'
   - **_Reference volume_**: path to a 3D .nii/.nii.gz file representing the reference volume extracted previously. It will be used as the starting time point to check the outliers.
   - **_Brain/Liver/Placenta mask_**: path to a 3D .nii/.nii.gz file representing the ROI mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for the ROI voxels. Uterus mask is a mandatory argument. Remaining region masks are optional. Type 'None' in the path selector to specify that a specific ROI mask is not available or to be considered. Defaults are 'None'
   - **_Max perc outlier voxels for Brain/Liver/Placenta_**: a floating number between 0-1 to specify the maximum percentage of outlier voxels to be tolerated for a volume. If the percentage of outlier voxels for a volume and ROI is higher than the input value, the volume is rejected for that ROI. Defaults = 0.05 i.e 5%
   - **_Output folder_**: path to the folder to store the results of the execution.
   - **_Output name for outliers's folder_**: name for the output folder in which the indexes of the rejected volumes for each of the ROIs will be stored. This folder is created in the output path specified if it does not exist. The indexes are stored as textfiles. Default =  'Outliers'

The **outputs** of the module are:
   - The **indexes of the outlier volumes** for each ROI, as textfiles in the outlier's folder with name {ROI}Outliers_2.txt

## Time activity curves generation
This last module generates the time activity curves of an input BOLD serie within the input ROI mask. This curve is generated by computing the mean voxel value in each volume in the serie within the ROI. The standard deviation is also calculated. 

The **input arguments** of the module are:
   - **_Intra-MC BOLD volume_**: path to a 4D .nii/.nii.gz file representing a BOLD serie. This should be a corrected BOLD series resulting from the previous steps, i.e the non-rigid aligned BOLD series within uterus or the rigid aligned BOLD series within brain.
   - **_ROI mask_**: path to a 3D .nii/.nii.gz file representing the ROI mask for all the volumes in the serie. The mask voxel values should be 0 for background and 1 for foreground voxels.
   - **_ROI 1st/2nd outliers_**: path to the textfile containing the indexes of the outlier voxels for the input ROI. The indexes define the number of the volumes in the series to be rejected starting from 0 and separated by a single space. For these volumes, the mean and standard deviation values will no be calculated. This input argument is optional. Type 'None' if no outlier list is available or if is not to be considered. Default = 'None'
   - **_Output folder_**: path to the folder to store the results of the execution.
   - **_Output name for time activity curve file_**: name for the output file which stores the time activity curve information

The **outputs** of the module are:
   - The **time activity curve information** for the input ROI, as a .csv file with name {Output name}.csv. Outlier volumes values in this file will appear as '-'

## Average MRI time serie
This extra module calculates the average volume within an input volume range in the BOLD serie. The average is computed over the last dimension of the 4D serie.

The **input arguments** of the module are:
   - **_Input BOLD volume_**: path to a 4D .nii/.nii.gz file representing the BOLD serie.
   - **_First/Last volume of the averaging frame_**: defines the range of volumes that will be inspected to calculate the average volume, including the first and last volumes selected. The first volume in the series corresponds to volume number 0. If the last volume selected exceeds the maximum number of volumes, all volumes from the first volume are selected for averaging.
    - **_Output folder_**: path to the folder to store the results of the execution.
    - **_Output filename_**: name for the output average volume (default = avg_vols)

The **outputs** of the module are:
   - The **average volume within the frame selected**, as a 3D .nii.gz file

## Dicom2nii conversion
This extra module performs dicom to nii file conversion using the dcm2nii tool.

The **input arguments** of the module are:
   - **_Input dicom serie directory_**: path to the directory containing the dicom files of the image to be converted.
    - **_Output folder_**: path to the folder to store the results of the execution.
    - **_Output filename_**: name for the output converted file

The **outputs** of the module are:
   - The **nii converted image**, as a .nii.gz file
