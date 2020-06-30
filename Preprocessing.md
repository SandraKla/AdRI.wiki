## Data preparation

The data must be saved as CSV-format, an example dataset is "Data_Table_Template". The data must contain the following information: `SEX`, `ALTER` (age in years), `ALTERTAG` (age in days), `ERGEBNIST1` (value of the biomarker) and `CODE1` (name of the biomarker).

## Preprocessing

### Automatically:
* completes the following information: `PATISTAMMNR` (patient number) - automatic filled with unique numbers and `EINSCODE` (station code)- filled with _NA_
* Subset the data based on the selected age range
* Delete data with _NA_ in `ERGEBNIST1` (value of the biomarker)

### Manual:

* **Select the data:** Set the working direction to the folder with the Shiny App
* **Age Range:** The age range you want to analyze in years or in days (lower and upper limit)
* **Sex:** Select the sex from the patient

* **Solo samples (exact First values):** The default is **`TRUE`** (double or multiple values of the same patient will not be considered)
* **Outlierdetection** with a modified Tukey-method coupled with a Decision Tree