Despite the title of this section there are actually two fully implemented observation databases within GEOS ADAS:  the satellite radiance database; and the ozone observations database. There is also a prototype database that aims at allowing for controlling the inflow of conventional observations in ADAS.  The objective of these databases is to allow for detailed specification of the use of various instruments from various observing platforms over the course of the years covering the 40 years of MERRA-2 to the present.

Typical experiments with ADAS rarely fuss with the default settings of these database, but sporadically the choice of instruments and channels get revised mainly because GSI becomes enabled to handled such choices better than in earlier versions. For example, the relatively recent implementation of a methodology to account for inter-channel correlations in satellite radiances has allowed GMAO to revisit the choice of channels assimilated from the CrIS instrument on SNPP and NOAA-20 satellites. While experimenting with modified sets of channels the user should make a local copy of the corresponding database, edit it at will, and experiment with the new choices without affecting the default and any ongoing experiments expecting to use the default settings. Another example of when to have a user-specific version of specific databases applies to handling near-real-time changes to the database due to temporary (or permanent) failure of specific channels on specific platforms, or sometimes a whole platform outage. This latter example applies to the GMAO Forward Processing system and for how this system should implement a flexible database control set for its needs.

Before providing the information for how to handle a user-specific copy of the database it is important to know where to find the default version of these databases within a particular build of ADAS. In the CVS builds these database are mounted under:

`FULLPATH/Linux/etc`

in the Git build they are found under:

`FULLPATH/GEOSadas/install/etc`

The available databases are:

(i) gmao_convinfo.db  -- prototype database handling the conventional observing system (not used at the moment) <br>
(ii) gmao_satinfo.db  -- satellite radiance observations <br>
(iii) gmao_ozinfo.db  -- satellite ozone observations <br>
(iv) gmao_pcscaling.db -- scaling of satellite radiance bias correction (very recently introduced in ADAS) 
 
As mentioned above the two main databases are (ii) and (iii). The names above are subdirectories of the build etc directory. 
