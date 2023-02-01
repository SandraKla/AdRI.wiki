# Calculation of Reference Intervals

* With [**RefLim**](https://reflim.github.io/Epub/)

The results can be downloaded as CSV and include...

* Age-range in days and years
* 2.5% Reference Interval (+ 95% Confidence Interval)
* 97.5% Reference Interval (+ 95% Confidence Interval)

## Regular Window-Method
The regular Window-Method seperated the data into regular age groups given by the user in years or days. It is only recommended for small changes through the age for analytes with no strong age dependency. With this method you can get the reference interval for the whole data set, when the maximum age range is set.

## Window-Method coupled Decision Tree
Decision Trees are used for machine learning. They can be used for classification (_supervised learning_), but also for clustering (_unsupervised learning_). In the Shiny App the Decision Tree is used as a tool to seperate the data into age-groups with similar values. The Decision Tree is builded with the package [rpart](https://cran.r-project.org/web/packages/rpart/rpart.pdf) and visualize with [rpart.plot](https://cran.r-project.org/web/packages/rpart.plot/rpart.plot.pdf). The proposed age groups from the Decision Tree are used to calculate the reference intervals. 

## Sliding Window-Method

The Sliding window method goes through the data by a windowstep with a given window size with the help of the index (so the data must be roughly evenly distributed) and calulates the refernce intervals from each sliding window.

## LIS Window-Method

Choosen age limits from the Laboratory Information System (LIS) can be used at this Window-method for the age ranges. Use as Template the TXT files in the CALIPER_LIS folder.