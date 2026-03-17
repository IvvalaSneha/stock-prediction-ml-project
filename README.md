📈 Stock Price Prediction using Machine Learning

 👩‍💻 Overview

This project predicts the next trading day closing price of a stock using multiple Machine Learning models.
It uses historical stock data along with technical indicators to improve prediction accuracy.

---

🎯 Objective

To build a machine learning system that:

* Takes user input (stock ticker & date range)
* Extracts stock data using APIs
* Applies technical indicators
* Predicts next-day stock price using multiple models

⚙️ Features

* User input for stock ticker (e.g., AAPL)
* Real-time stock data using **yFinance**
* Feature engineering using technical indicators
* Multiple ML models comparison
* Visualization of stock trends

🛠️ Tech Stack

* **Language**: Python
* **Libraries**:

  * pandas, numpy
  * matplotlib
  * scikit-learn
  * xgboost
  * ta (technical analysis)
  * yfinance

📊 Machine Learning Models

* Linear Regression
* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor

📈 Technical Indicators Used

* SMA (Simple Moving Average)
* EMA (Exponential Moving Average)
* RSI (Relative Strength Index)
* MACD

⚙️ Workflow

1. **User Input**
 * Stock ticker, start date, end date

2. **Data Collection**
 * Stock data fetched using `yfinance`

3. **Data Preprocessing**
   * Cleaned and structured OHLCV data
   * Handled missing values

4. **Feature Engineering**
  * Applied SMA, EMA, RSI, MACD

5. **Feature Scaling**
  * Used `StandardScaler`

6. **Model Training**
  * Trained multiple regression models

7. **Prediction**
 * Predicted next trading day closing price

8. **Evaluation**
 * Compared predictions with actual values

values

📊 Results (Example)

Predicted Closing Price for AAPL:

XGBoost: $169.64

Gradient Boosting: $171.35

Linear Regression: $174.49

Random Forest: $170.72

Actual Close: $170.56

📈 Visualization

![Stock Prediction](images/stock_prediction.png)

🏆 Key Insights

* Ensemble models (XGBoost, Random Forest) performed better
* Technical indicators improved prediction accuracy
* Predictions were close to actual market values

▶️ How to Run

1. Clone repository:
```
git clone https://github.com/Sneha Ivvala/stock-price-prediction-ml.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
stock_prediction.ipynb
```
📌 Future Improvements

* Add LSTM (Deep Learning models)
* Hyperparameter tuning
* Real-time prediction dashboard

👩‍🎓 Author

Sneha Ivvala

