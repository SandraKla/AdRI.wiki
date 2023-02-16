The generated data from the Shiny App [AdRI-Generator](https://github.com/SandraKla/Age-dependent-Reference-Intervals_Generator) can be used in this Shiny App no matter if it is generated with the help of the functions or for given reference intervals.

The Shiny App [AdRI-Generator](https://github.com/SandraKla/Age-dependent-Reference-Intervals_Generator) is a generator for creating age-dependent analyte-data. Available are the following distributions: Normal-Distribution (`NO`), Log-Normal-Distribution (`LOGNO`), Box-Cox Cole & Green Distribution (`BCCG`), Box-Cox _t_-Distribution (`BCT`) and Box-Cox Power Exponential Distribution (`BCPE`). The parameters μ (Mean), σ (Variance), ν (Skewness) and τ (Kurtosis) are changing over the patient age with a linear or an exponential function. 

The linear function is:  `y = m*x + b` and the exponential `y = a*e^(x*b)`. 

The data can be downloaded as a CSV file. Negative values are deleted automatically. The generator save "Generator" as the stations-name and determines that all values ​​are unique and have no gender. To add pathological cases (only by Normal-Distribution) a factor can be added to μ.