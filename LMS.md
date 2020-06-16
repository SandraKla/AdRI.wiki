## LMS

The semi-parametric LMS method was developed by Cole and Green [1992] for fitting the age to a response variable in order to create centile curves. These are commonly used to calculate percentile curves for various growth parameters in children such as by World Health Organization (WHO) Multicentre Growth Reference Study (MGRS) Group and growth reference
curves for children and adolescents.

The form of the LMS method is `Y ∼ D(µ, σ, ν, τ) ` with the distribution parameters µ = mean (**M**), σ = standard deviation (**S**), ν = skewness (**L**), τ = kurtosis (**P** or **T**). 

For this the function `lms()` in the `gamlss` package is used. The LMS will automatic find the best fit for this three distributions and is smooth with the help of P-Splines: 

  * Box-Cole Green Distrubtion - orginal (`BCCGo`) -> **LMS**
  * Box-Cole Green Exp. Distrubtion - orginal (`BCPEo`) -> LMS**P**
  * Box-Cole Green _t_-Distribution - orginal (`BCTo`) -> LMS**T**
