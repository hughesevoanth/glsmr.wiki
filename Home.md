# glsmr() work flow

## I. setting the data up.
1. 	define model/working data frame
2. define 'covariates' vector
3. identify outcome outliers and turn into NA
4. identify exposure outliers and turn into NA
5. estimate W-stat for outcome
6. estimate W-stat for exposure
7. rank normal transform the outcome


## II. Observational modeling 
1. full data gam() null model
	- outcome ~ covariates + s(covariates) + exposure
2. full data gam() non-linear model
	- outcome ~ covariates + s(covariates) + s(exposure)
3. test for non-linear association
	- compare step3 to step2 with F-test
4. full data exposure summary statistics
	- exposure N, mean, min, max, sd
5. full data observational ( lm() ) linear model
	- outcome ~ covariates + exposure
6. combine summary stats
	- step4 & step5 summary statistics 
7. stratify data by exposure
8. stratified exposure summary statistics
	- exposure mean, min, max, sd
9. stratified observational linear models
	- outcome ~ covariates + exposure
10. combine summary stats
	- step8 and step9 summary statistics 
11. combine step6 and step10 summary statistics

	
## III. Two stage least squares (MR) modeling

1. estimate instrument free exposure
	- residuals( exposure ~ covariates + instrument )
2. estimate instrument predicted exposure
	- fitted.values( exposure ~ covariates + instrument )
3. full data gam() null model
	- outcome ~ covariates  + s(covariates) + instrument predicted exposure
4. full data gam() non-linear model
	- outcome ~ covariates  + s(covariates) + s(instrument predicted exposure)
5. test for non-linear association
	- compare step4 to step3 with F-test
6. full data exposure summary statistics
	- exposure N, mean, min, max, sd
7. full data instrument on exposure linear model
	- exposure ~ covariates + instrument 
	- extract **Beta_ie**: instrument on exposure effect estimate
8. full data instrument on outcome linear model
	- outcome ~ covariates + instrument 
	- extract **Beta_io**: instrument on outcome effect estimate
9. estimate full data **Beta_iv** via ratio
	- step7 Beta_io / step6 Beta_ie
10. fill data ivreg() model
	- a causal effect estimate  (**Beta_iv**) given the entire data set
11. combine summary stats
	- step10 & step6 summary statistics 
12. stratify data on instrument free exposure
13. stratified exposure summary statistics
	- exposure mean, min, max, sd
14. stratified instrument on exposure linear models
	- exposure ~ covariates + instrument 
	- extract **Beta_ie**: instrument on exposure effect estimate
15. stratified instrument on outcome linear models
	- outcome ~ covariates + instrument 
	- extract **Beta_io**: instrument on exposure effect estimate
16. stratified causal estimates **Beta_iv** via ratios
	- step13 Beta_io / step6 full data Beta_ie
	- step13 Beta_io / step12 stratified data Beta_ie
17. stratified ivreg() modeling
18. combine strata ivreg and exposure summary statistics
