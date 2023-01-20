## Preprocessing

The data is loaded with `read.csv2()` and the tables are written with `write.csv2()` in the CSV file, with semicolon as the separator! The data must contain the following information: **SEX** ("F" = female, "M" = male), **AGE_YEARS** (age in years), **AGE_DAYS** (age in days), **VALUE** (value of the analyte) and **ANALYTE** (name of the analyte):

### Manually:
* **Select the dataset**
* **Age Range:** The age range you want to analyze in years or in days (lower and upper limit)
* **Sex:** Select the sex of the patient 
* **First unique value:** The default is TRUE (double or multiple values of the same patient will not be considered)
* **Outlierdetection** with a modified Tukey-method coupled to a Decision Tree

### Automatically:
* **ID** (patient number) is automatic filled with unique numbers (if not specified)  
* **STATION** (station code)- filled with NA (if not specified)
* Subset the dataset based on the selected age range
* Delete data with NA in **VALUE** (value of the analyte)

