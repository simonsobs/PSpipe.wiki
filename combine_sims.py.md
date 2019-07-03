The first step is to coadd the simulations together this is done by running:
python combine_sims.py global_sims_combine.dict

The dictionary file  'global_sims_combine.dict' can be found in  : https://github.com/simonsobs/PSpipe/blob/master/project/AnalyseSims/NERSC_run/global_sims_combine.dict

By default the components that would be coadded are: 
combined=dust + synchrotro + freefree + ame + cib + cmb + ksz + tsz

