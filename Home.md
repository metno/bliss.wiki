Step-by-step

1. Create master grid
 * rmaster raster (_nx_ x _ny_ cells, for a total of _ng_ points)
 * use mask (iff_mask) to mask out gridpoints. mask is a _ngrid_-vector with the indexes of non-masked gridpoints.
 * xgrid ygrid _ng_-vectors

2. Read rescaling factor (iff_rf): rrf raster; rf _ng_-vector.

3. Read land area fraction (iff_laf): rlaf raster; laf _ng_-vector.

4. Read digital elevation model (iff_dem): rdem raster; dem _ng_-vector.

5. Read first-guess (iff_fg):
 * deterministic. rfg raster; aix vector of indexes to non-NAs gridpoints; xb vector with non-NAs
 * ensemble. rfg raster; aix vector of indexes to non-NAs gridpoints; xb matrix(length(aix),nens), where nens are the number of ensemble members presenting at least one non-NAs

6. Read observations (iff_obs):
 * n0 number of observations used for spatial interpolation
 * n0-vectors: VecX, VecY, VecXorig, VecYorig, VecLat, VecLon, VecZ, VecS, yo, yrf, VecLaf, prId, ydqc.flag, ovarc (observation error variance adjustment coefficients)
 * if precipitation/no-prec threshold defined: ixwet nwet-vector, ixdry ndry-vector

7. If mode is "OI_multiscale", then set the OI multi-scale parameters 
 * vecd, vecf, vece _nl_-vectors with the: sequence of length-scales for the iteration; the aggregation factors; the sequence of epsilons





