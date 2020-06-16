### Method for the calculation of Reference Intervals

* With no outlierdetection (this can be done at analysis with unique samples and tukey method with decision tree) 
* With Tukey-Method

* Nonparametric (Median, Quantile and Bootstrapping Confindence Intervals)
* Parametric (Mean μ, Reference Intervals [μ +- 1.96 x σ], Confindence Intervals [RI +- 1.96 x σ/sqrt(n)])
* QQ-Plot 

This methods are avaiable for all three window-methods!
***

## Regular Window-method
The regular Window method seperated the data into regular age gropus given by the User in years or days. It is only recommended for small changes through the age, so for analytes with no strong age dependency. With this method you can get the reference interval for the whole data set, when the maximum age range is set.

## Window-method coupled Decision Tree
Decision Trees are used for machine learning. They can be used for classification (_supervised learning_), but also for clustering (_unsupervised learning_). In the Shiny the Decision Tree is used as a tool to seperate into agegroups with similar values. The Decision Tree is builded with the package rpart: 

```bash
# minsplit_tree is default 120, but can be set higher or lower
Decision_Tree <- rpart(value~age_days, method = "anova", control = rpart.control(minsplit = minsplit_tree))
```
And is visualized with rpart.plot: The plot from the Decision Tree give information about the predicted median (50% Percentil) of each group.

After this the proposed age groups from the Decision Tree are used to calculate the reference intervals. 

## Sliding Window

The Sliding window method goes through the data with a window with the help of the index (so the data must be roughly evenly distributed) and calulates the mean and percentiles and goes then with a window-steps further to the end.