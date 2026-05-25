# 📈 Amazon Stock Price Forecasting

![Python](https://img.shields.io/badge/Python-3572A5?style=flat&logo=python&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-0064c8?style=flat)
![yfinance](https://img.shields.io/badge/yfinance-720e9e?style=flat)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-f7931e?style=flat&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

A time series forecasting project using Meta's Prophet model to predict Amazon (AMZN) stock prices. Includes data pulled live from Yahoo Finance, model training, evaluation, and iterative improvement.

---

## 📌 Key Results

- 🔹 **Baseline MAE: $64.53** — model trained on full 2015–2023 history
- 🔹 **Improved MAE: $17.79** — retrained on 2020–2023 data only (**72% improvement**)
- 🔹 **Forecast:** Model projects AMZN reaching ~$271 by end of 2025 ($239–$301 confidence interval)
- 🔹 **Seasonality found:** Stock peaks midweek and annually around July–September (Prime Day season)

---

## 📊 Visualizations

| Chart | Insight |
|-------|---------|
| Price History (2015–2024) | COVID spike, 2022 crash, 2023–2024 AI-driven recovery all visible |
| 365-Day Forecast | Projected growth to ~$271 with confidence interval |
| Forecast Components | Trend + weekly + yearly seasonality decomposed |
| Actual vs Predicted (2024) | Improved model tracks 2024 prices closely — MAE $17.79 |

---

## 🔧 Methodology

1. Pulled 10 years of live AMZN data using `yfinance`
2. Trained baseline Prophet model on 2015–2023, tested on 2024
3. Diagnosed underprediction — old low prices anchoring forecasts too low
4. Retrained on 2020–2023 only — MAE improved from $64.53 → $17.79

---

## 🛠️ Tech Stack

Python · yfinance · Prophet (Meta) · Pandas · Matplotlib · Scikit-learn · Jupyter

---

## 📁 Project Structure

```
stock-forecasting/
├── amazon_forecast.ipynb   # Main forecasting notebook
└── README.md               # Project overview
```

---

## ▶️ How to Run

1. Clone this repo
2. Install dependencies:
```bash
pip install yfinance prophet scikit-learn pandas matplotlib
```
3. Open `amazon_forecast.ipynb` and run all cells — data is pulled live, no download needed!

---

## 👤 Author

**Anvi Poshia** — MS CS @ UMass Amherst
[GitHub](https://github.com/anvi-poshia) · [LinkedIn](https://linkedin.com/in/anvi-poshia)