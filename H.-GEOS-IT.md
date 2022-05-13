This lists tags, relevant experiments and other related to GEOS-IT.

### What to know

1. To run GEOS-IT please edit at will - with caution - `geos_it.input` and use `runjob` to setup experiment.


### Key GEOS-IT (C180/3DVar) Upgrades and Related X-Experiments
 Tag/Version             | date        | X-Exp Baseline  | General Remarks  | Issues | 
 :---:                   | :---:       | :---:           | :---             | :--- | 
 rt-GEOSadas-5_27_1_p4i1 | 01 Jun 2021 |  x0044          | ---              |  --- | 
 rt-GEOSadas-5_27_1_p4i2 | 11 Jun 2021 |  d5271_it_sample | ---             | --- | 
 GEOSadas-5.29.3         | 16 Nov 2021 |  x0045a         | ---              | --- | 
 GEOSadas-5.29.4         | 5 Apr 2022  |  x0046a         | Also FP          | --- | 
 GEOSadas-5.29.4-p1      | 13 May 2022 |  x0046a         | [additions](#rep1)  | https://github.com/GEOS-ESM/GEOSadas/issues/180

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