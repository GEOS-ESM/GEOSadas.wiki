The following provides a set of instructions for running JEDI within the GEOSadas Workflow. Users should be aware that the instructions here will be changing frequently, as minor inconveniences are expected to be uncovered as the general users tries to exercise this capability.

### General blurb on JEDI-enabled GEOS ADAS

Users should be aware of the following nuances in this initial version of GEOS-JEDI.

1. This version is provided simply for testing purposes; this is a not a final configuration suitable to near-real-time applications such as GEOS-FP, GEOS-IT and reanalysis. However, the configuration provided here is expected to evolve rapidly and eventually support applications such as GEOS-FP and GEOS-IT to run --- no reanalysis configuration is planned for GEOS-JEDI.

2. This initial release includes JEDI settings for only 3D-VAR and 3D-FGAT (default); the GSI settings are as usual, 3D-FGAT.

3. An experiment input file, **x50jedi.input** (handled by runjob), sets up a rather simplified configuration of GSI to have as much consistency as possible between the two analyses set to run concurrently.  Specifically, the following is revised in the GSI configuration:

* Single outer-loop
* NetCDF-diags on
* No TLNMC
* No Dry Mass Constraint
* No NST analysis
* 100 inner iterations; 100 orthogonalized vectors
* write out true value of cost information 
* Off obs-systems: ATMS-N21, OMPS-NL (N21 & NPP)
 
### Setting up JEDI to run within a GEOS ADAS experiment workflow

The Perl program **setup_aanajedi.pl ** provides the mechanism to setup JEDI within GEOS. This program lives in the bin directory of a GEOS ADAS build. To get things going follow the steps below:

1. Use **runjob -l x50jedi.input** to setup a regular ADAS experiment (with the GSI opts revised as laid out above).

2. cd to GEOSadas/src/Applications/GEOSdas_App/jedi, look at: **cmd_jediset.test** and do:
   * Edit this file
   * Adjust the location of the JEDI build, if necessary
   * Adjust the archiving location for your run (should be whatever you set for env var ARCHIVE) 
   * Adjust the location of the input IODA files (see below)

**NOTE**: this step will be changed soon - this will be handled by the setup of GEOS-ADAS (users won't have to worry about this).

Step (2) above, creates a subdirectory in FVHOME/run named jedi, that is, you can see the controlling and configuration file for GEOS-JEDI under FVHOME/run/jedi.

### Relevant aspects of the GEOS-JEDI configuration

The configuration of JEDI when running within the GEOS ADAS Workflow is controlled in the file **JEDIanaConfig.csh** found under FVHOME/run/jedi. In this, the following are flags to know about; you should not change them unless you know better.


### Working from a crash

Let's consider the situation when a user submitted the GEOS ADAS job associated with the x51jedi experiment in consideration here. Let's  assume further that the crash happens when GEOS is trying to run the JEDI component. As typical, a morgue directory will result from the crash. GEOS provides the ability for a user to run the JEDI component from the crashed pieces in the morgue. For that, the first thing to do is to move the morgue directory back to its original fvwork.#### name (cat FVHOME/.FVWORK to find out the original FVWORK name).

Assuming the user has something else to try to correct for the failure - and has made the correction where needed - the JEDI part can be re-submitted directly from where the crash landed by running:

A. move the file name _jedi_run_var.j (in FVHOME/run/jedi) to simply jedi_run_var.j 

B. then execute ut_jedi.j at command line, i.e., type ./ut_jedi.j


### Where does the JEDI-related output go?