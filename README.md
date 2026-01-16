# Premier League Match Predictor

A machine learning project that predicts English Premier League football match outcomes using historical data from 2013-2025.

## Features

### Data Processing & Analysis
- Loads and filters Premier League match data from CSV
- Calculates Expected Goals (xG) based on shots on target and conversion rates
- Generates league tables based on actual points vs xG-based predictions

### Statistical Modeling
- Monte Carlo simulations (10,000 iterations) to calculate expected points from xG values
- Compares actual league standings with xG-based and Monte Carlo expected standings

### Machine Learning Models
- Logistic Regression
- Random Forest
- Gradient Boosting
- Baseline comparisons

### Feature Engineering
- Team statistics: goals per game, shots, shots on target, shooting accuracy
- Form indicators: points per game, win percentages
- Head-to-head differentials between home and away teams
- Single-season and multi-season training approaches

### Evaluation
- Model accuracy comparisons and confusion matrices
- Per-class accuracy analysis (home win, draw, away win)
- Simulated betting strategy with ROI calculations
- Visualizations comparing model performance

## Tech Stack
- Python (pandas, numpy, scikit-learn)
- Jupyter Notebook
- Matplotlib/Seaborn for visualizations
