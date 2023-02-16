The semi-parametric LMS-Method was developed by Cole and Green in 1992 for fitting the age to a response variable in order to create centile curves. These are commonly used to calculate percentile curves for various growth parameters in children such as by World Health Organization (WHO) Multicentre Growth Reference Study (MGRS) Group and growth reference curves for children and adolescents. The form of the LMS method is `Y ∼ D(µ, σ, ν, τ) ` with the distribution parameters µ = mean (**M**), σ = standard deviation (**S**), ν = skewness (**L**), τ = kurtosis (**P** or **T**). 

<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/www/shiny_gamlss.png" align="center"/>

For this the function `lms()` in the package [gamlss](https://www.gamlss.com) is used. The LMS will automatically find the best fit for this three distributions and is smoothed with the help of P-Splines: 

* Box-Cole Green Distribution (`BCCGo`) -> **LMS**
* Box-Cole Green Exp. Distribution (`BCPEo`) -> LMS**P**
* Box-Cole Green _t_-Distribution -(`BCTo`) -> LMS**T**

Hyperparameter:
- k = 2: Penalty to be used in the GAIC
- trans.x = TRUE: Whether to check for transformation in x