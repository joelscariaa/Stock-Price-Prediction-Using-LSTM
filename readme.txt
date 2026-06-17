# 📈 Tata Motors Stock Price Prediction using LSTM

A Deep Learning project that predicts Tata Motors stock prices using Long Short-Term Memory (LSTM) networks. The model is trained on historical stock market data and forecasts future stock prices based on learned patterns.

---

## 🚀 Project Overview

Stock price prediction is a challenging task due to market volatility and numerous influencing factors. This project leverages LSTM, a specialized Recurrent Neural Network (RNN), to capture temporal dependencies in historical stock data and generate future price predictions.

The model:

- Uses historical Tata Motors stock prices
- Performs data preprocessing and normalization
- Trains an LSTM neural network
- Predicts future stock prices
- Visualizes actual vs predicted stock prices
- Forecasts stock prices for upcoming trading days

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

## 📂 Project Structure

```
├── TATAMOTORS.NS.csv
├── stock_price_prediction.ipynb
├── prediction_graph.png
├── future_prices.png
├── README.md
```

---

## 📊 Dataset

The dataset contains historical stock market data of Tata Motors including:

- Open Price
- High Price
- Low Price
- Close Price
- Adjusted Close Price
- Volume

Data Source:
Yahoo Finance

---

## ⚙️ Workflow

### 1. Data Collection
Historical Tata Motors stock data is collected and stored in CSV format.

### 2. Data Preprocessing
- Handle missing values
- Extract closing prices
- Normalize data using MinMaxScaler

### 3. Sequence Creation
Generate time-window sequences for LSTM training.

### 4. Model Building
An LSTM neural network is constructed with:

- Input Layer
- LSTM Layers
- Dense Output Layer

### 5. Training
The model is trained on historical stock price patterns.

### 6. Prediction
Generate stock price predictions and compare them with actual prices.

### 7. Future Forecasting
Predict stock prices for the next trading days.

---

## 📈 Prediction Results

### Actual vs Predicted Stock Prices

The model demonstrates strong alignment between actual and predicted stock prices, indicating successful learning of historical trends.

![Prediction Graph](prediction_graph.png)

---

## 🔮 Future Stock Price Forecast

Predicted future stock prices:

| Day | Predicted Price |
|------|----------------|
| 1 | 783.54 |
| 2 | 771.32 |
| 3 | 754.54 |
| 4 | 737.92 |
| 5 | 723.15 |
| 6 | 710.49 |
| 7 | 699.58 |
| 8 | 689.96 |
| 9 | 681.21 |
| 10 | 673.06 |

---

## 📋 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Tata-Motors-Stock-Price-Prediction-LSTM.git
```

Navigate to project folder:

```bash
cd Tata-Motors-Stock-Price-Prediction-LSTM
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run:

```bash
stock_price_prediction.ipynb
```

---

## 📊 Model Architecture

The project utilizes:

- LSTM Layers
- Dense Layers
- MinMax Scaling
- Time Series Forecasting

LSTM networks are particularly effective for stock market prediction because they retain long-term dependencies in sequential data.

---

## 🎯 Key Features

✅ Historical stock data analysis

✅ Data normalization and preprocessing

✅ LSTM-based forecasting

✅ Future stock price prediction

✅ Visualization of predictions

✅ Time-series analysis

---

## 🔮 Future Improvements

- Incorporate technical indicators (RSI, MACD)
- Add sentiment analysis from financial news
- Predict multiple stocks simultaneously
- Deploy as a web application
- Real-time stock market integration

---

## 👨‍💻 Author

**Joel Scaria**

B.Tech Artificial Intelligence & Machine Learning

Christ University, Bangalore

---

## ⭐ If you found this project useful

Give it a star ⭐ and contribute to improve the model.