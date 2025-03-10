0. Getting GEOSadas and compiling: <br>
  `0a) clone GEOSadas from this repo (see clone box)` <br>
  `0b) cd GEOSadas ` <br>
  `    ./parallel_build.csh` <br>
   If user wants to compile something by hand (typically after the steps above), just do: <br>
   `0A) source GEOSadas/install/bin/g5_modules` <br>
   `0B) cd GEOSadas/build/src/somewhere` <br>
   `0C) make -j4` <br>
   in the case above, the executables created are not installed (not copied to install/bin), but remain instead under build/bin until a full install is done using the parallel_build script. <br>

1. **Failed compilation in CRTM: temporary remedy:**

`./parallel_build.csh -tmpdir /tmp`

2. **Getting GMAOpy capability:**
 
Setting up env: <br>
 `setenv MODULEPATH /home/dao_ops/gmao_packages/modules:$MODULEPATH ` <br>
 `module load gpy/sles12-v1.0.0 ` <br>
 `setenv SEMPERPY_CONFIG /home/dao_ops/gmao_packages/o2h/o2h/config `


3. **Viewing scorecard: replace control and experiment names as well as applicable dates in line below, and paste it in web browser command line**

`https://dphttpdev01.nccs.nasa.gov/data-services/scorecard/v1/?exp=x0044.21z&cntrl=x0043.21z&bdate=20191122&edate=20191219`

alternatively, at command line: <br>
`source /discover/nobackup/cwayman/scorecard/modules` <br>
`python views.py --exp x0044.21z --cntrl  x0043.21z --bdate 20191122 --edate 20191219 `


4. **GAAS analysis efficient run.**

When a particular QOS is used to run the jobs in the DAS this should serve as a warning that the job associated with GAAS must adjusted by hand to accommodate the particular QOS used by the user.  Edit file:

`EXPID/run/gaas/ana_aod.j.tmpl`

and adjust the SLURM/PBS options as needed.

5. **Getting monthly plots to run on priority queue.**

If you have access to a priority queue and want the monthly plots to run off that queue, you need to edit the file

`EXPID/run/monthly_plots/plot/gcm_plot.tmpl`

and add the SLURM QOS and other parameters related to your priority queue access.


6. **Producing energy fields from error fields**

`dyndiff.x -g5 -txt mynorm.txt -ene_scale -rc initadj.rc fcst.nc4 verif.nc4`
 
initadj.rc is typically found in the fcst directory of x-like experiments.
 
The above will produce a text file in the format of Jnormf.txt (produced in the DAS when running fsens); for example:

`Date: 20210105 Time: 000000 Norm type: twe `<br>
`sum, u, v, t, ps, q` <br>
`      4.987192259405      1.832882427525      1.829440192886      0.635617107003      0.015451936209      0.673800595781` <br>
 
 
The execution of dyndiff (w/ the opts above) will also produce an nc4 file named enepert.nc4 (this name is wired – sorry) which holds the energy partition in different terms: kinetic, moist-static, etc …
 
If, for example, you open the file in grads, choose (say) txe and do
 
`define aa = sum(twe,z=1,z=72)` <br>
`d asum(aa,g)` <br>
 
you will get the first number in the text file (in the case above, 4.9871…); in my case the energy norm is twe; you can get txe (w/o moist component) from the text file by subtracting total from last term in the numbers line; in grads you can do the calculation above using the txe field instead … an so, you can reproduce in grads all the terms in the text file.
 
Notice also that in the typical way of running this – meaning something equivalent to what we do in fsens – the input files   fcst.nc4 and verif.nc4  in the command line above, correspond to prog.eta and asm.eta files.
 
Futhermore, notice also that dyndiff expects the two input files to be at the same resolution; prog.eta and asm.eta are at the same resolution for the x-exps.
 
Also know that, if you are going to compare what you get from the command above with what you see come out from the x-exps (Jnorm) you need to remember that because the analysis runs at a reduced resolution, the files prog.eta and asm.eta are converted to a consistent resolution w/ that of GSI (in x-exps: 576x361). To do the proper comparison you’d need to run dyn2dyn in both prog.eta and asm.eta (as done online), e.g.,
 
`dyn2dyn.x -g5 -res d -o dresfile.nc4 input.nc4`
 
The change in resolution also implies a change in the value of total energy.
 
7.** Overriding default Background Error Covariance**


See: https://github.com/GEOS-ESM/GEOSadas/wiki/G.-Updating-Climatological-Background-Error-Statistics

8. **Posting experiment results**

* Log into train (or polar) <br>
* Create a tunnel(*) to CVS <br>
* Go to the model web server location: <br>
* If train, web server location is:  /gmao/intranet/research/modeling/agcm/geos5 <br>
* If polar, web server location is:  /www/html/intranet/research/modeling/agcm/geos5 <br>
* Enter the command:  ./makexp  <br>
* and answer the questions related to your experiment <br>

Back on discover, go to the directory containing your plots. <br>
Issue the command from your build:   
<code> …src/GMAO_Shared/GEOS_Util/plots/moveplot  -expid EXPID  -year Yyyyy </code> <br>
where EXPID and Yyyyy are the ID and year of your experiment <br>

(*) For how to open a tunnel look here: [posting experiments](https://geos5.org/wiki/index.php?title=Setting_up_to_create_an_experiment_page_on_GMAO_Intranet)


9. **GMAO Python Tutorial**

git clone https://git.mysmce.com/astg/training/py_materials.git
````

10. **Bypassing assimilation of AOD analysis in GEOS-GCM**

It might be of interest to run experiments when the AOD analysis (GAAS) is performed, but its results are not passed back to GEOS-GCM. The simplest way to do so is to simply edit the and_aod.j.tmpl file in the run/gaas directory of a DAS experiment and add the following lines toward the end of the script:

  cd $FVWORK

  foreach fn ( `ls *aod_*.sfc*nc4`)

    set sfx  = `echo $fn | cut -d. -f3-`

    set this  = `echo $fn | cut -d. -f2`

    set mycaps =  `echo "$this" | tr '[:lower:]' '[:upper:]'`

    mv $fn $EXPID.$mycaps.$sfx

    echo "ATTETION **** ATTENTION **** ATTENTION"

    echo " bypassing AOD analysis "

  end

These lines should be added right before the script removes the GAASFAIL file. **CAUTION**: the code above is missing a couple of quote signs that conversion to markdown is not doing correctly. 

Additionally, all references to aod_f, aod_d, aod_a, and aod_k in the mstorage.arc and silo.arc files in the run directory should be capitalized to AOD_F, AOD_D, AOD_A and AND_K ... that is, the aid-related input and output files will be stored in the chem directory in the archive and serve as diagnostics for various purposes.