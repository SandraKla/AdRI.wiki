Welcome to the Age-dependent-Reference-Intervals wiki!

This Shiny App was developed to create age-dependent reference intervals using different methods ([**LMS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/LMS), [**GAMLSS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**Window-Methods**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Window-Methods)). Reference Intervals are established using the central 95% range of measurements, defined by the 2.5<sup>th</sup> and 97.5<sup>th</sup> percentiles, using a minimum sample size of 120, as recommended by the CLSI guideline.

By **LMS** models the distribution of the data can be freely selected from: Box-Cox Cole and Green Distribution (BCCG), Box-Cox Power Exponential Distribution (`BCPE`) or Box-Cox t Distribution (`BCT`) and by **GAMLSS** models additionally the Normal-Distribution (`NO`), Log-Normal-Distribution (`LOGNO`), Gamma-Distribution (`GA`) or t-Distribution (`TF`). The models are created with the package [`gamlss`](https://www.gamlss.com). The **GAMLSS** models have different smooth additive terms (available P-Splines, Cubic Splines, Polynomials (Degree 3 and 4), Neural Networks and Decision Trees). Currently three Window-Methods are available regular windows, windows connected to a Decision Tree and the sliding windows.

```bash
library(shiny)
runApp("app.R")
```
**Warning!** This Shiny application has not been enough validated! There is no warranty for the app and/or the reference intervals.

## Packages 

* _boot_: Version 1.3-24 | 1.3-25
* _dplyr_: Version 0.8.3 | 1.0.0
* _DT_: Version 0.11 | 0.13
* _gamlss_: Version 5.1-6  
* _gamlss.add_: Version 5.1-6 
* _gamlss.util_: Version 5.1-6 
* _plotly_: Version 4.9.1 | 4.9.2.1
* _rpart_: Version 4.1-15 
* _rpart.plot_: Version 3.0.8 
* _shiny_: Version 1.4.0 | 1.4.0.2
* _zoo_: 1.8-6 | 1.8-8

## R-Version

R version 3.6.1 (_Action of the Toes_)

## Contact

Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.

## References

Rigby R.A. and Stasinopoulos D.M. (2005). Generalized additive models for location, scale and shape,(with discussion),
  Appl. Statist., 54, part 3, pp 507-554, [10.1111/j.1467-9876.2005.00510.x](https://doi.org/10.1111/j.1467-9876.2005.00510.x).

Rigby, Robert & Stasinopoulos, Dm & Heller, Gillian & De Bastiani, Fernanda. (2019). Distributions for Modeling Location, Scale, and Shape: Using GAMLSS in R. [10.1201/9780429298547](https://doi.org/10.1201/9780429298547). 

Stasinopoulos, Dm & Rigby, Robert & Heller, Gillian & Voudouris, Vlasios & De Bastiani, Fernanda. (2017). Flexible regression and smoothing: Using GAMLSS in R. [10.1201/b21973](https://doi.org/10.1201/b21973). 

David A Colantonio, Lianna Kyriakopoulou, Man Khun Chan, Caitlin H Daly, Davor Brinc, Allison A Venner, Maria D Pasic, David Armbruster, Khosrow Adeli, Closing the Gaps in Pediatric Laboratory Reference Intervals: A CALIPER Database of 40 Biochemical Markers in a Healthy and Multiethnic Population of Children, Clinical Chemistry, Volume 58, Issue 5, 1 May 2012, Pages 854–868, [10.1373/clinchem.2011.177741](https://doi.org/10.1373/clinchem.2011.177741)