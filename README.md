# The Immutable Rhythm: Testing a 19th-Century Market Prediction Model

## Project Overview

This project tests the validity of the Benner Cycle, a 19th-century financial market prediction model, using modern data from multiple markets including the S&P 500, FTSE 100, and Bitcoin. The analysis examines whether historical market patterns identified by Samuel Benner in 1875 continue to hold predictive power in contemporary financial markets.

## Research Question

Does the Benner Cycle theory accurately predict market panic years and subsequent "melt-up" periods across different financial markets and time periods?

## Data Sources

The project analyzes historical financial data from three major markets:

- **S&P 500**: Historical data from 1927 to present
- **FTSE 100**: Historical data from 1990 to present  
- **Bitcoin (BTC-USD)**: Historical data from 2014 to present

All data is retrieved using the yfinance library, which provides access to Yahoo Finance historical market data.

## Methodology

### 1. Data Ingestion and Cleaning
- Download historical price data for all three markets
- Handle multi-index columns from yfinance
- Remove timezone information for consistency
- Forward-fill missing values where appropriate

### 2. Exploratory Data Analysis (EDA)
- Generate missing value heatmaps to assess data quality
- Calculate correlation matrices between different markets
- Visualize data completeness across time periods

### 3. Statistical Validation
- Identify Benner Cycle panic years: 1927, 1945, 1965, 1983, 1999, 2019
- Calculate annual returns for S&P 500
- Compare mean returns during panic years vs. normal years
- Test the "melt-up" hypothesis

### 4. Visualization
- Create interactive time series plots using Plotly
- Mark historical crash events (1929 Crash, Black Monday 1987, COVID-19 2020)
- Highlight maximum drawdown periods
- Overlay Benner Cycle panic and sell zones
- Use logarithmic scale for better visualization across large price ranges

## Key Findings

The statistical analysis reveals:
- **Panic Cycle Mean Return**: 21.09% (supporting the "melt-up" theory)
- **Normal Cycle Mean Return**: 7.40%

This suggests that years identified as "panic years" by the Benner Cycle show significantly higher average returns, supporting the hypothesis that markets tend to experience strong rallies following panic periods.

## Requirements

### Python Libraries
```
plotly
yfinance
pandas
matplotlib
seaborn
datetime
```

### Installation
```bash
pip install plotly yfinance pandas matplotlib seaborn
```

## Usage

1. Open the Jupyter notebook `DMV_final.ipynb`
2. Run all cells sequentially
3. The notebook will:
   - Download the latest market data
   - Perform exploratory data analysis
   - Generate statistical validation results
   - Create interactive visualizations

The final visualization is an interactive Plotly chart showing:
- Historical price movements across all three markets
- Benner Cycle panic zones (highlighted in red)
- Benner Cycle sell zones (highlighted in orange)
- Major market crash events
- Maximum drawdown periods

## Project Structure

```
dmv_project/
├── DMV_final.ipynb                          # Main analysis notebook
├── The Immutable Rhythm_... .pdf            # Project documentation
└── README.md                                # This file
```

## Technical Notes

- The visualization uses a logarithmic y-axis scale to accommodate the wide range of prices across different assets
- The default view shows data from 1998 to present, but includes a range slider to explore the full historical period back to 1927
- All timestamps are timezone-naive to ensure compatibility with Plotly
- The chart uses "x unified" hover mode for easier comparison across markets

## Limitations

- Bitcoin data is only available from 2014 onwards
- FTSE 100 data begins in 1990
- The Benner Cycle was developed for agricultural commodities and may not directly translate to modern financial markets
- Past performance does not guarantee future results

## Author

Assignment submission for Masters program, DCU

## References

- Benner, S. (1875). Benner's Prophecies of Future Ups and Downs in Prices
- Yahoo Finance for historical market data
- Plotly for interactive visualizations
