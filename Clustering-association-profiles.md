# observational profile clustering

## I. perform the observational parametric and smooth GAM modeling
First we will run three different models with GAM

	1. a fully parametric model: "gam_lm"
		> gam_lm = gam(outcome ~ cov1 + cov2 + exposure)
	2. a null GAM where only the desired covariates are modeled as a smooth: "gam0"
		> gam_lm = gam(outcome ~ cov1 + s(cov2) + exposure)
	3. out desired full GAM, where the exposure is modeled as a smooth: "gam"
		> gam_lm = gam(outcome ~ cov1 + s(cov2) + s(exposure))

R code to iterate over numerous outcome traits:

	Obs_Stats = t( sapply(vector_of_outcome_column_names, function(trait){
	  obs_modeling( wdata = mydata,
	                outcome = trait,
	                exposure = "BMI",
	                linear_covariates = c("sex"),
	                smooth_covariates = c("age"),
	                rnt_outcome = TRUE,
	                weights_variable = NA,
	                outlier_method = "iqr",
	                outlier_cutoff = 5,
	                messages = FALSE)
	}) )

	## define as data frame
	Obs_Stats = data.frame(Obs_Stats)

	## make sure everything is numeric
	for(i in 1:ncol(Obs_Stats)){ Obs_Stats[,i] = as.numeric(Obs_Stats[,i])  } 

### correct the likelihood ratio test p-values
When the log-likelihoods are near equivalent the returned p-value is 0. This is not what we want here. So we will modify this outcome by filtering a the Chi-square statistics value. Those with a Chisq statistic than 1, will have their p-value changes to a value of 1.   

	## gam -v- gam_lm
	newP = ifelse(Obs_Stats$lrt_lmVgam0_ChisqStat < 1 & 
					Obs_Stats$lrt_lmVgam0_P < 0.05, 1, Obs_Stats$lrt_lmVgam0_P)
	Obs_Stats$CORRECTED_lrt_lmVgam0_P = newP


	## gam -v- gam0
	newP = ifelse(Obs_Stats$lrt_gam0Vgam_ChisqStat < 1 & 
					Obs_Stats$lrt_gam0Vgam_P < 0.05, 1, Obs_Stats$lrt_gam0Vgam_P)
	Obs_Stats$CORRECTED_lrt_gam0Vgam_P = newP

	
### count the number of parametric and smooth associations 

	## Data reduced BF correction N value
	BF_n = 73
	
	## How many metabolites have a parametric association with the exposure?
	## - linear model exposure on outcome p-value
	sum(Obs_Stats$gam_lm_exposure_P < 0.05/BF_n)
	
	## How many metabolites are better modeled by covariate smooths ?
	## - LRT comparing linear model to NULL GAM with covariate smooth.
	sum(Obs_Stats$lrt_lmVgam0_P < 0.05/BF_n)
	
	## How many metabolites are better modeled by an exposure smooth ?
	## - LRT comparing NULL GAM (covariate smooth) to GAM (covariate AND exposure smooth)
	sum(Obs_Stats$lrt_gam0Vgam_P < 0.05/BF_n)
	
### identify those outcomes that are parametrically associated with the exposure

	> linear_outcome = rownames( Obs_Stats %>% filter(Obs_Stats$gam_lm_exposure_P < 0.05/BF_n ) )

### identify those outcomes that better modeled with a exposure smooth

	## identified by the LRT
	> non_linear_outcomes = rownames( Obs_Stats %>% filter(CORRECTED_lrt_gam0Vgam_P < 0.05/BF_n) )

	## OR identified via the F-test
	> non_linear_outcomes = rownames( Obs_Stats %>% filter(Ftest_gam0Vgam_P < 0.05/BF_n) )
	
### pull the parametric and smooth associated outcomes together

	> outcome_ids = unique( c(linear_only_outcome, non_linear_only_outcome) )
	
### identify those outcomes that appear to ONLY be associated with a non-linear modeled exposure

	> non_linear_only_outcomes = non_linear_outcomes[!non_linear_outcomes %in% linear_outcomes]
	
## II. Derive the GAM predicted values with gam_predict()

