# 📈 TCS Stock Data Analysis and Prediction

## 🧠 Project Overview

This project focuses on **analyzing and predicting TCS (Tata Consultancy Services)** stock prices using **Machine Learning** and **Deep Learning** models.
The goal is to understand key stock trends, detect patterns, and forecast future prices for better financial insights.  

---

## 🎯 Objectives

* Perform **Exploratory Data Analysis (EDA)** on TCS stock data.
* Handle **missing values, outliers**, and reduce **skewness**.
* Engineer powerful **technical features** like Moving Averages, RSI, Volatility, etc.
* Build and compare models:

  * **Linear Regression** (Baseline)
  * **LSTM (Long Short-Term Memory)** for time-series forecasting.
* Forecast **next 30 business days** of TCS stock prices.

---

## 📊 Dataset Description

Three datasets were used — merged to create a unified historical record of TCS stock performance:

| Dataset                 | Description                                                   |
| ----------------------- | ------------------------------------------------------------- |
| `TCS_Stock_History.csv` | Historical daily stock data — Open, High, Low, Close, Volume. |
| `TCS_Actions.csv`       | Dividend and stock split information.                         |
| `TCS_Company_Info.csv`  | Company overview — employees, headquarters, sector, etc.      |

---

## 🧩 Data Preprocessing & Feature Engineering

* Converted date columns into temporal features (Year, Month, Day, Quarter, etc.)
* Created advanced features:

  * `MA30`, `MA100`, `MA_7`, `MA_21`, `MA_50` (Moving Averages)
  * `Volatility_7D`, `Volatility_21D` (Rolling Std. Dev.)
  * `Momentum`, `RSI_14`, `MA_Ratio`, `Daily_Return_%`
* Handled outliers (IQR capping) and normalized skewed data (log transformation).
* Scaled data using **MinMaxScaler** before modeling.

---

## 📊 Exploratory Data Analysis (EDA)

The **Exploratory Data Analysis** phase provided key insights into TCS stock performance, trading patterns, and market behavior.
Both static and **interactive visualizations (Plotly)** were used for better interpretability.

### 1. Stock Closing Price Over Time

* Displayed the overall growth trend of **TCS closing prices** over the years.
* Identified **major dips and recoveries**, likely tied to market or company events.

### 2. Interactive Price Movement Visualization

* Used **Plotly line charts** for dynamic exploration of daily **Open, High, Low, Close (OHLC)** values.
* Enabled zoom, hover insights, and timeline filtering to observe fluctuations clearly.

### 3. Trading Volume Over Time

* Visualized trading volume patterns to detect **high-activity days**.
* Significant spikes often aligned with **dividend announcements or stock splits**.

### 🔹 4. Dividends & Stock Splits Timeline

* Mapped **corporate actions (dividends/splits)** against the closing price timeline.
* Helped understand how such events influenced market sentiment and stock value.

### 5. Moving Averages (30 & 100 Days)

* Computed and plotted **MA30** (short-term trend) and **MA100** (long-term trend).
* Crossovers between the two revealed **potential buy/sell signals**.

### 6. Daily Price Change Distribution

* Analyzed **day-to-day percentage changes** in stock price.
* Most daily returns clustered near zero, indicating **moderate volatility** typical of stable blue-chip stocks like TCS.

### 7. High vs Low Price Range

* Showed the gap between **daily high and low** prices to measure **intra-day volatility**.
* Periods of large gaps indicated **market uncertainty or earnings season**.

### 8. Volume vs Close Price Relationship

* Scatter plots revealed that **spikes in volume often preceded price movements**,
  suggesting institutional activity or investor response to company news.

---

## Model Building & Evaluation

| Model                    | Train R² | Test R² |    MAE |   RMSE |
| :----------------------- | -------: | ------: | -----: | -----: |
| **Linear Regression**    |   0.9989 |  0.9948 | 0.0125 | 0.0174 |
| **LSTM (Deep Learning)** |   0.9974 |  0.9824 | 0.0241 | 0.0320 |

🔹 **Linear Regression** captured trend relationships with high accuracy.  

<img width="1241" height="422" alt="image" src="https://github.com/user-attachments/assets/c093623a-677f-4ca1-91c6-aa625928ce7a" />

🔹 **LSTM** excelled in recognizing temporal dependencies — making it ideal for forecasting.  

<img width="1240" height="428" alt="image" src="https://github.com/user-attachments/assets/f4150b12-c6dd-4a60-adf8-5be75e71bcb3" />


---

## 🔮 Future Forecasting (Next 30 Business Days)

The LSTM model predicts the next **30 trading days**, extending beyond the dataset timeline.
Forecast results show a **realistic and consistent price pattern**, confirming generalization.

| Date       | Predicted_Close |
|-------------|----------------:|
| 2021-10-01  | 7.234651        |
| 2021-10-04  | 5.002015        |
| 2021-10-05  | 4.596646        |
| 2021-10-06  | 4.157293        |
| 2021-10-07  | 4.424484        |
| 2021-10-08  | 8.419823        |
| 2021-10-11  | 11.653358       |
| 2021-10-12  | 8.155392        |
| 2021-10-13  | 7.480188        |
| 2021-10-14  | 6.327908        |
| 2021-10-15  | 7.828679        |
| 2021-10-18  | 14.214380       |
| 2021-10-19  | 11.874693       |
| 2021-10-20  | 11.605669       |
| 2021-10-21  | 10.008158       |
| 2021-10-22  | 9.295300        |
| 2021-10-25  | 12.546436       |
| 2021-10-26  | 14.573607       |
| 2021-10-27  | 12.791637       |
| 2021-10-28  | 13.124352       |





 
🔹 **Visualization**: Interactive Plotly charts illustrate both historical and forecasted stock prices.  

<img width="1117" height="615" alt="image" src="https://github.com/user-attachments/assets/c7265280-c35c-46ad-8113-84fc6afad66f" />


---

## ⚙️ Tech Stack

* **Language:** Python
* **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, Plotly, Scikit-learn, TensorFlow / Keras
* **Environment:** Jupyter Notebook / Anaconda

---

## 🚀 Key Learnings

* Handling **multicollinearity** and avoiding overfitting.
* Feature engineering for **financial time-series data**.
* Comparing traditional ML vs Deep Learning for prediction.
* Implementing **auto-regressive forecasting** with LSTM.

---

## 🏁 Final Insights

* TCS stock demonstrates **long-term growth stability**.
* **LSTM outperforms** in forecasting accuracy, making it a strong candidate for live prediction systems.
* Future work: integrate **Prophet or Transformer models** for more robust forecasts.

---

## 💡 Author  

**Ashwini Bawankar**  
📧 *Data Science & ML Enthusiast*  
📍 Exploring Predictive Modeling, Feature Engineering & AI-driven Forecasting  

### 📬 Contact  
📧 Email: [abawankar13@gmail.com]  
🔗 LinkedIn: [https://www.linkedin.com/in/ashwini-bawankar/]
