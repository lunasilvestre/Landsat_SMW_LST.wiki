# Landsat SMW LST Toolbox Wiki

Welcome to the Landsat SMW LST Toolbox Wiki! This toolbox is a refactored Python-based framework that replicates the functionality of the original Google Earth Engine toolbox developed by Sofia Ermida. The aim of this wiki is to provide comprehensive documentation on the structure, functionality, and usage of the toolbox.

## Table of Contents
1. ### Introduction
* Background
* Purpose of the Toolbox
* Acknowledgment to the Original Author

2. ### Module Overview
* [LANDSAT_lst.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/LANDSAT_lst.js): Main module for LST computation.
* [NCEP_TPW.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/NCEP_TPW.js): Atmospheric water vapor data matching.
* [cloudmask.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/cloudmask.js): Cloud masking functions.
* [compute_NDVI.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/compute_NDVI.js): NDVI computation.
* [compute_FVC.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/compute_FVC.js): Fraction of Vegetation Cover computation.
* [compute_emissivity.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/compute_emissivity.js): Surface emissivity computation.
* [SMWalgorithm.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/SMWalgorithm.js): Core LST computation using the SMW algorithm.
* [SMW_coefficients.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/SMW_coefficients.js): Coefficients for the SMW algorithm.
* [ASTER_bare_emiss.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/ASTER_bare_emiss.js): Bare ground emissivity computation using ASTER data.
* [broadband_emiss.js](https://github.com/lunasilvestre/Landsat_SMW_LST/wiki/broadband_emiss.js): Broadband emissivity computation using ASTER data.

3. ### Refactoring Guide
* Steps and considerations taken during the refactoring process.
* Python libraries and tools used to replace Google Earth Engine functionalities.

4. ### Usage Guide
* How to set up and use the refactored Python-based framework.
* Example workflows.

5. ### Contributing
* Guidelines for developers who wish to contribute to the toolbox.

7. [References & Further Reading](#)
* Original paper by Sofia Ermida.
* Other relevant literature.