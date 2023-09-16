This lists tags, relevant experiments and other related to GEOS-IT.

### What to know

1. To run GEOS-IT please edit - with caution - `geos_it.input` and use `runjob` to setup experiment. The goes_it.input file can be found under GEOSadas/src/Applications/GEOSdas_App/testsuites

In doing so, the following can be fussed with, but nothing else:

a. <b> Experiment name: </b> you can change this name globally in the input file, and if you do so, you much change the file name itself with a corresponding name, e.g., myexp.input

b. <b> Remote account to intranet: </b> an answer can be give to the alternative default dao_ops@train

c. <b> FVHOME> </b> You can replace the default path to the experiment home directory to whatever is appropriate

d. <b>  FVICS: </b> You should provide the name of a tar-ball holding the initial conditions for the run. The tar balll should be placed in an arbitrary location that ultimately ends in, /somelocation/XXXX/rs/Yyyyy/Mmm/somename.rst.yyyymmdd_hhz.nc4 -- where yyyy mm hh dd and hh are actual filled in date/time.

e. <b> Job nickname: </b> you can put and reasonable name for what will become the job main script (the *.j file)

f. <b> Select group: </b>  Fill in answer as appropriate.

g. <b> Ending year-month-day: </b> User should be able to adjust end date of experiment as desired.

2. When editing the input file, leave all defaults as they are. 

3. Before running the runjob script with your newly edited file remember to tell the setup where you will be archiving the data if not in the actual discover main archive system, that is, do: 
    <b> ` setenv ARCHIVE /my/special/location/archive ` </b>
the experiment will be stored in the location above under $ARCHIVE/expid  - where expid is the user experiment name.

<b> You should not need to change anything else. </b>

4. To run runjob simply do: <b>
    <span style="color:red"> /full/path/GEOSadas/install/bin/runjob -l ./yourexpid.input </span> </b>
    assuming the file is in the local directory.

5. Recall that, after the run has been setup (step 4 above), the user should edit the following files: <p>
    5a. main job script <p>
    5b. run/gaas/ana_aod.j.tmpl <p>
    5c. run/monthly_plots/plot/gcm_plot.tmpl <p>
and adjust the batch queue priority settings, e.g., specifying partition and qos.



### Key GEOS-IT (C180/3DVar) Upgrades and Related X-Experiments
 Tag/Version             | date        | X-Exp Baseline  | General Remarks  | Issues | 
 :---:                   | :---:       | :---:           | :---             | :--- | 
 rt-GEOSadas-5_27_1_p4i1 | 01 Jun 2021 |  x0044          | ---              |  --- | 
 rt-GEOSadas-5_27_1_p4i2 | 11 Jun 2021 |  d5271_it_sample | ---             | --- | 
 GEOSadas-5.29.3         | 16 Nov 2021 |  x0045a         | ---              | --- | 
 GEOSadas-5.29.4         | 5 Apr 2022  |  x0046a         | Also FP          | --- | 
 GEOSadas-5.29.4-p1      | 13 May 2022 |  x0046a         | [additions](#rep1)  | https://github.com/GEOS-ESM/GEOSadas/issues/180
 GEOSadas-5.29.4-p3      | Sep 2022    |  x0046d         | Use for actual GEOS-IT  | scientifically identical to [GEOSadas-5.29.5-p2](https://github.com/GEOS-ESM/GEOSadas/releases/tag/GEOSadas-5.30.2)



#rep1 - Additions to Baseline 5.29.4
 Repo                    | Original                | Dev-Branch                           | Tag
 :---                    |  :---                   | :---:                                | :--- | 
 GEOSadas                | GEOSadas-5_29_4         | feature/aelakkra/r21c_geosit_updates |  GEOSadas-5.29.1-p1
 GMAO_Shared             | rt1_4_10_stoch_grid_fix | feature/aelakkra/r21c_geosit_updates |  rt1_4_10_geosit
 GEOSana_GridComp        | v1.5.4.1                | feature/aelakkra/r21c_geosit_updates |  v1.5.4.2
 GEOSgcm_GridComp        | rt1_12_4_tskinice       | feature/aelakkra/r21c_geosit_updates |  rt1_12_4_geosit
 GEOSchem_GridComp       | rt1.6.2                 | feature/aelakkra/r21c_geosit_updates |  rt1.6.2_geosit
 GOCART                  | rt1.0.1_CEDS            | feature/aelakkra/r21c_geosit_updates |  rt1.0.1_geosit
 GEOSgcm_App             | rt1.5.6_geosit_hist1    | never mind                           |  rt1.5.6_geosit_hist2



### Actual GEOS-IT runs and location of various diagnostics
 General Info            | Stream 1    | Stream 2  | Stream 3  | Issues |  Version | 
 :---:                   | :---:       | :---:           | :---             | :--- | :--- |
 ExpID                   | d5294_geosit_jan98 |  d5294_geosit_jan08    | d5294_geosit_jan18        |  --- | [v5.29.4.4](https://github.com/GEOS-ESM/GEOSadas/releases/tag/v5.29.4.4)
 Monthly Means | [Fields](https://gmao.gsfc.nasa.gov/intranet/research/modeling/agcm/geos5/d5294_geosit_jan98/) | [Fields](https://gmao.gsfc.nasa.gov/intranet/research/modeling/agcm/geos5/d5294_geosit_jan08/) | [Fields](https://gmao.gsfc.nasa.gov/intranet/research/modeling/agcm/geos5/d5294_geosit_jan18/) | --- | --- | 
 Obs System             | [Obs](https://gmao.gsfc.nasa.gov/intranet/science/gms/d5294_geosit_jan98/TERRA_html/obs2html) | [Obs](https://gmao.gsfc.nasa.gov/intranet/science/gms/d5294_geosit_jan08/TERRA_html/obs2html) | [Obs](https://gmao.gsfc.nasa.gov/intranet/science/gms/d5294_geosit_jan18/TERRA_html/obs2html) | --- | --- |
 