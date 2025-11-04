# CX4240 Trading Strategy Project

## Overview
This repository contains the final project for CX4240 (Machine Learning for Trading). The project implements and evaluates trading strategies using machine learning techniques.

## Project Structure
```
.
├── Trading_Strategy_Analysis.ipynb      # Main project notebook (final implementation)
├── CX4240Project(4_9_25).ipynb        # Alternative implementation (reference)
├── utils.py                            # Utility functions for time series cross-validation
├── CX4240 Project Report.docx          # Project report/documentation
├── README.md                           # This file
└── requirements.txt                    # Python dependencies
```

### Note on Notebooks
- **`Trading_Strategy_Analysis.ipynb`** is the **primary/final** implementation with:
  - Multiple trading strategies (Directional & Quantile-based)
  - Advanced feature engineering (RSI)
  - SPY benchmark comparison
  - Comprehensive backtesting
  
- **`CX4240Project(4_9_25).ipynb`** is an alternative implementation using:
  - TimeSeriesSplit cross-validation
  - Simpler feature engineering
  - Single strategy approach

## Features
- Stock price prediction using machine learning
- Trading signal generation with Random Forest
- Performance evaluation and comparison with SPY benchmark
- Time series cross-validation implementation

## Requirements
See `requirements.txt` for a complete list of dependencies.

Main dependencies:
- Python 3.x
- pandas
- numpy
- scikit-learn
- yfinance
- matplotlib
- seaborn

## Installation
```bash
pip install -r requirements.txt
```

## Usage
1. Open `Trading_Strategy_Analysis.ipynb` in Jupyter Notebook
2. Run all cells to execute the analysis
3. Results will be displayed in the notebook

## Results
[Add your key results here, e.g., "The directional strategy achieved 30.31% cumulative returns compared to 25.34% for SPY"]

## Author
[Your Name]

## License
[Add your license if applicable]

