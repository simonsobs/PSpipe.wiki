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

You will have to first load the module, and initialize it. (MPI features are turned off by a default)

```python
from pspy import so_map, so_window, pspy_utils, so_mpi, so_mcm, so_config, so_spectra, sph_tools
so_mpi.init(True)
```
Here, I would like to make an output directory, but I want to create only it once by a single machine. So I make a machine with rank=0 to create the output directory, while other machines to wait for the folder to be created by using `so_mpi.barrier()`

```python
if so_mpi.rank == 0:
    pspy_utils.create_directory(output_dir)
else: pass
so_mpi.barrier()
```
Now, I use `nsims = 256` to compute MC covariance matrix. So we should determine how many sims each machine in MPI pool to process.  

```python
subtasks = so_mpi.taskrange(nsims-1)
```
Then each machine can process only the tasks which it is assinged to. \

```python
for sim_idx in subtasks:
    if os.path.exists(output_path('spectra_lensed_ncomp%d_%04d.dat'%(ncomp,sim_idx))): continue
    alms  = so_map.read_alm(alm_input_temp.format(sim_idx), ncomp)
```

## Running a parallized job. 

You can either submit slurm batch script to SLURM queue, or just run it on an interactive node. Here is an example of a SLURM batch file (https://github.com/simonsobs/PSpipe/blob/master/test/test_mc_cov.batch). You can submit it by using the `sbatch` command.

`sbatch test_mc_cov.batch`

In order to run the job on an interactive mode, you will need to use `srun` command, which is similar to `mpirun`.

```
export OMP_NUM_THREADS=16
srun -n 4 -c 16 python test_mc_cov.py
```

Here, I run four `python test_mc_cov.py` parallelly, and each run has 16 cores available.    




















