Welcome to the GEOSadas wiki!

# Things you should know before running GEOS ADAS

Although GEOS ADAS supports multiple flavors of assimilation strategies (e.g. 3DVAR, 4DVAR, 3D/4DEnVar, Hybrid 3D/4DEnvar), most entail assimilating observations using an Incremental Analysis Update (IAU; [Bloom et al. 1996](https://journals.ametsoc.org/view/journals/mwre/124/6/1520-0493_1996_124_1256_dauiau_2_0_co_2.xml), [Takacs et al. 2016](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.2786)) methodology. That is, corrections provided by its analysis solver, the Gridpoint Statistical Interpolation (GSI; e.g., [Kliest et al. 2009](https://journals.ametsoc.org/view/journals/mwre/137/3/2008mwr2623.1.xml), and references therein), are not used to update model initial conditions, but are rather turned into tendencies used to force the model for (typically) six hours; this period is sometimes referred to as the corrector step of IAU. As such, IAU also involves a so-called predictor step from which background fields are derived for each analysis. 

In its more typical workflow,  GEOS ADAS starts three hours before a synoptic hour, e.g. at 0900 UTC, from background and initial condition fields available from a previous cycle; collect observations covering the subsequent six-hour interval, i.e. 0900-1500 UTC, and solves GSI over this interval; increments from GSI form IAU tendencies used to force a GEOS AGCM integration over the six-hour interval starting from initial conditions at 0900 UTC (the _corrector_ step); model initial conditions for the next cycle are written out at the end of this six-hour IAU period, i.e., at 1500 UTC; from this point on, the analysis tendencies are zeroed out so that the model can be integrated free from the influence of the analysis; background fields for the next cycle are typically collected by continuing to integrate the model (without stoping) for another six-hours, i.e., until 21000 UTC - the _predictor_ step  - backgrounds are written at difference frequency depending on the flavor of variational analysis being exercised. A schematic diagram representative of the 3DVAR settings used in MERRA-2 appears [here](https://gmao.gsfc.nasa.gov/intranet/research/modeling/agcm/geos5/GEOSADAS-DOC/m2_3diau.pdf).

In a setting such as GEOS Forward Processing (FP), the model continues to integrate beyond the six-hour background period, all the way to the end of the desired length forecast; in the developer experimental settings, the model integration end at the end of the background (predictor) interval, so the next corrector-predictor cycle can promptly begin. 

The "12-hour" corrector-predictor cycle of development mode provides the most efficient way of cycling the assimilation system when observations are available in the database (archive) and there is no need to wait for new observations to arrive. However, in this case, since mid-range forecasts are not obtained as a direct extension of the model corrector-predictor integration period, forecasts must be issued after-the-fact. 

Another workflow for the cycle also available in GEOS ADAS, though rarely exercised, is also worthwhile mentioning. This is a workflow supporting 4DVAR-type experiments. In this case, since model trajectories need to be generated to feed in the tangent linear and adjoint models used in the GSI solver, it is more efficient to reverse the workflow described above and start the cycling by integrating the model, free from analysis tendencies, for a period of, say, 6-hours to obtained trajectory and background fields. This integration is followed by a call to the GSI 4D solver. In a single outer loop context, this solver provides increments for an integration of the model started from the same initial condition as that used to generate trajectories and background, but now using a 6-hour IAU corrector setting similar to that described previously, with model initial conditions for the next cycle being written at the end of this six-hour period. In FP-like scenarios, this integration can be extended without stoping the model to cover the whole length to the forecast; in developmemnt mode, the integration ends at the end of the IAU 6-hour period, and a new cycle in started with the model generating trajectories and backgrounds, and so on. The multiple outer-loop strategy is also accommodated in the existing workflow. 

The workflow for the current Hybrid 4DEnVar flavor of GEOS ADAS is no different than that for its 3DVAR counterpart. The exception is that a Hybrid DA strategy also involves running an ensemble DA system (either in parallel or sequentially with its hybrid ADAS). A detailed documentation of the ensemble-variational machinery in GEOS ADAS is presented in [Todling and El Akkraoui (2019)](https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf).

# Setting up full GEOS ADAS experiments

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

# Brief Overview of a GEOS ADAS Experiment Home Directory

The experiment home directory, referred to as FVHOME, is where key controlling scripts, resource files, and restarts live for a given ADAS experiment. This directory should be place in one of discover's nobackup disks, during the setup setup above, since it typically holds large files as the run gets going.

The main subdirectories under FVHOME are:

* run    - controls ADAS cycling (corrector-predictor steps)
* fcst   - controls forecast issued from cycled restart (initial conditions)
* anasa  - controls running of standalone atmospheric analysis (GSI)
* asens  - controls running of FSOI (forecast-based sensitivities observation impact)

# Running Model Forecasts within the ADAS Context
 
As mentioned in the introductory section here, in development mode, forecasts from cycled analyses and restarts are performed after the fact; they are not performed as automatic extensions to the predictor step of IAU (as done in FP-like settings). However, in many of the experiment template examples provided previously, forecasts are launched automatically by the main ADAS driving scripts at 1500 and 2100 UTC; the corresponding 1800 and 0000 UTC analyses. The actual forecast script, _g5fcst.j_, lives under FVHOME/fcst.

Users can also launch forecasts on their own by following steps similar to

cd FVHOME/fcst <br>
touch forecast.19970704_09z <br>
sbatch g5fcst.j <br>

The length of the forecast is controlled by the CAP.rc.tmpl file under the FVHOME/fcst directory. By default, the example above will retrieve initial conditions from the underlying (user) experiment related to FVHOME. In these cases, the IAU tendency files are also retrieved as part of the initial conditions, this is because the forecast framework in ADAS integrates from the beginning of the IAU period, rather than another time (see below). Specifically, in the example case in the introduction when the ADAS cycle covers the period from 0900 to 2100 UTC, forecasts from a 1200 UTC analysis can be issued in three possible ways:
 
1. Starting at the end of the background period, i.e., 2100 UTC
2. Starting at the end of the IAU corrector step, i.e., 1500 UTC
3. Starting at the initial time of the cycle, i.e., 0900 UTC

The quickest and most economic way is (1) above since it avoids redundancy in redoing parts of the cycle; it simply picks up from where the ADAS cycling left off. However, the defaults in the ADAS are such that initial conditions for this case (i.e., the final state of the model integration at the end of the IAU predictor step) are never available. During corrector-predictor cycle, a complete set of restarts is only written at the end of the corrector step, i.e., at 1500 UTC in the example above. Launching forecasts from this time, option (2) above, would simply involve the basic model initial conditions and a setup of the model control file (AGCM.rc.tmpl) to let the model run free from the influence of the analysis, all such influence are retained in the restarts. This introduces some redundancy since it repeats the predictor part of the integration (already performed during the ADAS cycle). As oddly as it might seem, for practical (and historical) reasons related to model output management, option (3) is that embedded in the default settings. This option reruns the first 12 hours of the ADAS cycle -- and indeed a test of consistency in the regression tests makes sure it is indeed the case that outputs from the first 12 hours of the forecast agrees with corresponding ones produced during the cycle. A schematic representation of the equivalence between the ADAS cycle and parts a corresponding forecasts is found [here](https://gmao.gsfc.nasa.gov/intranet/research/modeling/agcm/geos5/GEOSADAS-DOC/adas_cycle_offline_fcst.pdf)

In the x-like experimental settings the length of the forecasts are controlled by files CAP_15.rc.tmpl and CAP_21.rc.tmpl: the former is set to run forecasts from 1500 UTC initial conditions for 33 hours; the latter controls forecasts from 2100 UTC initial conditions and is set to 123 hours (5 day and 3 hours).  The initial time of these forecasts and their corresponding length is associated with machinery for deriving observation impacts through the Forecast-based Sensitivity Observation Impact (FSOI; e.g., [Diniz and Todling 2019](https://rmets.onlinelibrary.wiley.com/doi/full/10.1002/qj.3705), and references therein); more on this in subsequent sections.

It is simple to turn off the automatic generation of forecasts while the ADAS cycles. This is controlled by the environment variable FCSTIMES in the main ADAS job scripts (e.g., g5das.j). Commenting out the settings for this environment variable shuts off any automation in the launching of forecasts. This is sometimes useful when the batch queues are too full or the user is mainly interested in the what happens in the cycle itself. As we have seen above, forecasts can always be issued after the fact; offline.

Assuming that initial conditions are available, that is, that the underlying ADAS has cycled through the period of interest, it is also possible to run multiple forecasts simultaneously.  For example, the little script below can be placed in the FVHOME/fcst directory

<syntaxhighlight lang="Shell" line='line'>
<pre>
#!/bin/csh
set hh = 21
set yyyy = 1776
set mm = 07
foreach dd ( `seq -f %02g  1 6` )
    set this_nymdhh = ${yyyy}${mm}${dd}_${hh}
    touch forecast.${this_nymdhh}z
    sbatch --export=this_nymdhh="${this_nymdhh}" g5fcst.j
  end
end
</pre>
</syntaxhighlight>

and executed at command line. In this example,  seven forecast jobs are submitted to the batch queue for the 0000 UTC analyses from 1-7 July 1776. The user should know that in this mode (i.e., when a date and time is passed at command line to the g5fcst.j script), no automatic archiving of the output from the forecasts will take place; all output will be left under FVHOME/prog. <br>
**CAUTION**: Depending on the level of priority queue these parallel forecasts can overtake the batch system, please be considered to others and run only a handful of these at a time.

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
 
# Generating FSOI from GEOS ADAS

The GMAO implementation of a strategy to generate observation impacts combines the work of [Langland and Baker (2004)](https://www.tandfonline.com/doi/abs/10.3402/tellusa.v56i3.14413) and that of [Tremolet (2008)](https://www.tandfonline.com/doi/abs/10.1111/j.1600-0870.2008.00349.x) through the so-called Forecast-based Sensitivity Observation Impact (FSOI) methodology; see also [Gelaro et al. (2010)](https://journals.ametsoc.org/view/journals/mwre/138/11/2010mwr3393.1.xml) and [Diniz and Todling (2019)](https://rmets.onlinelibrary.wiley.com/doi/full/10.1002/qj.3705).  Without getting into the technical aspects of the procedures, a rough understanding is necessary to know what needs to be available for getting GEOS ADAS producing this information. There are basically two main important components to FSOI beyond the regular model (AGCM) and analysis (GSI) pieces, namely, the adjoint for both these components. The measure of impact brought about by assimilating observations is associated with how sensitive the analysis component (GSI) is to minor changes the observations; changes in the observations induce changes in the analysis (IAU tendencies) and therefore involve sensitivities to the model (forecast) integration. For a variety of reasons (beyond the discussion here), it is the impact of observations on the 24-hour forecasts that are derived in GEOS ADAS (changing the lead time in the forecasts and consequently the lead time of impacts is trivial in GEOS DAS, and has been studied to some extent (e.g., [Prive et al. (2020)](https://rmets.onlinelibrary.wiley.com/doi/full/10.1002/qj.3909), though caution must be exercised in the validity of results beyond 24 hours).  

Whenever talking about the sensitivity of the analysis or the sensitivity of the forecasting model, we are basically talking about the adjoint of the linearized operators corresponding to these entities. Sensitivity to changes in the initial conditions are automatically derived in the forecast step of some of the experiment templates introduced earlier. This is the case for the templates of both the x-experiments and prePP. We saw that in some of these cases, 33-hour and 123-hour forecasts are automatically issued. When the machinery of FSOI is being exercised, the 33-hour forecast is used to generate sensitivities to a 30-hour forecast and the 123-hour forecast is used to generate sensitivities to a 24-hour forecast both associated with the same verification time. The generated sensitivities are automatically placed in the directory named FVHOME/asens and they have names like the following

x0044.fsens_twe.eta.17760703_15z+17760705_00z-17760704_00z.nc4 <br>
x0044.fsens_twe.eta.17760703_21z+17760705_00z-17760704_00z.nc4 <br>

The three date/time tags in the filenames indicate the _initial_date/time+final_fcst_date/time-analysis_date/time_. In reference to the filenames above, they relate to forecasts started six-hours apart from each other, one at 1500 UTC and another at 2100 UTC on 3 July 1776; both forecasts end at 0000 UTC on 5 July 1776 - therefore, the first is a 33-hour forecast, and the second is a 27-hour forecast; both run the adjoint model (backwards in time) to generate 24-hour sensitivities valid at 0000 UTC on 4 July 1776. These two sensitivities are required by the Langland and Baker (2004) formulation to derive a quantitative assessment of the impact on the 24 hour forecast of assimilating observations at 0000 UTC on 4 July 1776. Notice that the control of how these sensitivities are produced in development-type experiments is all within the g5fcst.j jobs. Therefore, the valid time of these sensitivities is the last date/time in the sequence of time tags; 0000 UTC on 4 July 1776 in the example above. Turning the generation of these forecasts sensitivities off is very easily accomplished by renaming the file FVHOME/fcst/initadj.rc.

The final step in deriving observation impacts involves processing the forecast sensitivities through the adjoint of the analysis solver (GSI). This step is not automatically launched by the forecast or ADAS scripts, but is rather left to the user to do by hand (this might change in upcoming releases). The job script that must be submitted for this step to complete is FVHOME/asens/g5asens.j. It is important to notice that _only when a pair of forecast sensitivities is available can this script be submitted_  to the batch queue. A simple "sbatch g5asens.j" is enough to do the job, however, here too caution must be exercised. By default, when submitted this way, this script will continue to submit itself for as long as there are forecast sensitivity files available in the FVHOME/asens directory. A safer way to submit these jobs is by specifying explicitly the valid date/time of the forecast sensitivities to process. For example:

sbatch --export=this_nymdhh="17760704_00" g5asens.j

Just as seen in previous cases for offline forecasts and standalone analyses, here too, these analysis sensitivity jobs can be submitted in parallel. A simple script place in the FVHOME/asens directory

<syntaxhighlight lang="Shell" line='line'>
<pre>
#!/bin/csh
set yyyymm = 177607
set hh = 00
foreach dd (`seq -f %02g 3 5`)
  sbatch --export=this_nymdhh="${yyyymm}${dd}_${hh}" g5asens.j
end
</pre>
</syntaxhighlight>

and executed at command line will do the job -- the case above submits three such jobs simultaneously. **CAUTION**: again must be exercised to not overtake the batch system, especially from users with access to high priority.

### Alternative Verification for FSOI Calculation

    # WARNING: working on this section - 

By default the verification used for FSOI is given by results from the experiment running FSOI, i.e., self verification. Recall that FSOI involves defining an aspect of the forecast to be evaluated. This is typically represented as a quadratic quantity:

J= < e’ C e >, 

with e = xf – xv; xf the vector of forecast fields at given time; and xv the vector of verification fields valid at that same time. By default the file asm.acq under FVHOME/run controls the verification and points to self, that is, assuming user USER runs experiment MYEXP, and output gets stored in the archive, asm.acq looks like:

`/archive/u/USER/MYEXP/ana/Y%y4/M%2/MYEXP.asm.eta.%y4%m2%d2_%h2%n2z.nc4`

Suppose the users wants to, instead, verify against FP (e.g., f5127_fp). All that needs to be done is for the user to:

1. Edit asm.acq so that it looks like:

`/home/dao_ops/f5271_fp/run/.../archive/ana/Y%y4/M%2/f5271_fp.asm.eta.%y4%m2%d2_%h2%n2z.nc4`

and

2. Edit FVHOME/fcst/g5fcst.j and add the following env variable:

setenv VEXPID f5271_fp



Without IAU, the most common (self) verification is given by the analysis, i.e., xv = xa. With IAU, as the discussion earlier described, there are two valid states at the time of the analysis, one being the analysis it self and another being the output of out model integration at the time of the analysis during the 6-hour IAU period. We refer to this as the  assimilated state. This has the advantage of being (partially) initialized (this is the function of IAU), and the longer the lead time of the forecast, the closer the assimilated state is to the analysis.

It is possible to redefine the verification for FSOI purposes following two simple steps: 

1. Edit the file asm.acq in the run directory and replace

`/archive/u/yzhu/x0044_yz/ana/Y%y4/M%2/x0044_yz.asm.eta.%y4%m2%d2_%h2%n2z.nc4`

with

`/discover/nobackup/projects/gmao/dadev/rtodling/archive/x0044/ana/Y%y4/M%m2/x0044.asm.eta.%y4%m2%d2_%h2%n2z.nc4`

Edit fcst/g5fcst.j and add the following env setting:

setenv VEXPID x0044
 
These are it. These are the only two things you need to change. You should not change bkg.acq, satbias.acq, asens.acq … none of these. All these files should still be pointing to your own experiment – not to the control. If you change these files to point to my run (the control) you’ll be running FSOI for the control – and that is not what you want to do.
 
Just FYI, the file ana.acq is similar to asm.acq except that it points to the ana.eta files in place of the asm.eta files.  The point is this: by default, we verify forecasts against the asm fields. This means that the calculation of the FSOI J is done with the verification set to asm: J= < e’ C e >, for e = xf – xv, with xv = asm. We can alternatively, calculate FSOI against the analysis, that is xv = ana; this can be done by adding the following env variable to fcst/g5fcst.j
 
setenv FCSTVERIFY ana
 
You should know that I have done quite a lot of experimentation calculating FSOI w/ verification again ana or asm … the total FSOI does not change in any significant way; and the change in FSOI when we look at different instruments does not change significantly either. As a matter of fact, this is an experiment that I do from time to time, over and again – to make sure that things are qualitatively the same regardless of the verification. The reason the default is asm is simply that this is consistent for how we typically verify forecasts at GMAO.

# Additional Features and Capabilities

## Analysis Increment Sensitivity to Observations

Say, sensitivity on the analysis increment at 20130115_00z is to be calculated:

<pre>
a) touch a file named 
      standalone.20130115_00z+20130115_00z-20130115_00z 
   under the FVHOME/asens directory 
b) as with regular analysis sensitivity runs, this calculation uses 
       gsi_sens.rc.tmpl as driver of adjoint-GSI 
    note: output ODS files will show up under Y2013/M01/D15/H00 with name 
          type imp1_inc 
c) if user wants to apply an initadj-like norm to the increment: 
       copy an existing initadj.rc to $FVHOME/asens/initadj4inc.rc and edit at will 
d) look in fvpsas.rc to properly set reference_eta_filename and 
       verifcation_eta_filename 
   entries. 
e) make sure ana.acq brings in your reference and verification states
</pre>


## Overwriting Satellite Databased with User's Own Changes

## Replaying ADAS to Given Analyses

## Replaying ADAS to Given Aerosol Analyses

## Updating Climatological Background Error Statistics