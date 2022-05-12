# plot_glsmr() examples

## I. run glsmr()
R code:

	example = glsmr( wdata = mydata,
	         outcome = mt,
	         exposure = "BMI",
	         instrument = "grs",
	         linear_covariates = c("sex"),
	         smooth_covariates =  c("age"),
	         strata = c(10,18.5,25,30,45),
	         rnt_outcome = TRUE,
	         weights_variable = NA,
	         outlier_method = "iqr",
	         outlier_cutoff = 5,
	         messages = FALSE,
	         return_models = TRUE)


## II. plot version 1
This plots:

	1. the GAM predicted relationship between outcome and expsoure with the exposure modeled as both a parametric and a smooth term.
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
 
## III. plot version 2
Alternatively if you set the parameter "plot_obs_res_betas" to TRUE you will have the exposure on outcome **observatoinal** effect estimates that are derived from using the residuals of a GAM covariate only model plotted. This GAM can include covariate smooths. Such that you model may look like:

	> mymod = gam(outcome ~ cov1 + s(cov2) + s(cov2))

The effect estimates for each strata are then derived from the residuals of the model above. This is contrast to plot version 1 above where all of the covariates are modeled as parametric terms.

R code:
	
	plot2 = plot_glsmr(example,
	  	add_strata_2_curves = FALSE,
	  	add_strata_2_points = TRUE,
	  	brewer_col = "Set1",
	  	old_plot_scheme = FALSE,
	  	old_GAM_smooths = FALSE,
	  	plot_obs_res_betas = TRUE,
	  	pval_thresh = 0.01)

![](https://github.com/hughesevoanth/glsmr/blob/main/figures/plot_v2.png)
NOTE: This might be a poor example as the observational effect estimates (middle plot) do not appear different, but they are.

## IV. plot version 3
Finally you can plot both the observational and MR linear and GAM models by setting the parameter "old_plot_scheme" to TRUE. 

In addition by setting the parameter "old_GAM_smooths" to TRUE you can also plot the parametric (linear) and GAM smooth (non-linear) curves as modeled by ggplot without accounting for the other variables in the model. I.E. these are NOT the relationships predicted by the model defined by the user, just the binary relationship between outcome on exposure. 

R code: 
	
	plot3 = plot_glsmr(example,
	  	add_strata_2_curves = FALSE,
	  	add_strata_2_points = TRUE,
	  	brewer_col = "Set1",
	  	old_plot_scheme = TRUE,
	  	old_GAM_smooths = TRUE,
	  	plot_obs_res_betas = FALSE,
	  	pval_thresh = 0.01)


![](https://github.com/hughesevoanth/glsmr/blob/main/figures/plot_v3.png)