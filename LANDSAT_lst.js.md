## Overview:
Main module for LST computation.
* ### Purpose: 
This module is designed to compute Land Surface Temperature (LST) from the Landsat series of satellites using Google Earth Engine.

* ### Dependencies: 
The module relies on several other modules from the toolbox:
* NCEP_TPW.js: Likely handles Total Precipitable Water computations.
* cloudmask.js: Provides cloud masking functions.
* compute_NDVI.js: Computes the Normalized Difference Vegetation Index.
* compute_FVC.js: Computes the Fraction of Vegetation cover.
* compute_emissivity.js: Computes surface emissivity.
* SMWalgorithm.js: Likely the core algorithm for computing LST.

* ### Functionality: 
The module provides a function collection that:
* Takes in parameters like the Landsat satellite id, date range, region of interest, and a flag to determine the method of emissivity computation.
* Loads the appropriate Landsat data based on the provided satellite id.
* Applies cloud masking, computes NDVI, FVC, Total Precipitable Water, and emissivity.
* Combines the computed bands with the original Landsat bands.
* Computes the LST using the SMWalgorithm.js module.
* Returns an image collection with the computed LST and other bands.

## Observations:
1. The module is well-structured, with clear dependencies and a main function that orchestrates the LST computation process.
2. The module uses Google Earth Engine functions and collections, which will need to be replaced or refactored for a Python-based framework.
3. The Landsat data is fetched based on the provided satellite id (L4, L5, L7, L8, L9), and the module has been updated over time to accommodate newer Landsat satellites like L9.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)