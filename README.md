# Tesla Stock Price Forecasting Using LSTM


## Dataset
Source: Yahoo Finance / Kaggle Tesla Stock Dataset

Features:
- Open
- High
- Low
- Close
- Volume

## Data Preprocessing
- Missing value handling
- Feature selection
- MinMax Scaling
- Time-series sequence creation

## Model Architecture
- LSTM Layer (50 units)
- Dropout Layer (0.2)
- LSTM Layer (50 units)
- Dense Layer
- Output Layer

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Results
The model successfully captured the trend of Tesla stock prices and produced forecasts close to actual values.

## How to Run
1. Clone the repository
2. Install requirements
3. Run the notebook or Python script

```bash
pip install -r requirements.txt
python tesla_lstm.py
