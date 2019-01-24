**Under construction (Last Updated by DW on Jan 24th, 2019)**

# PSPY Parallelization on NERSC

This article briefly describes how to parallize PSPY tasks (e.g. Monte-Calro Covariance Calculation) on NERSC clusters, in particular on Cori. 

## System Requirement

PSPY uses `OpenMPI` (via python warraper `mpi4py`) to access MPI/OpenMPI features, make sure that you load `OpenMPI` by adding the following line (`module load openmpi`) to `~/.bashrc.ext` 

Note: There is a known issue on NERSC cori cluster, which python crashes if you load `mpi4py` on a login node. For a parallelized task, you will either have to run it on the interactive mode, or submit it to the batch queue.

## Parallelizing a task with so_mpi.py

PSPY handles most of MPI/OpenMPI features through `so_mpi.py` module. In fact, it is a simple wrapper around `mpi4py` module. For full functionatlies, please refer to the source code at https://github.com/simonsobs/PSpipe/blob/master/pspy/so_mpi.py. The following list is the summary of what has been implemented so far. 

* Allow transfer of dictionaries or numpy arraies across different ranks. By default, it merge dictionaries into a single dictionary, which is helpful if you want to collect the data to single machine for a post-processing. For a numpy array, it can either add or append transfered vectors/matrices.
* Given the number of jobs (e.x. a number of simulations to process), it can evenly divide the load over different machines. 

## Example test/test_mc_cov.py

Here, I go through a simple example on how to use `so_mpi.py`. The test script is located at https://github.com/simonsobs/PSpipe/blob/master/test/test_mc_cov.py. 





















