
|             | x_elab | x_elab | y_elab | y_elab | cv_elab | cv_elab | loocv_elab | loocv_elab |
|-------------|--------|--------|--------|--------|---------|---------|------------|------------|
|             |  orig  | transf |  orig  | transf |   orig  |  transf |    orig    |   transf   |
| analysis    |   xa   |   xta  |   ya   |   yta  |  ya_cv  |  yta_cv |   ya_lcv   |   yta_lcv  |
| background  |   xb   |   xtb  |   yb   |   ytb  |  yb_cv  |  ytb_cv |   yb_lcv   |   ytb_lcv  |
| observation |   xo   |   xto  |   yo   |   yto  |  yo_cv  |  yto_cv |     yo     |     yb     |
| idi         |  xidi  |    -   |  yidi  |    -   | yidi_cv |    -    |  yidi_lcv  |      -     |
| CV-idi      |    -   |    -   |  yidiv |    -   |    -    |    -    |  yidiv_lcv |      -     |
| dimension   |  ngrid |  ngrid |   n0   |   n0   |   ncv   |   ncv   |     n0     |     n0     |

NOTES:
* y_elab does compute also yav and ytav, which are the leave-one-out cross validation analysis. In many ways are similar to ya_lcv, but there is an important difference in case of transformation: yav is the mode of the distribution in the original space (i.e., inverse-transf is the tboxcox); ya_lcv is the mean of the distribution in the original space (i.e., inverse-transf is the tboxcox4pdf);
* xo/xto are gridded observations (each cell is the mean of the observations within);
* ya_cv is the cross-validation analysis;
* yidi_cv is the cross-validation IDI;