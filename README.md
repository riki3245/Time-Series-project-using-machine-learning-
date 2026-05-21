# Time-Series Forecasting of Amazon Stock Prices using Neural Networks, LSTM, and GAN

This repository contains Jupyter notebooks that analyze Amazon stock data using:
- ARIMA and Fourier modeling
- Feature extraction
- LSTM and GRU time-series forecasting
- Sentiment analysis
- GAN-based stock prediction

## Contents
- `AMZN.csv`
- `Close.csv`
- `data/` folder
- Jupyter notebooks:
  - `Notebook 1_ Stock Market Models-ARIMA, Fourier, Feature Extraction, LSTM.ipynb`
  - `Notebook 2_ Stock Market Analysis using LSTM(Vanilla)-how good is a LSTM at predicting price movement.ipynb`
  - `Notebook 3_ LSTM models tying to predict future stock price movements.ipynb`
  - `Notebook 4_ LSTM sentiment analysis model .ipynb`
  - `Notebook_5_GAN.ipynb`
  - `Notebook 6_ More predictions(using accuracy as a metric measure) with LSTM, GRU .ipynb`

## Setup
1. Install Python 3.9+.
2. Create and activate a virtual environment (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install required packages:
   ```bash
   python3 -m pip install -r requirements.txt
   ```
4. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open the notebook files in your browser.

## Notes
- Some notebooks include Google Colab-specific code such as `google.colab`, `PyDrive`, and Google Drive authorization. These cells may need to be skipped or adapted for local execution.
- If GitHub notebook rendering fails, use [NBViewer](https://nbviewer.jupyter.org/) or open the notebooks locally in Jupyter.

## GitHub Pages
This repository includes a simple GitHub Pages site in the `docs/` folder.
To publish this on GitHub Pages:
1. Initialize a git repository in the project folder if needed.
2. Add a remote GitHub repository.
3. Push the project to GitHub.
4. Enable GitHub Pages from the repository settings and choose `docs/` as the source.

## Notes on dependencies
The repository includes a `requirements.txt` file with the Python packages needed to run the notebooks locally.
