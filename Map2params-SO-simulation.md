This page describes how to use the scripts in https://github.com/simonsobs/PSpipe/tree/master/project/AnalyseSims
to get power spectra and Covariance matrices of the SO official simulations using PSpipe.

The SO simulations are produced by Andrea Zonca using mapsims: https://github.com/simonsobs/mapsims

and are documented in : https://mapsims.readthedocs.io/en/latest/

They contain:

- Noise simulations generated using the SO_noise_calculator.
- Extra-galactic simulations generated using WebSky: https://mocks.cita.utoronto.ca/index.php/WebSky_Extragalactic_CMB_Mocks
- Galactic simulations generated using PySM: https://github.com/bthorne93/PySM_public

The power spectrum pipeline is done in four different steps:

-Coadd the simulations together, this is done with the python script: combine_sims.py
-Pre-compute window function and mode coupling matrix: sim_window_and_bbl.py
-Compute all cross spectra of the simulations: sim_spectra.py
-Compute all covariance matrix element: sim_covariance.py