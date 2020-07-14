# Method for the calculation of Reference Intervals

* With **no Outlierdetection** (This can be done before at **Analysis** in the Shiny App with the selection of First unique samples and the Outlierdetection with the Tukey-method coupled to a Decision tree) 
* With **Tukey**-Method
***
* **Nonparametric** (Median, Quantile and Bootstrapping Confindence Intervals)
* **Parametric** (Mean μ, Reference Intervals `μ +- 1.96 x σ`, Confindence Intervals `RI +- 1.96 x σ/sqrt(n)`)
* **Hoffmann-Method** with QQ-Plots 

## Regular Window-Method
The regular Window-Method seperated the data into regular age groups given by the user in years or days. It is only recommended for small changes through the age, so for analytes with no strong age dependency. With this method you can get the reference interval for the whole data set, when the maximum age range is set.

## Window-Method coupled Decision Tree
Decision Trees are used for machine learning. They can be used for classification (_supervised learning_), but also for clustering (_unsupervised learning_). In the Shiny the Decision Tree is used as a tool to seperate into age-groups with similar values. The Decision Tree is builded with the package [rpart](https://cran.r-project.org/web/packages/rpart/rpart.pdf) and visualize with [rpart.plot](https://cran.r-project.org/web/packages/rpart.plot/rpart.plot.pdf): 

```bash
Decision_Tree <- rpart(value~age_days, method = "anova", control = rpart.control(minsplit = 360))
```

Then this proposed age groups from the Decision Tree are used to calculate the reference intervals. 

## Sliding Window-Method

The Sliding window method goes through the data by a windowstep with a given window size with the help of the index (so the data must be roughly evenly distributed) and calulates the mean and percentiles.

## LIS Window-Method

To customize the Window Method for one analyte for your Laboratory information system (LIS) you can use, your own limits for the age ranges. For this change the row 12 in "app.R" to your age ranges saved in your LIS. Only available if you download the Shiny App from GitHub! With runGitHub() the complete range will be used for the calculation! 

# Results

The results can be downloaded as CSV and include:

* Age-range in days
* Median (nonparametric and Hoffmann-Method) and Mean (parametric)
* 2.5% Reference Interval (+ 95% Confidence Interval)
* 97.5% Reference Interval (+ 95% Confidence Interval)

# Comparison

The Regular Window-Method and Window-Method coupled Decision Tree can be compared with the metrics:

* R-Squared (R<sup>2</sup>)
* Mean Absolute Error (MAE)
* Mean squared error (MSE)
* Root mean squared error (RMSE)
