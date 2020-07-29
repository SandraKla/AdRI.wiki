**Welcome to the Age-dependent-Reference-Intervals wiki!**
<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App was developed to create **A**ge-**d**ependent **R**eference **I**ntervals (**AdRI**) using different methods ([**LMS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**GAMLSS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**Window-Methods**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Window-Methods) and [**Regression**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Regression)). By **LMS** the distribution of the data is selected from the Box-Cox Cole and Green Distribution (`BCCG`), Box-Cox Power Exponential Distribution (`BCPE`) or Box-Cox t Distribution (`BCT`) and by **GAMLSS** additionally the Normal-Distribution (`NO`) and Log-Normal-Distribution (`LOGNO`). The models are created with the package [gamlss](https://www.gamlss.com). The **GAMLSS** Models have different smooth additive terms (available P-Splines, Cubic Splines, Polynomials (Degree 3 and 4), Neural Networks and Decision Trees). Currently three **Window-Methods** are available regular windows, windows calculated to a Decision Tree and the sliding windows with different sizes and four types of **Regressions**.

Reference Intervals are established using the central 95% range of measurements, defined by the 2.5<sup>th</sup> and 97.5<sup>th</sup> percentiles, using a minimum sample size of 120, as recommended by the CLSI guideline. 

To change the age in years in the results (e.g. 3.75) in Year/Months/Days (e.g. 3 Years 9 Months 0 Days) use in Excel:

```bash
# German Excel
=GANZZAHL(A1) & " Years " & GANZZAHL((A1-GANZZAHL(A1))*12) & " Months " & RUNDEN((((A1-GANZZAHL(A1))*12)-GANZZAHL((A1-GANZZAHL(A1))*12))*30;0)& " Days"
# Englisch Excel
=INT(A1) & " Years " & INT((A1-GANZZAHL(A1))*12) & " Months " & ROUND((((A1-INT(A1))*12)-INT((A1-INT(A1))*12))*30;0)& " Days"
```

All data can be downloaded in CSV format, when it is open in browser, also all figures as PNG or selected as EPS/JPEG (by Plotly use the menu in the right corner) or the page as PDF with a right click.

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

## Contact

**Warning!** This Shiny application has not been enough validated! There is no warranty for the app and/or the reference intervals! Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.
