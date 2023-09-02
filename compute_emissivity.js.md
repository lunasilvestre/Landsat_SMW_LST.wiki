## Overview:
Surface emissivity computation.
* ### Purpose: 
This module provides a function to compute surface emissivity for Landsat images.
* ### Functionality:
1. **Compute Emissivity**: The function '**addBand**' is designed to compute emissivity values for a given Landsat image. It:
* Takes in the Landsat satellite id ('**L4**', '**L5**', '**L7**', '**L8**'), a boolean flag '**use_ndvi**' to determine the method of emissivity computation, and an image as inputs.
* Computes coefficients ('**c13**', '**c14**', '**c**') based on the satellite id.
* Uses ASTER data to compute emissivity for bare surfaces.
* Computes dynamic emissivity using the Fraction of Vegetation Cover (FVC) and the bare surface emissivity.
* Optionally, computes emissivity directly from ASTER without vegetation correction.
* Prescribes emissivity values for water and snow/ice bodies based on the 'QA_PIXEL' band.
* Adds the computed emissivity values as a new band to the input image.
* Returns the image with the added emissivity band.
## Observations:
1. The module provides a comprehensive function to compute emissivity values for Landsat images using ASTER data and the NDVI band.
2. The module uses Google Earth Engine functions, specifically image expressions, to compute emissivity values.
3. Emissivity is a crucial parameter that influences LST computations. It provides information about the efficiency of a surface in emitting thermal radiation.
4. The module offers flexibility in emissivity computation by allowing users to choose between dynamic emissivity (using FVC) and direct ASTER-based emissivity.
5. The module mentions the use of ASTER_bare_emiss.js, which provides functions to compute emissivity for bare surfaces using ASTER data.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)