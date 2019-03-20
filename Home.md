Wiki under construction valid for the development branch
========================================================

Step-by-step

1. Create master grid
 * rmaster raster (_nx_ x _ny_ cells, for a total of _ng_ points)
 * use mask (iff_mask) to mask out gridpoints. mask is a _ngrid_-vector with the indexes of non-masked gridpoints.
 * xgrid ygrid _ng_-vectors

1. Read rescaling factor (iff_rf): rrf raster; rf _ng_-vector.

1. Read land area fraction (iff_laf): rlaf raster; laf _ng_-vector.

1. Read digital elevation model (iff_dem): rdem raster; dem _ng_-vector.

1. Read first-guess (iff_fg):
   * deterministic. rfg raster; aix vector of indexes to non-NAs gridpoints; xb vector with non-NAs
   * ensemble. rfg raster; aix vector of indexes to non-NAs gridpoints; xb matrix(length(aix),nens), where nens are the number of ensemble members presenting at least one non-NAs

1. Read observations (iff_obs):
   * n0 number of observations used for spatial interpolation (only not NA)
   * n0-vectors: VecX, VecY, VecXorig, VecYorig, VecLat, VecLon, VecZ, VecS, yo, yrf, VecLaf, prId, ydqc.flag, ovarc (observation error variance adjustment coefficients)
   * if precipitation/no-prec threshold defined: ixwet nwet-vector, ixdry ndry-vector
   * If cv_mode then prId.cv stations are reserved for CV. ncv-vectors: VecX_cv, VecY_cv, VecXorig_cv, VecYorig_cv, VecLat_cv, VecLon_cv, VecZ_cv, VecS_cv, yo_cv, yrf_cv. Others: ixwet_cv, ixdry_cv, nwet_cv, ndry_cv
   * If cv_mode_random then select a group of random stations, each of them at a minimum distance of d.cv km from the others in the group. This group has ncv stations (only constraint is d.cv). The cv-data structures are the same as for cv_mode.

1. If mode is "OI_multiscale", then set the OI multi-scale parameters 
   * vecd, vecf, vece _nl_-vectors with the: sequence of length-scales for the iteration; the aggregation factors; the sequence of epsilons

1. If the number of observations is small enough (n0<maxobs_for_matrixInv), then compute matrix of distances

1. Spatial interpolation: mode is "OI_firstguess"
   * x_elab.
   * y_elab.
   * cv_elab.
   * loocv_elab.

1. Spatial interpolation: mode is "OI_multiscale"
   * TODO: adapt to x_elab, y_elab, ...

1. Spatial interpolation: mode is "OI_twosteptemperature"
   * TODO: adapt to x_elab, y_elab, ...

1. Spatial interpolation: mode is "hyletkf"
   * TODO: adapt to x_elab, y_elab, ...

1. Spatial interpolation: mode is "letkf"
   * TODO: adapt to x_elab, y_elab, ...




