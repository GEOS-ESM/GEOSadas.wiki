Welcome to the GEOSadas wiki!

# Setting up full ADAS experiments

The easiest why to set up an ADAS experiment is to use an existing experiment template. Such templates are available [here](https://github.com/GEOS-ESM/GEOSadas/tree/main/src/Applications/GEOSdas_App/testsuites). In the initial release of the ADAS v5.27.1_p3 the following experiment templates are available:

* C48f.input - C48 3DVAR
* C90C.input - C90 3DVAR
* C90C_replay.input - C90 hybrid 4DEnVar, with ensemble replayed to the from FP
* C90C_ens.input - C90 hybrid 4DEnVar
* x0043.input - C360 hybrid 4DEnVar; template for actual official x0043 x-test experiment
* x0044.input - C360 hybrid 4DEnVar; template for actual official x0044 x-test experiment
* prePP.input - full resolution, FP-like, Hybrid 4DEnVar

The user should copy a template of interest, make minor editing to adjust userID and location of experiment home (referred to as FVHOME), and then use the program runjob to process the template, e.g.,

FULLPATH/GEOSadas/install/bin/runjob -l path_of_user_adjusted_template_.input

where FULLPATH is the remainder of the path to the GEOSadas bin directory.

The existing experiment templates can be adjusted for setting experiments for a time period other than those set in the template, and the observing system can also easily be edited to accommodate users need.

The more experienced users can run the base GEOSadas script, namely fvsetup, by hand.

Typically, runjob will prompt the user asking whether to submit the main job to the batch system. In case the user chooses to postpone batch submission, this can be done at a later time by

cd FVHOME/run sbatch g5das.j

Note that in the particular case of x-experiment templates, the main job scripts are named according to the experiment number, e.g., x0043 as x43.j, for its main job (i.e., replace g5das.j above with x43.j).

# Brief Overview of the Experiment Home Directory

The experiment home directory, referred to as FVHOME, is where key controlling scripts, resource files, and restarts live for a given ADAS experiment. This directory should be place in one of discover's nobackup disks, during the setup setup above, since it typically holds large files as the run gets going.

The main subdirectories under FVHOME are:

* run    - controls ADAS cycling
* fcst   - controls forecast issued from cycled restart (initial conditions)
* anasa  - controls running of standalone atmospheric analysis (GSI)
* asens  - controls running of FSOI (forecast-based sensitivities observation impact)

# Running Standalone Atmospheric Analysis 

In many cases it might be desirable to run the GEOS ADAS analysis in standalone mode. This is useful for developers of the analysis system when needing to run multiple tests to adjust a given implementation; many time these tests are done by the user running the same case over and over again. If the user has setup an ADAS experiment following the instruction above, the required script to run a standalone analysis can be found under:

FVHOME/anasa/g5anasa.j

If the user has cycled the ADAS for a few cycles, re-running any of the existing analysis can be accomplished easily by following these steps;

* cd FVHOME/anasa
* touch standalone.17760704_00z
* sbatch g5anasa.j

If the user wants to point to a case, or cases, other than the self experiment the following files need to be edited and adjusted to point to the proper experiment:

* FVHOME/run/bkg.acq
* FVHOME/run/satbias.acq
* FVHOME/anasa/atmens_replay.acq (in case of hybrid analysis)

For example if the user experiment is named myexp and it is expected to use backgrounds from the official x-experiment x0043, the user would need to edit the files above and make changes so as,

original in bkg.acq:

`/archive/u/user/myexp/ana/Y%y4/M%m2/myexp.bkg.eta.%y4%m2%d2_%h2%n2z.nc4`

modified:

`/discover/nobackup/projects/gmao/dadev/dao_it/archive/x0043/ana/Y%y4/M%m2/x0043.bkg.eta.%y4%m2%d2_%h2%n2z.nc4 => myexp.bkg.eta.%y4%m2%d2_%h2%n2z.nc4`

and similarly for all the remaining active (non-commented) lines in these acq files.

Once g5anasa.j has been submitted it will fetch the required backgrounds, observations and, in case of hybrid experiments, the corresponding ensemble of background fields forming the ensemble component of the background error covariance and it will archive the output with all files give "sa" identifiers to be distinguishable from files generated during the regular ADAS cycle.

The standalone analysis script can also be submitted by the date and time of the case-study explicit in the command line. This is done by:

* touch standalone.yyyymmdd_hhz
* sbatch --export=this_nymdhh=yyyymmdd_hh g5anasa.j

where yyyymmdd_hh is convention for 4-digit year, 2-digit month, 2-digit day, and 2-digit hour, e.g., 17760704_12z; hour here must be either 00, 06, 12, or 18. With this capability, it is also possible to run multiple standalone analyses, for different analysis intervals, simultaneously.  Writing a little scrips might be useful to handle such cases, e.g.,

<syntaxhighlight lang="Shell" line='line'>
<pre>
#!/bin/csh 
set hh = 00 
set yyyy = 1776 
set mm = 07 
foreach dd ( `seq -f %02g  4 5` ) 
  set this_nymdhh = ${yyyy}${mm}${dd}_${hh} 
  touch standalone.${this_nymdhh}z 
  sbatch --export=this_nymdhh="${this_nymdhh}" g5anasa.j 
end 
</pre>
</syntaxhighlight>

In the example above, the script runs 2 instances of the analysis one for 17760704_00 and another for 17760705_00. <br>
**CAUTION**: these parallel runs can take over the batch queue, especially if the user has high priority access, so be kind to others and do not submit more than about a few of these at a time (five or six). 

Note that when the submission command line with the option _this_nymdhh_ is used, the output of the standalone experiment will not be archived; the output will transfer from _tmpdir_ to subdirectories of FVHOME.
 
