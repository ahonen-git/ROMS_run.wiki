Welcome to the ROMS_run wiki!

## inx
- The default setting is for executing with a single core.
- To change it to multi-core setting, you need to address following configurations
 - Modify **NtileI** and/or **NtileJ** in the IN file.
 - Modify to **define MPI** in the HEADER file.
 - Set **OPT_PARALLEL="on"** in build.config.inx
 - Set appropriate values for **N_NODES, N_CPUS and N_MPIP**.
