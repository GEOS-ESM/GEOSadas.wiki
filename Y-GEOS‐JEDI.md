The following provides a set of instructions for running JEDI within the GEOSadas Workflow. Users should be aware that the instructions here will be changing frequently, as minor inconveniences are expected to be uncovered as the general users tries to exercise this capability.

**### General blurb on JEDI-enabled GEOS ADAS**

Users should be aware of the following nuances in this initial version of GEOS-JEDI.

1. This version is provided simply for testing purposes; this is a not a final configuration suitable to near-real-time applications such as GEOS-FP, GEOS-IT and reanalysis. However, the configuration provided here is expected to evolve rapidly and eventually support applications such as GEOS-FP and GEOS-IT to run --- no reanalysis configuration is planned for GEOS-JEDI.

2. This initial release includes JEDI settings for only 3D-VAR and 3D-FGAT (default); the GSI settings are as usual, 3D-FGAT.

3. An experiment input file, **x51jedi.input** (handled by runjob), sets up a rather simplified configuration of GSI to have as much consistency as possible between the two analyses set to run concurrently.  Specifically, the following is revised in the GSI configuration:

* Single outer-loop
* NetCDF-diags on
* No TLNMC
* No Dry Mass Constraint
* No NST analysis
* 100 inner iterations; 100 orthogonalized vectors
* write out true value of cost information 
 
4. Users running  