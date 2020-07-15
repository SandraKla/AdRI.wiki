## Preprocessing

The data must be saved as CSV-format, an example dataset "Data_Table_Template" is in the folder "data".
The data is readed with `read.csv2()` and the tables are writen with `write.csv2()` for the European style CSV, with commas as decimal point characters and the semi-colon as the separator!

The data must contain the following information: `SEX`, `ALTER` (age in years), `ALTERTAG` (age in days), `ERGEBNIST1` (value of the analyte) and `CODE1` (name of the analyte):

### Manually:
* **Select the data:** Select the data (data must be in the folder with the Shiny App)
* **Age Range:** The age range you want to analyze in years or in days (lower and upper limit)
* **Sex:** Select the sex from the patient
* **First unique value:** The default is TRUE (double or multiple values of the same patient will not be considered)
* **Outlierdetection** with a modified Tukey-method coupled with a Decision Tree

### Automatically:
* `PATISTAMMNR` (patient number) is automatic filled with unique numbers (if not specified)  
* `EINSCODE` (station code)- filled with _NA_ (if not specified)
* Subset the dataset based on the selected age range
* Delete data with _NA_ in `ERGEBNIST1` (value of the analyte)

