# Bitcoin Market Sentiment vs Hyperliquid Trader Performance Analysis

A data analysis project that investigates how Bitcoin market sentiment influences trader behavior and trading performance on the Hyperliquid exchange. The project combines the Bitcoin Fear & Greed Index with historical trading data to uncover relationships between market sentiment, trading activity, profitability, and trader behavior.



## Project Overview

Financial markets are heavily influenced by investor sentiment. This project explores whether different market sentiment conditions affect how traders behave and perform.

Using the Bitcoin Fear & Greed Index and Hyperliquid historical trading data, the project performs data preprocessing, feature engineering, exploratory data analysis (EDA), and trader segmentation to identify meaningful behavioral patterns.



## Objectives

- Clean and preprocess both datasets
- Merge trading data with Bitcoin Fear & Greed sentiment
- Analyze trading performance under different market sentiments
- Study changes in trader behavior across market conditions
- Segment traders based on trading frequency and trading consistency
- Generate actionable insights supported by visualizations



## Dataset

### 1. Bitcoin Fear & Greed Index

Contains daily Bitcoin market sentiment information including:

- Date
- Fear & Greed Score
- Market Sentiment Classification

### 2. Hyperliquid Historical Trader Data

Contains historical trading records including:

- Account
- Coin
- Execution Price
- Position Direction
- Closed PnL
- Trade Size
- Timestamp
- Fees
- Order Information



## Project Workflow

```
Data Loading
        │
        ▼
Initial Data Inspection
        │
        ▼
Data Preprocessing
        │
        ▼
Feature Engineering
        │
        ▼
Dataset Merging
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Trader Segmentation
        │
        ▼
Key Insights
        │
        ▼
Strategy Recommendations
```


## Exploratory Data Analysis

The notebook investigates:

- Distribution of trades across market sentiments
- Average Closed PnL by sentiment
- Win Rate across market sentiments
- Average Trade Size
- Average Trades Per Day
- Long vs Short Position Ratio
- Trader Segmentation



## Trader Segmentation

Two trader segments were analyzed:

### Trading Frequency

- Frequent Traders
- Infrequent Traders

### Trading Consistency

- Consistent Winners
- Inconsistent Winners


## Key Findings

- Trading activity was highest during **Extreme Fear** market conditions.
- Traders committed the largest average capital during **Fear** periods.
- **Extreme Greed** produced the highest average Closed PnL and win rate.
- Trader positioning shifted across different market sentiment categories.
- Higher trading frequency and higher win rates did not necessarily correspond to higher average profitability per trade.

## Screenshots

### Average Closed PnL Across Market Sentiments

![Average Closed PnL](screenshots/Avg%20closed%20pnl.png)



### Average Trade Size Across Market Sentiments

![Average Trade Size](screenshots/Avg%20trade%20size.png)



### Win Rate Across Market Sentiments

![Win Rate](screenshots/win%20rate.png)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook



## Project Structure

```
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```



## Installation

Clone the repository

```bash
git clone <repository-url>
```

Move into the project directory

```bash
cd <repository-folder>
```

Create a virtual environment

```bash
python -m venv .venv
```

Activate the virtual environment

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
analysis.ipynb
```

and run all cells.


## Requirements

- Python 3.10+
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook



## Future Improvements

- Interactive dashboard using Streamlit
- Additional trader segmentation techniques
- Time-series forecasting of trading behavior
- Statistical hypothesis testing
- Machine learning models for trader behavior prediction



## License

This project is intended for educational and research purposes.