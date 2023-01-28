
**Local Ensemble Transform Kalman Filter** 

`./bliss.r --date_out 201501010100 --date_out_fmt %Y%m%d%H --config.file etc/bliss_letkf.cfg --iff_fg data/meps_t_hum_pres.nc --iff_obs data/obs_ta.txt --verbose --off_vernc_a vera.nc --off_vernc_b verb.nc --off_grd grd.nc`

**Hybrid Local Ensemble Transform Kalman Filter** 

`./bliss.r --date_out 2017060712 --date_out_fmt %Y%m%d%H --config.file etc/bliss_hyletkf.cfg --iff_fg data/meps.nc --iff_obs data/obs_rr1_gauge_radar.txt --verbose  --off_vernc_a vera.nc --off_vernc_b verb.nc --off_grd grd.nc`

_CV mode_:

`./bliss.r --date_out 2017060712 --date_out_fmt %Y%m%d%H --config.file etc/bliss_hyletkf.cfg --iff_fg data/meps.nc --iff_obs data/obs_rr1_gauge_radar.txt --verbose --off_ver verif.txt --off_ver_fg verif_fg.txt --off_ver_cv verif_cv.txt --off_grd grd.nc --off_stn stn.txt --cv_mode --idiv_instead_of_elev T --prId.cv 3 --off_cvvernc_b cvvernc_b.nc --off_cvvernc_a cvvernc_a.nc`

**OI_twosteptemperature**

`./bliss.r --date_out 2018061206 --date_out_fmt %Y%m%d%H --config.file etc/bliss_tamrr.cfg --iff_obs data/insitu_tamrr.txt --verbose --off_ver verif.txt --off_ver_fg verif_fg.txt --off_ver_cv verif_cv.txt --off_grd grd.nc --off_stn stn.txt`

**oi_multiscale_senorge_prec (wise branch)**

`./bliss.r --config.file etc/bliss_oi_multiscale_senorge_prec.cfg --off_x out.nc`

**oi_twostep_senorge_temperature (wise branch)**

`./bliss.r --config.file etc/bliss_oi_twostep_senorge_temperature.cfg --off_x out.nc`

