The calculation of the reference intervals is performed with [**RefLim**](https://github.com/SandraKla/AdRI/wiki/RefLim) for all window methods. The results can be downloaded as CSV and include...

* Age-range in days and years
* 2.5% Reference Interval (+ 95% Confidence Interval)
* 97.5% Reference Interval (+ 95% Confidence Interval)

The data of all window-methdos can be downloaded in a suitable form for the Shiny app [Zlog_AdRI](https://github.com/SandraKla/Zlog_AdRI).

## Regular Window-Method
The regular Window-Method separated the data into regular age groups given by the user in years or days. It is only recommended for small changes through the age for analytes with no strong age dependency. With this method you can get the reference interval for the whole data set, when the maximum age range is set.

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_window_regular.png" align="center"/>

## Window-Method coupled Decision Tree
Decision Trees are used for machine learning. They can be used for classification (_supervised learning_), but also for clustering (_unsupervised learning_). In the Shiny App the Decision Tree is used as a tool to separate the data into age-groups with similar values. The Decision Tree is built with the package [rpart](https://cran.r-project.org/web/packages/rpart/rpart.pdf) and visualize with [rpart.plot](https://cran.r-project.org/web/packages/rpart.plot/rpart.plot.pdf). The proposed age groups from the Decision Tree are used to calculate the reference intervals.

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_window_tree.png" align="center"/>
<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_tree.png" align="center"/> 

## Sliding Window-Method

The Sliding window method goes through the data by a windowstep with a given window size with the help of the index (so the data must be roughly evenly distributed) and calculates the reference intervals from each sliding window.

## LIS Window-Method

Chosen age limits from the Laboratory Information System (LIS) can be used at this Window-method for the age ranges. Use as Template the TXT files in the folder [CALIPER_LIS](https://github.com/SandraKla/AdRI/tree/master/data/CALIPER_LIS).

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_window_lis.png" align="center"/>