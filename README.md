# 🔬 PM2.5 Air Quality Time Series Analysis

A comprehensive time series forecasting project analyzing PM2.5 air pollution levels in Beijing (2010-2014) using multiple statistical and machine learning models.

---

## 📊 Project Overview

This project performs in-depth time series analysis and forecasting on the Beijing Air Quality dataset, focusing on PM2.5 (Particulate Matter 2.5 micrometers) concentration levels. The analysis includes data preprocessing, exploratory data analysis, model development, hyperparameter tuning, and comparative evaluation of multiple forecasting approaches.

**Dataset:** Beijing Air Quality Dataset (2010–2014)  
**Target Variable:** PM2.5 concentration (µg/m³)  
**Temporal Resolution:** Daily aggregated measurements

---

## 🎯 Objectives

- Analyze historical PM2.5 pollution patterns in Beijing
- Identify seasonal and temporal trends in air quality data
- Build and compare multiple time series forecasting models
- Optimize model hyperparameters for best performance
- Provide accurate short-term air quality predictions

---

## 📁 Project Structure

```
├── 215517T_Mini_Project.ipynb    # Main Jupyter notebook with complete analysis
├── pollution.csv                  # Beijing Air Quality dataset
└── README.md                      # Project documentation
```

---

## 🛠️ Technologies & Libraries

### Data Processing & Visualization

- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **matplotlib** & **seaborn** - Data visualization
- **scipy** - Statistical functions

### Time Series Modeling

- **statsmodels** - SARIMA modeling and statistical tests
- **Prophet** - Facebook's forecasting tool
- **TensorFlow/Keras** - LSTM neural network (optional)

### Evaluation

- **scikit-learn** - Performance metrics (MAE, RMSE, MAPE)

---

## 📈 Analysis Workflow

### 1️⃣ Data Preprocessing

- Load raw hourly air quality data
- Create datetime index from year/month/day/hour columns
- Handle missing values (dropna)
- Resample data to daily frequency using mean aggregation
- Isolate target variable (PM2.5)

### 2️⃣ Exploratory Data Analysis (EDA)

- **Time series plots** - Overall PM2.5 trends (2010-2014)
- **Rolling statistics** - 30-day rolling mean for trend identification
- **Seasonal patterns** - Monthly average PM2.5 levels
- **Day-of-week analysis** - Weekday vs. weekend pollution patterns
- **Box plots** - Monthly distribution analysis

### 3️⃣ Model Development

#### **Train/Test Split**

- Training set: 80% of data (~3.2 years)
- Testing set: 20% of data (~0.8 years)

#### **Models Implemented**

##### A. ETS Model (Error-Trend-Seasonal)

- Initial configuration: Additive trend, Additive seasonality, 7-day period
- Captures weekly seasonal patterns
- Handles trend and seasonality decomposition

##### B. SARIMA Model (Seasonal AutoRegressive Integrated Moving Average)

- Initial configuration: SARIMA(2,0,1)(1,0,1,7)
- Order: (p=2, d=0, q=1) for non-seasonal component
- Seasonal order: (P=1, D=0, Q=1, s=7) for weekly seasonality
- Includes residual diagnostic plots (normality, autocorrelation)

##### C. Facebook Prophet

- Handles yearly and weekly seasonality automatically
- Flexible to missing data and trend changes
- Incorporates changepoint detection

### 4️⃣ Hyperparameter Tuning

#### **ETS Model Tuning**

- Trend options: ['add', 'mul', None]
- Seasonal options: ['add', 'mul', None]
- Seasonal periods: 7 (weekly)
- Grid search across all combinations

#### **SARIMA Model Tuning**

- p, d, q: Grid search [0-2/0-1/0-2]
- P, D, Q: Grid search [0-1/0-1/0-1]
- Seasonal period (s): 7
- Total configurations tested: 216 combinations

#### **Prophet Model Tuning**

- Changepoint prior scale: [0.001, 0.01, 0.1, 0.5]
- Seasonality prior scale: [0.01, 0.1, 1.0, 10.0]
- Total configurations tested: 16 combinations

### 5️⃣ Model Evaluation

Models are evaluated using three metrics:

- **MAE (Mean Absolute Error)**: Average magnitude of errors
- **RMSE (Root Mean Squared Error)**: Penalizes larger errors more heavily
- **MAPE (Mean Absolute Percentage Error)**: Percentage-based error metric

The best model is selected based on the lowest RMSE value.

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
Jupyter Notebook
```

### Installation

1. **Clone or download this repository**

   ```bash
   cd "CM4460 Time Series Analysis & Forecasting/Mini Project"
   ```

2. **Install required packages**

   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels prophet scikit-learn tensorflow
   ```

3. **Ensure dataset is available**
   - Place `pollution.csv` in the project directory

4. **Launch Jupyter Notebook**

   ```bash
   jupyter notebook 215517T_Mini_Project.ipynb
   ```

5. **Run all cells** to reproduce the analysis

---

## 📊 Key Findings

### Temporal Patterns

- **Monthly seasonality**: Higher PM2.5 levels observed in winter months (Dec-Feb)
- **Weekly patterns**: Slight variations between weekdays and weekends
- **Long-term trend**: Fluctuating pollution levels with periodic spikes

### Model Performance

- All three model families (ETS, SARIMA, Prophet) successfully capture temporal patterns
- Hyperparameter tuning significantly improves baseline model performance
- The best model is automatically identified based on RMSE comparison
- Results summary table displays MAE, RMSE, and MAPE for easy comparison

---

## 📝 Results Interpretation

The final notebook displays:

1. **Individual model evaluations** for baseline configurations
2. **Hyperparameter tuning results** for each model family
3. **Best model summary** with optimal configuration
4. **Comparative table** ranking all models by performance
5. **Winner announcement** (🏆 Best Model)

---

## 📌 Future Enhancements

- [ ] Incorporate external features (meteorological data, traffic patterns)
- [ ] Implement LSTM deep learning model for comparison
- [ ] Add prediction intervals and uncertainty quantification
- [ ] Extend to multi-step ahead forecasting
- [ ] Deploy model as a web application for real-time predictions
- [ ] Analyze relationships between PM2.5 and other pollutants

---

## 👤 Author

**Student ID:** 215517T  
**Course:** CM4460 - Time Series Analysis & Forecasting  
**Project:** Mini Project  
**Year:** 4th Year

---

## 📚 References

- Beijing Multi-Site Air-Quality Dataset - [UCI Machine Learning Repository]
- Hyndman, R. J., & Athanasopoulos, G. (2021). _Forecasting: Principles and Practice_
- Box, G. E. P., Jenkins, G. M., & Reinsel, G. C. (2015). _Time Series Analysis: Forecasting and Control_
- Taylor, S. J., & Letham, B. (2018). _Forecasting at Scale_ (Facebook Prophet)

---

## 📄 License

This project is developed for academic purposes as part of the CM4460 course curriculum.

---

## 🤝 Acknowledgments

- Dataset providers: Beijing Municipal Environmental Monitoring Center
- Course instructors and teaching assistants
- Open-source community for Python libraries

---

**Last Updated:** February 2026
