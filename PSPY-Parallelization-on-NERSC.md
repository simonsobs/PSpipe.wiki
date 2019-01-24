**Under construction (Last Updated by DW on Jan 24th, 2019)**

# PSPY Parallelization on NERSC

This article briefly describes how to parallize PSPY tasks (e.g. Monte-Calro Covariance Calculation) on NERSC clusters, in particular on Cori. 

## System Requirement

PSPY uses `OpenMPI` (via python warraper `mpi4py`) to acess MPI features, make sure that you load `OpenMPI` by adding the following line (`module load openmpi`) to `~/.bashrc.ext` 

Note: There is a known issue on NERSC cori cluster, which python crashes if you load `mpi4py` on a login node. For a parallelized task, you will either have to run it on the interactive more, or submit it to the batch queue.

## pspy/so_mpi.py module













