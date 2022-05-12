# plot_glsmr() examples

## I. run glsmr()
R code:

	example = glsmr( wdata = mydata,
	         outcome = mt,
	         exposure = "BMI",
	         instrument = "pruit_BMI_wGRS_info_hwe_filtered",
	         linear_covariates = c("sex"),
	         smooth_covariates =  c("age"),
	         strata = c(10,18.5,25,30,45),
	         rnt_outcome = TRUE,
	         weights_variable = NA,
	         outlier_method = "iqr",
	         outlier_cutoff = 5,
	         messages = FALSE,
	         return_models = TRUE)


## II. Plot v1
This plots:

	1. the relationship between outcome and expsoure with the exposure modeled as both a parametric and a smooth term.
	2. the stratified point estimates for the observational models
	3. the stratified point estimates for the MR models

R code:

	plot = plot_glsmr(example,
  		add_strata_2_curves = FALSE,
  		add_strata_2_points = TRUE,
  		brewer_col = "Set1",
  		old_plot_scheme = FALSE,
    	old_GAM_smooths = FALSE,
    	plot_obs_res_betas = FALSE,
  		pval_thresh = 0.05)
  		
 ![](https://github.com/hughesevoanth/glsmr/blob/main/figures/plot_v1.png)