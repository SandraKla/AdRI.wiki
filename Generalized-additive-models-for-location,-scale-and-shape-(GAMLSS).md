# GAMLSS

Generalized additive models for location, scale and shape (GAMLSS) are distributional regression models, where all the parameters of the assumed distribution for the response can be modeled as additive functions of the explanatory variables. The GAMLSS models can be created with various distributions and different additive terms for smoothing. They are parametric, in that they require a parametric distribution assumption for the response variable, and semiparametric in the sense that the modelling of the parameters involve non-parametric smoothing functions. (_Stasinopoulos, Dm & Rigby, Robert. (2007). Generalized additive models for Location Scale and Shape (GAMLSS) in R. Journal of Statistical Software. 23. 10.18637/jss.v023.i07._) The models create different functions, g stands for link-functions and h for the smooth methods for each parameter (µ = mean, σ = standard deviation, ν = skewness, τ = kurtosis): <br/><br/>

`g1(µ) = h1(µ)`
`g2(σ) = h2(σ)`
`g3(ν) = h3(ν)`
`g4(τ) = h4(τ)`

Two algortithms can be used: The Rigby & Stasinopoulos algorithm (`RS`) and the Cole & Green algorithm (`CG`). The following distributions can be used for the GAMLSS models:

* Normal distribution (`NO`) 
* Log-Normal distribution (`LOGNO`)
* Box-Cole Green Distrubtion (`BCCG`) | Box-Cole Green Distrubtion - original (`BCCGo`)
* Box-Cole Green Exp. Distrubtion (`BCPE`) | Box-Cole Green Exp. Distrubtion - original (`BCPEo`)
* Box-Cole Green _t_-Distribution (`BCT`) | Box-Cole Green _t_-Distribution - original (`BCTo`)

The package [_gamlss_](https://www.gamlss.com) is used for the Age-dependent Reference Intervals, where six different additive terms are used:

* P-Splines
* Cubic Splines
* Polynomial (Degree 3)
* Polynomial (Degree 4)
* Neural Network
* Decision Tree

After fitting the GAMLSS models, the residuals can be calculated. For detecting possible outliers the residuals bigger than the given threshold or smaller than the negative threshold are deleted (**WARNING!** This must not be equal to the real outliers of the dataset!). With this data the models are refitted and the data can be downloaded as CSV. The predicted GAMLSS models can be used to make discrete models, the deviation of the upper/lower Reference Intervals is calculated and split with a given threshold. This age-groups are used to calculate the percentiles, to make it easy to save the reference intervals in the laboratory systems. (_Stasinopoulos, Dm & Rigby, Robert. (2007). Generalized additive models for Location Scale and Shape (GAMLSS) in R. Journal of Statistical Software. 23. 10.18637/jss.v023.i07._)

# Hyperparameter

* Epochs: 50
* Algorithm of Rigby & Stasinopoulos (RS)
* Rest: Default

# LMS

The semi-parametric LMS-Method was developed by Cole and Green in 1992 for fitting the age to a response variable in order to create centile curves. These are commonly used to calculate percentile curves for various growth parameters in children such as by World Health Organization (WHO) Multicentre Growth Reference Study (MGRS) Group and growth reference curves for children and adolescents. The form of the LMS method is `Y ∼ D(µ, σ, ν, τ) ` with the distribution parameters µ = mean (**M**), σ = standard deviation (**S**), ν = skewnes (**L**), τ = kurtosis (**P** or **T**). 

For this the function `lms()` in the package [_gamlss_](https://www.gamlss.com) is used. The LMS will automaticly find the best fit for this three distributions and is smoothed with the help of P-Splines: 

* Box-Cole Green Distrubtion - original (`BCCGo`) -> **LMS**
* Box-Cole Green Exp. Distrubtion - original (`BCPEo`) -> LMS**P**
* Box-Cole Green _t_-Distribution - original (`BCTo`) -> LMS**T**

# Comparison

* Visual evaluation
* Statistic Plots: QQ-Plot, Wormplots and other plot for the analysis
* Akaike Information Criterion (AIC)
* Bayesian Information Criterion (BIC) / Schwatz Bayesian Criterion (SBC)
* Generalized Infromation Criterion (GAIC)
* Pseudo R-Squared (R<sup>2</sup>)

# Prediction
The GAMLSS and LMS model can be used to predict new reference values. The predicted percentiles can be used to make discrete models, the deviation of the upper/lower Reference Intervals is calculated and divides the ages when the threshold is reached. These age groups are used to calculate the mean of the percentiles to make it easy to save the reference intervals in the Laboratory Information Systems (LIS).