## Overview:
NDVI computation.
* ### Purpose: 
This module provides a function to compute the Normalized Difference Vegetation Index (NDVI) values for Landsat images.
* ### Functionality:
1. **Compute NDVI**: The function '**addBand**' is designed to compute NDVI values for a given Landsat image. It:
* Takes in the Landsat satellite id ('**L4**', '**L5**', '**L7**', '**L8**', '**L9**') and an image as inputs.
* Chooses the appropriate NIR (Near-Infrared) and Red bands based on the satellite id.
* Computes the NDVI using the formula '**(nir-red)/(nir+red)**'.
* Adds the computed NDVI values as a new band to the input image.
* Returns the image with the added NDVI band.
## Observations:
1. The module provides a straightforward function to compute NDVI values for Landsat images using the appropriate bands based on the satellite id.
2. The module uses Google Earth Engine functions, specifically image expressions, to compute NDVI values.
3. NDVI is a crucial vegetation index that can influence LST computations, especially in vegetated areas. It's an essential preprocessing step before computing LST.
4. The module has been updated over time to accommodate newer Landsat satellites like '**L9**' and to use Collection 2 Level 2 Surface Reflectance data.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)