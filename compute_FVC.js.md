## Overview:
Fraction of Vegetation Cover computation.
* ### Purpose: 
This module provides a function to compute the Fraction of Vegetation Cover (FVC) from NDVI values for Landsat images.
* ### Functionality:
1. '**Compute FVC**': The function '**addBand**' is designed to compute FVC values for a given Landsat image. It:
* Takes in the Landsat satellite id ('**L4**', '**L5**', '**L7**', '**L8**') and an image as inputs.
* Selects the NDVI band from the input image.
* Computes the FVC using the formula '**((ndvi-ndvi_bg)/(ndvi_vg - ndvi_bg))^2**', where '**ndvi_bg**' is the background NDVI value (0.2) and '**ndvi_vg**' is the vegetation NDVI value (0.86).
* Ensures that FVC values are within the range [0, 1].
* Adds the computed FVC values as a new band to the input image.
* Returns the image with the added FVC band.
## Observations:
1. The module provides a straightforward function to compute FVC values for Landsat images using the NDVI band.
2. The module uses Google Earth Engine functions, specifically image expressions, to compute FVC values.
3. FVC is an essential metric that provides information about the amount of vegetation cover in a given area. It can influence LST computations, especially in vegetated areas.
4. The module mentions that the compute_NDVI.js function must be called before this one, which means NDVI values should already be present in the image before computing FVC.
5. The module also mentions the use of SMW_coefficients.js, which might provide coefficients or parameters used in the LST computation process.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)