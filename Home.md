Welcome to the Age-dependent-Reference-Intervals wiki!

This Shiny App was developed to create age-dependent reference intervals using different methods ([**LMS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/LMS), [**GAMLSS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**Window-Methods**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Window-Methods)). Reference Intervals are established using the central 95% range of measurements, defined by the 2.5<sup>th</sup> and 97.5<sup>th</sup> percentiles, using a minimum sample size of 120, as recommended by the CLSI guideline.

By **LMS** models the distribution of the data can be freely selected from: Box-Cox Cole and Green Distribution (BCCG), Box-Cox Power Exponential Distribution (`BCPE`) or Box-Cox t Distribution (`BCT`) and by **GAMLSS** models additionally the Normal-Distribution (`NO`), Log-Normal-Distribution (`LOGNO`), Gamma-Distribution (`GA`) or t-Distribution (`TF`). The models are created with the package [`gamlss`](https://www.gamlss.com). The **GAMLSS** models have different smooth additive terms (available P-Splines, Cubic Splines, Polynomials (Degree 3 and 4), Neural Networks and Decision Trees). Currently three Window-Methods are available regular windows, windows connected to a Decision Tree and the sliding windows.

## Installation

Download the Zip-File from the Generator, set the working direction to the order with the Shiny App and run:

```bash
library(shiny) 
runApp("app.R")
```
Or without download:

```bash
library(shiny)
runGitHub("Age-dependent-Reference-Intervals","SandraKla")
```
**Warning!** This Shiny application has not been enough validated! There is no warranty for the app and/or the reference intervals.


## Contact

Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.
