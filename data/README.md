# Dataset access

- **Dataset:** Student Performance, UCI Machine Learning Repository (Cortez, 2008).
- **Source:** https://archive.ics.uci.edu/dataset/320/student+performance
- **DOI:** https://doi.org/10.24432/C5TG7T
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as listed by UCI. The dataset license does not automatically apply to the project code.
- **File:** `student-por.csv` (649 records, 33 columns; semicolon-delimited).
- **Publication:** Cortez, P. and Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance. https://hdl.handle.net/1822/8024

## Download and use

1. Open the official UCI dataset page and download the archive.
2. Extract `student-por.csv`. Do not use `student-mat.csv`.
3. In Colab, upload the CSV when requested. In local Jupyter, place it beside the notebook before running.

`G3` is the final grade and target source. The study-defined classes are Low (0–9), Medium (10–14), and High (15–20). G3 is excluded from all predictors.

The raw file, row-linked predictions, split indices and serialized models are deliberately not distributed here. Keep those outputs private. The original data include sensitive characteristics of secondary school students.

SHA-256 of the CSV used in the recorded run: `a7594a11d7771c0efe1a740824e0e833da9c4cad07c39a9766a874575563fb3f`
