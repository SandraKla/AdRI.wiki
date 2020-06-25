## GAMLSS

Generalized additive models for location, scale and shape (GAMLSS) are uni-variate distributional regression models, where all the parameters of the assumed distribution for the response can be modeled as additive functions of the explanatory variables. The GAMLSS models can be created with various distributions and different additive terms for smoothing. They are parametric, in that they require a parametric distribution assumption for the response variable, and “semi” in the sense that the modelling of the parameters of the distribution, as functions of explanatory variables, may involve using non-parametric smoothing functions. For this the function gamlss() creates different functions, g stands for link-functions and h for the smooth methods (non-parametric). The centiles are calculated with the family distribution and their dependent quantil function.

```bash
g1 (µ) = h1 (µ) 
g2 (σ) = h2 (σ) 
g3 (ν) = h3 (ν) 
g4 (τ) = h4 (τ) 
```

The package `gamlss` is used for the age-dependent reference intervals, where six different additive terms are used to model the GAMLSS models:

* P-Splines
* Cubic Splines
* Polynomial (Degree 3 and 4)
* Neural Network
* Decision Tree

## Algorithm
* Rigby and Stasinopoulos algorithm (`RS`)
* Cole and Green algorithm (`CG`)

## Distributions
* Normal distribution (`NO`) 
* Log-Normal distribution (`LOGNO`)
* Box-Cole Green Distrubtion (`BCCG`)
* Box-Cole Green Exp. Distrubtion (`BCPE`)
* Box-Cole Green _t_-Distribution (`BCT`) 

* Calculated Distribution from the [LMS](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/LMS): 
  * Box-Cole Green Distrubtion - orginal (`BCCGo`)
  * Box-Cole Green Exp. Distrubtion - orginal (`BCPEo`) 
  * Box-Cole Green _t_-Distribution - orginal (`BCTo`)

## Comparison (GAMLSS and LMS)

* Visual evaluation
* Statistic Plots: QQ-Plot, Wormplots and other plot for the analysis
* Akaike Information Criterium (AIC)
* Bayesian Information Criterium (BIC)/Schwatz Bayesian Criterion (SBC)
* Generalized Infromation Criterium (GAIC)
* Pseudo R-Squared (R^2)

## Prediction (GAMLSS and LMS)
The GAMLSS model can predict new reference values for LMS models and GAMLSS models, for this a Text-Output is aviable.

##  Agegroups with the predicted models
The predicted GAMLSS models can be used to make diskrete models, the deviation of the Reference Intervals is calculated and splitted with a given threshold. This agegroups are used to calculate the mean of the percentiles, to make it easy to save the reference intervals.

## Residuals 

After fitted the GAMLSS models, the residuals to that model can be calculated and can be removed to delete possible outliers from the data (This must not be equal to the real outliers of the dataset!). With this cleaned data new models can be fitted. The residuals bigger than the given threshold or smaller than the negative threshold are deleted.