Iterate over all the outcomes you want to carry forward into the k-means clustering analysis. The gam_predict() function will re-fit the desired model and extract N ("prediction_n") number of prediction values across the range of your exposure values. 

	my_predictions = t( sapply(non_linear_outcomes, function(trait){
	  gam_predict( wdata = mydata,
	               outcome = trait,
	               exposure = "BMI",
	               linear_covariates = "sex",
	               smooth_covariates = "age",
	               rnt_outcome = TRUE,
	               return_prediction_only = TRUE,
	               prediction_n = 25,
	               outlier_cutoff = 5,
	               outlier_method = "iqr",
	               new_pred_data_frame = NA,
	               messages = FALSE )
	}) )
	
	########################################
	## Turn into a data frame and make sure 
	## is numeric
	########################################
	my_predictions = as.data.frame(my_predictions)
	for(i in 1:ncol(my_predictions)){ my_predictions[,i] = as.numeric(my_predictions[,i]) }
	
### We then need to extract the modeled exposure (x-axis) values for out predictions.

So we will run the function above again, but for a single outcome (it does not matter which). 

#### **This time we will set the parameter "return_prediction_only" to FALSE.** 


	model_values = gam_predict( wdata = mydata,
               outcome = metids[1],
               exposure = "BMI",
               linear_covariates = "sex",
               smooth_covariates = "age",
               rnt_outcome = TRUE,
               return_prediction_only = FALSE,
               prediction_n = 25,
               outlier_cutoff = 5,
               outlier_method = "iqr",
               new_pred_data_frame = NA,
               messages = FALSE)
	
	## modify the column names of our data frame "my_predictions" to denote our exposure values
	colnames(my_predictions) = paste0("BMI_", round(model_values[, "BMI"], d = 2) )
	
	## define a vector of the exposure values
	exposure_values = model_values[, "BMI"]

## III. perform the k-means clustering

We will request k-means for a k of 2 to 20, by setting the parameter "k_count" to 20.

And we will request that the predicted outcome data to be both centered (exposure mean (y-axis) normalized), and scaled (range of predicted values or the slope to be normalized) by setting the parameters "center" and "scale" to TRUE.

The choice of centering and scalling is important. 

	myclusters = cluster_profiles( wdata = my_predictions[w,],
                  center = TRUE,
                  scale = TRUE,
                  k_count = 20 )
         
cluster_profiles() returns a list object that includes 
	
	1. k: a list of all 19 k-means results
	2. plots: a ggplot object summarizing the average silhouette width and within cluster sum of squares of each k.
	3. predictions: the data frame of predicted values passed to the cluster_profiles() function.
 
### veiw the performance of the clustering by printing the summary plots to screen

	myclusters$plots
	
![](https://github.com/hughesevoanth/glsmr/blob/main/figures/silhouette_elbow.png)

The average silhouette widths would suggest that a k of 3 the data best. But combined with the Scree like plot using the within cluster sum of squares perhaps the k of 6 is of interest as well. 


## IV. plot the cluster profiles

To see the k-means profiles for a k of 3 (3 clusters) we will set the function plot_cluster_profiles() parameter "k" to 2, as it is the second k-means data set in our object "cluster_data".

### k of 3

	plot_cluster_profiles( cluster_data = myclusters, 
                       		k = 2,  
	                       exposure_values = exposure_values,
	                       exposure_name = "BMI")

- The header of each cluster include the number of "n" outcome traits included in that cluster. 
- The grey vertical bars are the 95% CI of all outcome values at that exposure value in that cluster.
- 
![](https://github.com/hughesevoanth/glsmr/blob/main/figures/k3_kmean_plot.png)

### k of 6

	plot_cluster_profiles( cluster_data = myclusters, 
                       		k = 5,  
	                       exposure_values = exposure_values,
	                       exposure_name = "BMI",
	                       col_count = 6 )

![](https://github.com/hughesevoanth/glsmr/blob/main/figures/k6_kmean_plot.png)

### plot k2 -> k6
	
	## make a list of plot figures
	profile_plots = lapply(1:5, function(k){
	  plot_cluster_profiles( cluster_data = myclusters, 
	                       k = k,  
	                       exposure_values = model_values[, "BMI"],
	                       exposure_name = "BMI", 
	                       col_count = k+1 )
	})
	
	## use patcwork to plot all together
	library(patchwork)
	layout <- "
	AA####
	BBB###
	CCCC##
	DDDDD#
	EEEEEE
	"
	profile_plots[[1]] + profile_plots[[2]] + profile_plots[[3]] + 
	  profile_plots[[4]] + profile_plots[[5]] +
	  plot_layout(design = layout)
	  
![](https://github.com/hughesevoanth/glsmr/blob/main/figures/k2_to_k6_kmean_plot.png)