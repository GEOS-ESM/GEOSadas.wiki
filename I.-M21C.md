This provide a series of brief tips related to M21C.

Cloning and building the GEOS ADAS software for M21C is no different than cloning and build of any version of GEOSadas; please refer to other items in the GEOSadas Wiki for information on that.

General users trying to start an experiment that will be performed on top of M21C - perhaps to implement a necessary modification to M21C (and a corresponding patch); or to study a science variation of what's implemented in M21C - should be interested in starting by simply cloning M21C and reproducing its results for a given period. This Wiki has a section on "How to reproduce GEOSadas results" but this is laid out again here for the sake of clarity and specificity for referring M21C.

### EDIT EXPERIMENT INPUT FILE:

To setup an experiment users should simply edit an m21c input file found under: src/Applications/GEOSdas_App/testinputs. For example, simply copy the file m21c_j98.input into a directory of your own; as such this input file starts an experiment associated with the first stream of M21C - on 19971230 21Z. User should be concerned about editing things like:

1. Internet plots locations.
2. FVHOME - the location of the experiment driving scripts and resources.
3. FVICS - the tar ball containing the initial conditions for the experiment (in this case, a file on 19971230 21Z)
4. End year-month-day
5. Select group - this is the group ID used for SLURM jobs
6. The user can also change the experiment name from m21c_j98 to whatever reasonable name (no more that 12 or so characters); in this case, renamed the input file accordingly.

and that's pretty much it. Now don't worry about changing the defaults settings appearing within the square brackets. For example, when changing the group ID the experiment will run under, the lines in the input file above,

`Select group: [g2538]`

`> g0613`

need simply change to 

`Select group: [g2538]`

`> s0123`

where "s0123' is an arbitrary ID used for illustration here.

### SETUP EXPERIMENT:

Once the input file has been edited with entries that make sense to a particular user. Then, simply use the script called _**runjob**_ found in the bin directory of your build to process the input file. It is advisable, though typically not needed, to set the proper module environment before executing _**runjob**_. In summary, two steps to setup the experiment:

1. source YOURPATH_TO_GEOSADAS_BIN/g5_modules
2. YOURPATH_TO_GEOSADAS_BIN/runjob -l m21c_j98,input

The user will be prompted with about three questions - whose answers should all be y (for yes), and the experiment will be set - be patient, setting up the ensemble requires unfolding a couple of large tar-balls. 

To the final question - submit to SLURM - stick to the (default) no. The reason for this is that you might want to edit the two main job scripts for the DAS: m21c.j and atm_ens.j to fill SLURM specific settings in case you need to, before submitting the job - refer to other parts of the GEOSadas Wiki for more on this.

### REPRODUCING M21C:

Assuming no consistent computing environments, pointing to M21C restarts should be enough to ensure reproducibility of the Deterministic (Central) DAS.
