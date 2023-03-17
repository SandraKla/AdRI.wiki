Generalized additive models for location, scale and shape (GAMLSS) are distributional regression models, where all the parameters of the assumed distribution for the response can be modeled as additive functions of the explanatory variables. The GAMLSS models can be created with various distributions and different additive terms for smoothing. They are parametric, in that they require a parametric distribution assumption for the response variable, and semiparametric in the sense that the modelling of the parameters involve non-parametric smoothing functions. The models create different functions, g stands for link-functions and h for the smooth methods for each parameter (µ = mean, σ = standard deviation, ν = skewness, τ = kurtosis):

```bash
`g1(µ) = h1(µ)`
`g2(σ) = h2(σ)`
`g3(ν) = h3(ν)`
`g4(τ) = h4(τ)`
```

The following distributions can be used for the GAMLSS models:

* Normal Distribution (`NO`) 
* Log-Normal Distribution (`LOGNO`)
* Box-Cole Green Distribution (`BCCGo`)
* Box-Cole Green Exp. Distribution (`BCPEo`)
* Box-Cole Green _t_-Distribution (`BCTo`)

The package [gamlss](https://www.gamlss.com) is used for the Age-dependent Reference Intervals, where six different additive terms are used:

* P-Splines
* Cubic Splines
* Polynomial (Degree 3)
* Polynomial (Degree 4)
* Neural Network
* Decision Tree

Hyperparameter:

* Epochs: 50
* Algorithm of Rigby & Stasinopoulos (RS)
* Neural Network: µ = 4 Hidden Layers, σ = 3 Hidden Layers, ν = 1 Hidden Layer, τ = 1 Hidden Layer, all decay=0.1

After fitting the GAMLSS models, the residuals can be calculated. For detecting possible outliers the residuals bigger than the given threshold or smaller than the negative threshold are deleted (**WARNING!** This must not be equal to the real outliers of the dataset!). With this data the models are refitted and the data can be downloaded as CSV. 

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_residuals.png" align="center"/>

The predicted GAMLSS and [LMS](https://github.com/SandraKla/AdRI/wiki/LMS) models can be used to make discrete models, the zlog of the upper/lower Reference Intervals is calculated  and divides the ages when the threshold is reached. This age-groups are used to calculate the percentiles, to make it easy to save the reference intervals in the Laboratory Information Systems (LIS).

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_discrete.png" align="center"/>

The data can be downloaded in a suitable form for the Shiny app [Zlog_AdRI](https://github.com/SandraKla/Zlog_AdRI):

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_zlog.png" align="center"/>

The models can be compared to the following metrics:

* Statistic Plots: QQ-Plot, Wormplots and other plot for the analysis
* Akaike Information Criterion (AIC)
* Bayesian Information Criterion (BIC) / Schwatz Bayesian Criterion (SBC)
* Generalized Information Criterion (GAIC)
* Pseudo R-Squared (R<sup>2</sup>)

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_comparison.png" align="center"/>