**Welcome to the Age-dependent-Reference-Intervals Wiki!**
<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>


Reference Intervals are established using the central 95% range of measurements, defined by the 2.5<sup>th</sup> and 97.5<sup>th</sup> percentiles. The CLSI guideline recommends a minimum sample size of 120. 

This Shiny App was developed to create **A**ge-**d**ependent **R**eference **I**ntervals (**AdRI**) using different methods ([**LMS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)#lms), [**GAMLSS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**Window-Methods**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Window-Methods) and [**Regression**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Regression)). The distribution of the data for the **LMS**-Method is selected from the Box-Cox Cole & Green Distribution (`BCCG`), Box-Cox Power Exponential Distribution (`BCPE`) or Box-Cox t-Distribution (`BCT`) and for **GAMLSS** additionally the Normal-Distribution (`NO`) and Log-Normal-Distribution (`LOGNO`). The models are created with the package [_gamlss_](https://www.gamlss.com). The **GAMLSS** Models have different smooth additive terms (P-Splines, Cubic Splines, Polynomials (Degree 3 and 4), Neural Networks and Decision Trees). Currently four **Window-Methods** are available: regular Windows, Windows with age groups from a Decision Tree or given age groups from the Laboratory Information Systems (LIS) and the Sliding Window-Methode with different sizes. There are also four types of **Regressions**.

The Decision Tree from _rpart_ for age-portioning has two hyperparameters `minsplit` and `cp`. `minsplit` stands for _the minimum number of observations that must exist in a node in order for a split to be attempted_ and cp represents a complexity parameter (More information at [rpart.control](https://www.rdocumentation.org/packages/rpart/versions/4.1-15/topics/rpart.control)). Sometimes it can make sense to lower the `cp` for increased age dependency and more age groups. A method for automatic optimization will be added in the future. The hyperparameter `cp `can currently be changed in the R-file [analysis.R](https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/analysis.R#L417).

When the Shiny App is opened in a browser, **all data can be downloaded and plotly can be speed up**. All tables can be saved as CSV and figures as PNG and some as EPS & JPEG (for Plotly figures use the menu in the right corner). The full page can be downloaded as PDF with a right click. To change the age in the tables  (e.g. 3.75 years) to Year/Months/Days (e.g. 3 Years 9 Months 0 Days) use the following functions in Excel:

```bash
=INT(A1) & " Years " & INT((A1-INT(A1))*12) & " Months " & ROUND((((A1-INT(A1))*12)-INT((A1-INT(A1))*12))*30;0)& " Days"
=GANZZAHL(A1) & " Years " & GANZZAHL((A1-GANZZAHL(A1))*12) & " Months " & RUNDEN((((A1-GANZZAHL(A1))*12)-GANZZAHL((A1-GANZZAHL(A1))*12))*30;0)& " Days" (GERMANY)
```
## Installation

Download the Zip-File from this Shiny App, set your working direction to this path and run:

```bash
# Test if shiny is installed:
if("shiny" %in% rownames(installed.packages())){
  library(shiny)} else{
  install.packages("shiny")}
```

```bash
library(shiny)
runApp("app.R")
```
Or use the function ```runGitHub()``` from the package *shiny*:

```bash
library(shiny)
runGitHub("Age-dependent-Reference-Intervals", "SandraKla")
```

All required packages are downloaded when starting this app or imported if they already exist. For more information about the required packages use the [Wiki](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Versions).

## Contact

**Warning!** This Shiny application has not been enough validated! There is no warranty for the app and/or the reference intervals! Please contact the developer under the email address _sandrakla97@web.de_ if you have any questions or problems.