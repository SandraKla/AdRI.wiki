# GAMLSS

Generalized additive models for location, scale and shape (GAMLSS) are distributional regression models, where all the parameters of the assumed distribution for the response can be modeled as additive functions of the explanatory variables. The GAMLSS models can be created with various distributions and different additive terms for smoothing. They are parametric, in that they require a parametric distribution assumption for the response variable, and “semi” in the sense that the modelling of the parameters involve non-parametric smoothing functions. The package [gamlss](https://www.gamlss.com) is used for the Age-dependent Reference Intervals, where six different additive terms are used:

1. P-Splines
2. Cubic Splines
3. Polynomial (Degree 3)
4. Polynomial (Degree 4)
5. Neural Network
6. Decision Tree

After fitting the GAMLSS models, the residuals can be calculated and can be removed to delete possible outliers from the data (**WARNING!** This must not be equal to the real outliers of the dataset!). The residuals bigger than the given threshold or smaller than the negative threshold are deleted. With this cleaned data new models can be fitted and the data can be downloaded. 

### Algorithm
* Rigby and Stasinopoulos algorithm (`RS`)
* Cole and Green algorithm (`CG`)

### Distributions
* Normal distribution (`NO`) 
* Log-Normal distribution (`LOGNO`)
* Box-Cole Green Distrubtion (`BCCG`)
* Box-Cole Green Exp. Distrubtion (`BCPE`)
* Box-Cole Green _t_-Distribution (`BCT`) 

# LMS

The semi-parametric LMS method was developed by Cole and Green in 1992 for fitting the age to a response variable in order to create centile curves. These are commonly used to calculate percentile curves for various growth parameters in children such as by World Health Organization (WHO) Multicentre Growth Reference Study (MGRS) Group and growth reference curves for children and adolescents.

The form of the LMS method is `Y ∼ D(µ, σ, ν, τ) ` with the distribution parameters µ = mean (**M**), σ = standard deviation (**S**), ν = skewness (**L**), τ = kurtosis (**P** or **T**). 

For this the function `lms()` is used. The LMS will automatic find the best fit for this three distributions and is smooth with the help of P-Splines: 

  * Box-Cole Green Distrubtion - orginal (`BCCGo`) -> **LMS**
  * Box-Cole Green Exp. Distrubtion - orginal (`BCPEo`) -> LMS**P**
  * Box-Cole Green _t_-Distribution - orginal (`BCTo`) -> LMS**T**

# Comparison

* Visual evaluation
* Statistic Plots: QQ-Plot, Wormplots and other plot for the analysis
* Akaike Information Criterium (AIC)
* Bayesian Information Criterium (BIC) / Schwatz Bayesian Criterion (SBC)
* Generalized Infromation Criterium (GAIC)
* Pseudo R-Squared (R<sup>2</sup>)

# Prediction
The GAMLSS model can predict new reference values for LMS models and GAMLSS models.
The predicted GAMLSS models can be used to make discrete models, the deviation of the upper/lower Reference Intervals is calculated and splitted with a given threshold. This agegroups are used to calculate the mean of the percentiles, to make it easy to save the reference intervals in the laboratory systems.