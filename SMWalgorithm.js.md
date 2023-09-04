## Overview:
Core LST computation using the SMW algorithm
* ### Purpose: 
This module provides a function to compute the Land Surface Temperature (LST) using the Statistical Mono-Window (SMW) algorithm.
* ### Functionality:
1. **Compute LST using SMW Algorithm**: The function '**addBand**' is designed to compute LST values for a given Landsat image. It:
* Takes in the Landsat satellite id ('**L4**', '**L5**', '**L7**', '**L8**', '**L9**') and an image as inputs.
* Selects the appropriate coefficients for the SMW algorithm based on the satellite id.
* Creates lookups for the algorithm coefficients using the Total Precipitable Water (TPW) bin position.
* Maps coefficients to the image using the TPW bin position.
* Selects the appropriate Thermal Infrared (TIR) band based on the satellite id.
* Computes the LST using the formula '**A*Tb1/em1 + B/em1 + C**', where '**A**', '**B**', and '**C**' are the SMW coefficients, '**Tb1**' is the brightness temperature from the TIR band, and '**em1**' is the emissivity.
* Adds the computed LST values as a new band to the input image.
* Returns the image with the added LST band.
## Observations:
1. The module provides a comprehensive function to compute LST values for Landsat images using the SMW algorithm.
2. The module uses Google Earth Engine functions, specifically image expressions, to compute LST values.
3. The SMW algorithm requires specific coefficients ('**A**', '**B**', '**C**') that are mapped to the image based on the TPW bin position. These coefficients are fetched from the '**SMW_coefficients.js**' module.
4. The module has been updated over time to accommodate newer Landsat satellites like '**L9**'.
5. The LST computation considers emissivity and brightness temperature, which are essential parameters for accurate LST estimation.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)