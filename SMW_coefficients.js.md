## Overview:
Coefficients for the SMW algorithm.
* ### Purpose: 
This module provides coefficients for the Statistical Mono-Window (SMW) algorithm used to compute Land Surface Temperature (LST) for various Landsat satellites.
* ### Functionality:
* The module exports several collections of coefficients ('**coeff_SMW_L4**', '**coeff_SMW_L5**', '**coeff_SMW_L7**', '**coeff_SMW_L8**', '**coeff_SMW_L9**'), each tailored for a specific Landsat satellite.
* Each collection contains a set of features, where each feature represents a specific Total Precipitable Water (TPW) bin position ('**TPWpos**') and its associated coefficients ('**A**', '**B**', '**C**').
## Observations:
1. The module provides a structured and organized set of coefficients for the SMW algorithm, which are essential for computing LST values for Landsat images.
2. The coefficients are mapped to the image based on the TPW bin position, which is likely determined from the '**NCEP_TPW.js**' module.
3. The module has been updated over time to accommodate newer Landsat satellites like '**L9**'.
4. The coefficients are crucial for the '**SMWalgorithm.js**' module, where they are used in the LST computation formula.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)