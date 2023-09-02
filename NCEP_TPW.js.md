## Overview:
Atmospheric water vapor data matching.
* ### Purpose: 
This module is designed to match atmospheric water vapor data from the NCEP reanalysis to each Landsat image. The total precipitable water (TPW) values are interpolated from the 6-hourly model times to the image time.

* ### Functionality: 
The module provides a function addBand that:
* Takes in an image as input.
* Computes the date of the image and selects the day of interest.
* Loads the atmospheric data collection from the NCEP_RE/surface_wv dataset.
* Selects the two closest model times to the image date.
* Interpolates the TPW values based on the two closest model times.
* Bins the TPW values into specific ranges.
* Adds the TPW values and their respective bins as bands to the input image.
* Returns the image with the added TPW bands.

## Observations:
1. The module is focused on fetching and processing atmospheric water vapor data to match it with Landsat images.
2. The module uses Google Earth Engine functions and collections, specifically the NCEP_RE/surface_wv dataset, which will need to be replaced or refactored for a Python-based framework.
3. The TPW values are binned into specific ranges, which are likely used in the SMWalgorithm.js module for LST computation.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)