The second step of the simulation analysis pipeline is to define window functions and compute their associated mode coupling matrices.
This is done by running:

python sim_window_and_bbl.py global_sims_all.dict

Note that this bit of computation takes some time (for high lmax and high nside) so you won't be able to run it on an interactive node, we provide a submission script sufficient for lmax=5000 in

