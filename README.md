# econ3916-lab20-time-series

# Decomposing Economic Time Series

## Objective
I split U.S. retail sales into trend, seasonal and residual parts, tested real GDP for stationarity, and looked for structural breaks in GDP growth.

## Methodology
- Pulled FRED series with fredapi: U.S. retail sales, not seasonally adjusted (RSXFSN, 321 months), and real GDP (GDPC1, from 1990).
- Ran a classical multiplicative decomposition of retail sales with a 12-month centred moving average for the trend.
- Ran STL on log retail sales with outliers downweighted, and compared its residuals with the classical ones.
- Tested GDP for stationarity with ADF and KPSS, read the results with the 2x2 decision table, and repeated the tests after first-differencing.
- Found structural breaks in quarterly GDP growth with PELT (ruptures, rbf cost, penalty 1).
- Wrote a function, seasonal_index(), that rebuilds the classical seasonal factors with pandas, and used it to compare December in two decades.

## Key Findings
- The December seasonal factor was 1.1466, and the lowest month was February at 0.8886.
- The STL residual standard deviation was 0.0237, against 0.0204 for classical. STL leaves the 2020 shock in the residual instead of letting it bend the trend.
- The 2x2 table said non-stationary: difference it for GDP in levels, and stationary: model it as it is after first-differencing.
- PELT found four breaks in GDP growth, at 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01.
- December's seasonal factor was 1.1637 in 2000-2009 and 1.1274 in 2015-2024.
