## Overview:
Cloud masking functions.
* ### Purpose: 
This module provides functions to mask clouds and cloud shadows using the Quality band of Landsat images.
* ### Functionality:
1. **Cloud Mask for TOA (Top of Atmosphere) Data**: 
The function '**toa**' is designed to mask clouds in TOA data. It:
* Selects the 'QA_PIXEL' band from the input image.
* Uses bitwise operations to identify cloud pixels.
* Updates the mask of the image to exclude cloud pixels.
* Returns the cloud-masked image.
2. **Cloud Mask for SR (Surface Reflectance) Data**: 
The function '**sr**' is designed to mask clouds and cloud shadows in SR data. It:
* Selects the 'QA_PIXEL' band from the input image.
* Uses bitwise operations to identify cloud and cloud shadow pixels.
* Updates the mask of the image to exclude cloud and cloud shadow pixels.
* Returns the cloud-masked image.
## Observations:
1. The module provides straightforward cloud masking functions for both TOA and SR data using the 'QA_PIXEL' band of Landsat images.
2. The module uses Google Earth Engine functions, specifically bitwise operations on image bands, to identify and mask cloud pixels.
3. The masking functions are essential preprocessing steps before computing LST to ensure that cloud-contaminated pixels do not influence the results.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)