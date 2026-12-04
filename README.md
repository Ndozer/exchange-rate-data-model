# Exchange Rate Data Model

A Jupyter notebook project that explores historical foreign-exchange buy and sell rates from an Excel workbook. The notebook cleans and visualizes the data, examines correlations, and uses scikit-learn linear regression with prior daily rates to estimate exchange rates.

## Project contents

- `ER_model.ipynb` — analysis and prediction workflow.
- `AVERAGE_FXRATES_17.xlsx` — exchange-rate source dataset.

## Notebook dependencies

Python 3 with pandas, NumPy, Matplotlib, Seaborn, and scikit-learn. The original notebook includes a Google Colab Drive mount; update or remove that cell when running outside Colab, and place the workbook alongside the notebook.

> The predictions are a learning exercise and should not be used as financial advice.
