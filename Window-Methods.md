# Calculation of Reference Intervals

* With **no Outlierdetection** (This can be done under the Tab **Analysis** in the Shiny App with the selection of the first unique value and the Outlierdetection with the Tukey-method coupled to a Decision tree) 
* With **Tukey**-Method (All Tukey-Method differentiate between Normal- and Lognormal Distribution)
* **Nonparametric** (Median, Quantiles and 95% Bootstrapping Confindence Intervals)
* **Parametric** (Mean μ, Reference Intervals `μ ± 1.96 * σ`, Confindence Intervals `RI ± 1.96 * σ/sqrt(n)`)
* **Hoffmann-Method** with QQ-Plots and Linear Regression 

The results can be downloaded as CSV and include:

* Age-range in days and years
* Median (Nonparametric and Hoffmann-Method) and Mean (Parametric)
* 2.5% Reference Interval (+ 95% Confidence Interval)
* 97.5% Reference Interval (+ 95% Confidence Interval)

## Regular Window-Method
The regular Window-Method seperated the data into regular age groups given by the user in years or days. It is only recommended for small changes through the age for analytes with no strong age dependency. With this method you can get the reference interval for the whole data set, when the maximum age range is set.

## Window-Method coupled Decision Tree
Decision Trees are used for machine learning. They can be used for classification (_supervised learning_), but also for clustering (_unsupervised learning_). In the Shiny App the Decision Tree is used as a tool to seperate the data into age-groups with similar values. The Decision Tree is builded with the package [rpart](https://cran.r-project.org/web/packages/rpart/rpart.pdf) and visualize with [rpart.plot](https://cran.r-project.org/web/packages/rpart.plot/rpart.plot.pdf). The proposed age groups from the Decision Tree are used to calculate the reference intervals. 

## Sliding Window-Method

The Sliding window method goes through the data by a windowstep with a given window size with the help of the index (so the data must be roughly evenly distributed) and calulates the refernce intervals from each sliding window.

## LIS Window-Method

Choosen age limits from the Laboratory Information System (LIS) can be used at this Window-method for the age ranges. Use as Template the TXT file [LIS_Table_template_lis.txt](https://github.com/SandraKla/Age-dependent-Reference-Intervals/blob/master/data/LIS_Table_Template_lis.txt).

# Comparison

The Regular Window-Method and Window-Method coupled Decision Tree can be compared with the metrics:

* R-Squared (R<sup>2</sup>)
* Mean Absolute Error (MAE)
* Mean squared error (MSE)
* Root mean squared error (RMSE)