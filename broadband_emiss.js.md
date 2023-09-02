## Overview:
Broadband emissivity computation using ASTER data.
* ### Purpose: 
This module computes broad-band emissivity from ASTER GED.
* ### Functionality:
The module provides a function '**addBand**' that:
* Takes a boolean flag '**dynamic**' to determine the method of emissivity computation.
* Computes emissivity for each band (from band10 to band14) using either the original ASTER emissivity or a dynamic emissivity that considers vegetation cover.
* Computes broad-band emissivity using a weighted sum of the emissivity values from each band.
* Adds the computed broad-band emissivity as a new band named 'BBE' to the input image.
## Observations:
1. The module provides a mechanism to compute broad-band emissivity, which is a weighted average of emissivity values from multiple bands.
2. The module uses Google Earth Engine functions and relies on ASTER GED data as well as the '**ASTER_bare_emiss.js**' module for vegetation cover correction.

[Back to Table of Contents](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki)