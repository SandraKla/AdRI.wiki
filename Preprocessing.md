## Preprocessing

The data must be saved in the CSV format in the folder with the Shiny App. The data is loaded with `read.csv2()` and the tables are written with `write.csv2()` in the CSV file (in the European formate), with commas as decimal point characters and the semicolon as the separator! The data must contain the following information: **SEX**, **ALTER** (age in years), **ALTERTAG** (age in days), **ERGEBNIST1** (value of the analyte) and **CODE1** (name of the analyte):

### Manually:
* **Select the dataset**
* **Age Range:** The age range you want to analyze in years or in days (lower and upper limit)
* **Sex:** Select the sex of the patient
* **First unique value:** The default is TRUE (double or multiple values of the same patient will not be considered)
* **Outlierdetection** with a modified Tukey-method coupled to a Decision Tree

### Automatically:
* **PATISTAMMNR** (patient number) is automatic filled with unique numbers (if not specified)  
* **EINSCODE** (station code)- filled with NA (if not specified)
* Subset the dataset based on the selected age range
* Delete data with NA in **ERGEBNIST1** (value of the analyte)

