rules for output filenames:

* off_mode_type_aux

   * off = output full file name 
   * mode = x (x_elab), y (y_elab), cv (cv_elab), lcv (loocv_elab)
   * type = table (txt), verif (nc)
   * aux = used only for verif files. a (analysis vs obs), av (cv-analysis vs obs), b (background vs obs)


| mode       | files                                                                                                                          |
|------------|--------------------------------------------------------------------------------------------------------------------------------|
| x_elab     | off_x                                                                                                                          |
| y_elab     | off_y_table, off_yt_table,  off_y_verif_a, off_yt_verif_a,  off_y_verif_av, off_yt_verif_av,  off_y_verif_b, off_yt_verif_b |
| cv_elab    | off_cv_table, off_cvt_table,  off_cv_verif_a, off_cvt_verif_a,  off_cv_verif_b, off_cvt_verif_b                                |
| loocv_elab | off_lcv_table, off_lcvt_table,  off_lcv_verif_a, off_lcvt_verif_a,  off_lcv_verif_b, off_lcvt_verif_b                          |