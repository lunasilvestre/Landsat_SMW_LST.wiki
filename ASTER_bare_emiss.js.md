## Overview:
Bare ground emissivity computation using ASTER data.
* ### Purpose:
This module applies a vegetation cover correction to ASTER emissivity to obtain a bare ground emissivity component at each pixel.
* ### Functionality:
* The module fetches ASTER emissivity data.
* Computes ASTER Fraction of Vegetation Cover (FVC) from NDVI.
* Provides functions to compute bare ground emissivity for each band (from band10 to band14) using the formula '**(EM - 0.99*fvc)/(1.0-fvc)**', where '**EM**' is the ASTER emissivity and '**fvc**' is the ASTER FVC.
## Observations:
1. The module provides a mechanism to adjust ASTER emissivity values based on vegetation cover, which is crucial for accurate LST estimation.
2. The module uses Google Earth Engine functions and relies on ASTER GED data.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)