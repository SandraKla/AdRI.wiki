**Welcome to the Age-dependent-Reference-Intervals Wiki!**
<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App was developed to create **A**ge-**d**ependent **R**eference **I**ntervals (**AdRI**) using different methods ([**LMS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)#lms), [**GAMLSS**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Generalized-additive-models-for-location,-scale-and-shape-(GAMLSS)), [**Window-Methods**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Window-Methods) and [**Regression**](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Regression)). 

The distribution of the data for the **LMS**-Method is selected from the Box-Cox Cole & Green Distribution (`BCCG`), Box-Cox Power Exponential Distribution (`BCPE`) or Box-Cox t-Distribution (`BCT`) and for **GAMLSS** additionally the Normal-Distribution (`NO`) and Log-Normal-Distribution (`LOGNO`). The models are created with the package **gamlss**. The **GAMLSS** Models have different smooth additive terms (P-Splines, Cubic Splines, Polynomials (Degree 3 and 4), Neural Networks and Decision Trees). Currently four **Window-Methods** are available: regular Windows, Windows with age groups from a Decision Tree or given age groups from the Laboratory Information Systems (LIS) and the Sliding Window-Methode with different sizes. There are also four types of **Regressions**. The Decision Tree from **rpart** for age-portioning has two hyperparameters `minsplit` and `cp`. `minsplit` stands for _the minimum number of observations that must exist in a node in order for a split to be attempted_ and cp represents a complexity parameter. Sometimes it can make sense to lower the `cp` for increased age dependency and more age groups.

Reference Intervals are established using the central 95% range of measurements, defined by the 2.5<sup>th</sup> and 97.5<sup>th</sup> percentiles. The CLSI guideline recommends a minimum sample size of 120. 

All tables can be saved as CSV and figures as PNG or some as EPS and JPEG. For Plotly figures use the menu in the right corner. 

<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/www/shiny_overview.png"/>

## Installation 

**Method 1:**
Use the function ```runGitHub()``` from the package [shiny](https://cran.r-project.org/web/packages/shiny/index.html):

```bash
if("shiny" %in% rownames(installed.packages())){
  library(shiny)} else{install.packages("shiny")}
runGitHub("Age-dependent-Reference-Intervals", "SandraKla")
```

**Method 2** (not recommended):
Download the Zip-File from this Shiny App. Unzip the file and set your working direction to the path of the folder. 
The package [shiny](https://cran.r-project.org/web/packages/shiny/index.html) (≥ 1.7.1) must be installed before using the Shiny App:

```bash
# Test if shiny is installed:
if("shiny" %in% rownames(installed.packages())){
  library(shiny)} else{install.packages("shiny")}
```
And then start the app with the following code:
```bash
runApp("app.R")
```

All required packages are downloaded when starting this app or imported if they already exist. For more information about the required packages use the [Wiki](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Versions).

## Contact

**Warning!** This Shiny application has not been enough validated for the basis of a medical diagnosis! There is no warranty for the app and/or the reference intervals!

You are welcome to:
- Submit suggestions and bugs at: https://github.com/SandraKla/Age-dependent-Reference-Intervals/issues
- Make a pull request on: https://github.com/SandraKla/Age-dependent-Reference-Intervals/pulls