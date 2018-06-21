The intention of this user manual is to just to provide some guidance regarding the execution of the extension. For an explanation of the underlaying algorithms, please refer to the [paper](http://dx.doi.org/10.1002/jmri.25585).

## Execution pipeline

The SPAL extension has **8 main modules** to be executed in order, this are:

   - 1   Bias correction
   - 2   Intra-volume movement correction
   - 3   1st outlier rejection and reference volume extaction
   - 4.1 Initial uterus rigid registration
   - 4.2 Brain rigid registration
   - 4.3 Non-rigid uterus registration
   - 5   2nd outlier rejection
   - 6   Time activity curves generation

In addition, **2 extra modules** have been included under the 'Utils' section:

   - Average MRI time serie
   - Dicom2nii conversion 
