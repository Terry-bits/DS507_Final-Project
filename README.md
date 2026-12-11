# DS507_Final-Project

This project evaluates whether Random Forest improves retail sales forecasting and whether those improvements translate into lower inventory costs.

The analysis uses 30 high-volume food products from Walmart store CA_1 in the M5 dataset. It compares Random Forest with seasonal naïve forecasting and 7-day and 28-day moving averages.

## Files

- M5_Complete_Refined.ipynb contains the complete analysis.
- m5_results contains saved predictions, evaluation scores, inventory costs, and figures.
- requirements.txt lists the Python packages needed to run the notebook.

## Data

Download **sales_train_validation.csv, calendar.csv, and sell_prices.csv** from the Kaggle M5 Forecasting Accuracy competition.

Place all three files in the same folder as M5_Complete_Refined.ipynb.

Dataset source: https://www.kaggle.com/competitions/m5-forecasting-accuracy/data

## Running the analysis

1. Download and unzip this repository.
2. Install the packages listed in requirements.txt.
3. Place the three dataset files beside the notebook.
4. Open M5_Complete_Refined.ipynb in Jupyter Notebook.
5. Run all cells in order.

The notebook saves generated results in m5_results.

## Evaluation

Products were selected using sales from days 1–1801. Days 1802–1857 were used for validation, and days 1858–1913 were used for testing.

Forecasts are rolling one-day-ahead predictions using actual sales observed through the preceding day.

## Main findings

Random Forest reduced MAE by 13.6%, RMSE by 15.5%, and macro MASE by 13.5% relative to the 7-day moving average.

When the shortage penalty was twice the holding cost, average inventory cost decreased by 16.5%.

The inventory evaluation uses hypothetical costs and assumes zero inventory carryover and zero replenishment lead time.
