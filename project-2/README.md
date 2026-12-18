# NYC Airbnb Price Prediction — AIML Minor Project 2

An executed linear regression project on the 2019 NYC Airbnb dataset.

## Files

- `NYC_Airbnb_Price_Prediction.ipynb` — notebook with analysis, plots and results
- `Project_Report.pdf` — one-page summary
- `results.json` — held-out evaluation metrics
- `requirements.txt` — Python dependencies

## Run

Install Python 3.12 and run `python -m pip install -r requirements.txt`. Open the notebook in Jupyter and run all cells. The first cell downloads the CSV automatically if it is absent. Alternatively, download `AB_NYC_2019.csv` from the dataset source and place it beside the notebook.

## Results

R² = 0.477, MAE = $38.04 and RMSE = $52.28 on the trimmed held-out sample. Cheaper listings had lower absolute dollar errors.

## Sources

- [Kaggle New York City Airbnb Open Data](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)
- [CSV mirror](https://huggingface.co/datasets/gradio/NYC-Airbnb-Open-Data)

The model describes a historical sample of typical listings and should not be treated as a current pricing estimate.
