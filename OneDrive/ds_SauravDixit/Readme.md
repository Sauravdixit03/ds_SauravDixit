# Trader Behavior Insights vs Bitcoin Market Sentiment

## Overview
This project explores the relationship between trader behavior and Bitcoin market sentiment using historical trading data and the Fear/Greed index. The goal is to uncover actionable insights and predict profitable trades.


## Project Structure

ds_SauravDixit/
├── notebook_1.ipynb # Main analysis, visualizations, and modeling
├── Data/ # Raw or processed datasets
│ └── fear_greed_index.xlsx
│ └── historical_data.xlsx
├── outputs/ # Saved plots and charts
│ └── *.png
├── ds_report.pdf # Summarized insights and explanations
└── README.md # Project documentation

## Data Summary

**Fear/Greed Index**  
- 2,644 records (2018–2024)  
- Columns: `timestamp`, `value`, `classification`, `date`  
- Sentiment: Extreme Fear, Fear, Neutral, Greed, Extreme Greed  

**Historical Trades**  
- 211,224 records  
- Columns: Account, Coin, Execution Price, Size Tokens, Size USD, Side, Direction, Closed PnL, and more  


## Analysis & EDA
- Most trades occurred under Fear and Greed sentiment  
- Buy trades dominate Sell trades, but profitable trades occur in both  
- Average PnL highest during Extreme Fear and Extreme Greed  
- Scatter plots reveal relationship between Fear/Greed index and trade profit/loss  

Plots saved in `outputs/` folder.


## Feature Selection & Preprocessing
- Selected features: Execution Price, Size Tokens, Size USD, Side, Direction, Fear/Greed value, classification  
- Scaled numeric features (`StandardScaler`)  
- Categorical features encoded via One-Hot Encoding  
- Target variable: `ProfitFlag` (1 = profitable trade, 0 = loss)  


## Modeling
- Logistic Regression (Accuracy: 92%)  
- Decision Tree Classifier (Accuracy: 98%)  
- XGBoost Classifier (Accuracy: 96%)  

Key predictors: trade size, Fear/Greed value, trade direction.


## Key Insights
- Trader profitability is influenced by market sentiment  
- Larger trades aligned with favorable sentiment are more likely profitable  
- Tree-based models effectively capture patterns for predicting profitable trades  


## How to Run
1. Open `notebook_1.ipynb` in Google Colab or Jupyter Notebook  
2. Ensure `csv_files/` contains both datasets  
3. Run the notebook to reproduce all analyses, plots, and model training  
4. Plots saved automatically in `outputs/`  
5. `ds_report.pdf` contains summarized insights  
