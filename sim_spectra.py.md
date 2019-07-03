Now all the preparatory work is done and we can compute some spectra !

This is done with sim_spectra.py 

https://github.com/simonsobs/PSpipe/blob/master/project/AnalyseSims/sim_spectra.py

and should be run in the folder you used for the window function and mode coupling computation.

This bit is pretty fast and can be done in interactive mode

salloc -N 1 -C haswell -q interactive -t 01:00:00

export OMP_NUM_THREADS=64

python sim_spectra.py global_sims_all.dict

Using the same dictionnary file as used for the mode coupling computation, you will get a bunch of signal only spectra.

You can plot the spectra using

python sim_spectra_plot.py global_sims_all.dict

it will produce plot looking like

![](https://github.com/simonsobs/PSpipe/blob/master/wiki_plot/example_spectra_plot_noiseless.png)