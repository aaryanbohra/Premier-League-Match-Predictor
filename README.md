<img width="400" height="288" alt="image" src="https://github.com/user-attachments/assets/3141e27d-503a-4067-bcf6-77ea1da7f4ba" />

# Premier League Match Predictor         
  


A machine learning project that predicts English Premier League football match outcomes using historical data from 2013-2025.

Dataset: https://www.kaggle.com/datasets/ajaxianazarenka/premier-league/data?select=PremierLeague.csv

## Features

### Data Processing & Analysis
- Loads and filters Premier League match data from CSV
- Calculates Expected Goals (xG) based on shots on target and conversion rates
- Generates league tables based on actual points vs xG-based predictions
<img width="1041" height="638" alt="image" src="https://github.com/user-attachments/assets/dd10a7a3-dbb0-4f58-afaf-a60116ae9336" />
<img width="774" height="753" alt="image" src="https://github.com/user-attachments/assets/d3baf8a7-fdba-4c83-9132-13e70e3c745a" />


### Statistical Modeling
- Monte Carlo simulations (10,000 iterations) to calculate expected points from xG values
- Compares actual league standings with xG-based and Monte Carlo expected standings
<img width="1012" height="725" alt="image" src="https://github.com/user-attachments/assets/143eb1ee-af88-493b-9728-384b39a52466" />

### Machine Learning Models
- Logistic Regression
- Random Forest
- Gradient Boosting
- Baseline comparisons
<img width="1003" height="711" alt="image" src="https://github.com/user-attachments/assets/9f407980-b1d0-4763-81bf-e98b5a172275" />

### Feature Engineering
- Team statistics: goals per game, shots, shots on target, shooting accuracy
- Form indicators: points per game, win percentages
- Head-to-head differentials between home and away teams
- Single-season and multi-season training approaches
<img width="999" height="742" alt="image" src="https://github.com/user-attachments/assets/900b5dc6-1d60-4d34-857a-3e5ec4171275" />


### Evaluation
- Model accuracy comparisons and confusion matrices
- Per-class accuracy analysis (home win, draw, away win)
- Simulated betting strategy with ROI calculations
- Visualizations comparing model performance
<img width="990" height="392" alt="image" src="https://github.com/user-attachments/assets/43cdde74-5738-4ff4-bf20-8890cfd64d7d" />
<img width="989" height="398" alt="image" src="https://github.com/user-attachments/assets/fec79920-7da2-4f16-89da-8294e533dda4" />

## Tech Stack
- Python (pandas, numpy, scikit-learn)
- Jupyter Notebook
- Matplotlib/Seaborn for visualizations
