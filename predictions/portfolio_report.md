# Portfolio forecast report

Models retrain from the latest market history on every scheduled run.
The selected model is chosen using chronological holdout error, with a zero-return baseline included.
Forecast calibration uses completed real forecast errors for the same stock/horizon when available, then walk-forward errors.
Error bands are empirical historical-error bands, not guarantees.
Averaging plans require medium/high model confidence, validation MAE <= 20%, error band <= 30%, a conservative lower-forecast profit check, and no severe 20-day deterioration.
Portfolio-wide additional averaging capital is capped at 20% of configured invested cost; each stock is capped at 50%.
Forecast horizons marked unavailable have insufficient labelled historical data and are not treated as failed forecasts.
The first forecast horizon is a model checkpoint, not a guaranteed date.
Averaging scenarios are mathematical cost-basis calculations. The profit-signal table is a model-generated scenario, not a guarantee or personalized financial advice.

## Vedanta Iron & Steel (VISL.NS)
- Quantity: 1000.0
- Purchase price: 31.84
- Current price: 23.84000015258789
- Current P/L: ₹-8000.00
- First forecast horizon at/above purchase price: Unavailable: insufficient history

- 3M: N/A — Insufficient history for target_3M: 0 labelled rows < 80
- 6M: N/A — Insufficient history for target_6M: 0 labelled rows < 80
- 9M: N/A — Insufficient history for target_9M: 0 labelled rows < 80
- 12M: N/A — Insufficient history for target_12M: 0 labelled rows < 80
- 18M: N/A — Insufficient history for target_18M: 0 labelled rows < 80
- 24M: N/A — Insufficient history for target_24M: 0 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Yes Bank (YESBANK.NS)
- Quantity: 902.0
- Purchase price: 23.57
- Current price: 17.559999465942383
- Current P/L: ₹-5421.02
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.49 | model=historical_median | error band=±20.21%
- 6M: ₹17.14 | model=historical_median | error band=±14.97%
- 9M: ₹16.74 | model=historical_median | error band=±23.03%
- 12M: ₹18.86 | model=extra_trees | error band=±21.63%
- 18M: ₹13.59 | model=historical_median | error band=±21.87%
- 24M: ₹22.16 | model=extra_trees | error band=±13.20%
- 36M: ₹31.03 | model=hist | error band=±16.59%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1348.0999755859375
- Current P/L: ₹281.84
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1370.12 | model=historical_median | error band=±13.20%
- 6M: ₹1395.01 | model=historical_median | error band=±21.97%
- 9M: ₹1291.96 | model=extra_trees | error band=±19.03%
- 12M: ₹1260.16 | model=hist | error band=±26.03%
- 18M: ₹1278.70 | model=hist | error band=±33.73%
- 24M: ₹1369.89 | model=extra_trees | error band=±37.52%
- 36M: ₹2412.11 | model=historical_median | error band=±43.11%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 327.04998779296875
- Current P/L: ₹-1043.38
- First forecast horizon at/above purchase price: 12M

- 3M: ₹335.12 | model=historical_median | error band=±15.08%
- 6M: ₹352.55 | model=historical_median | error band=±23.64%
- 9M: ₹358.10 | model=historical_median | error band=±19.87%
- 12M: ₹376.09 | model=historical_median | error band=±19.03%
- 18M: ₹432.67 | model=historical_median | error band=±28.07%
- 24M: ₹433.55 | model=historical_median | error band=±49.52%
- 36M: ₹505.56 | model=historical_median | error band=±56.53%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 124.0
- Current P/L: ₹-175.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹98.49 | model=hist | error band=±5.99%
- 6M: ₹95.21 | model=hist | error band=±9.08%
- 9M: ₹89.86 | model=hist | error band=±2.24%
- 12M: ₹92.10 | model=historical_median | error band=±2.65%
- 18M: ₹80.70 | model=hist | error band=±3.88%
- 24M: ₹72.58 | model=extra_trees | error band=±7.99%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 80.19000244140625
- Current P/L: ₹-2104.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹68.79 | model=hist | error band=±12.89%
- 6M: ₹75.60 | model=historical_median | error band=±30.77%
- 9M: ₹57.50 | model=hist | error band=±59.58%
- 12M: ₹66.16 | model=hist | error band=±74.04%
- 18M: ₹144.92 | model=historical_median | error band=±205.32%
- 24M: ₹155.37 | model=hist | error band=±56.63%
- 36M: ₹641.15 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 326.54998779296875
- Current P/L: ₹-7784.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹326.33 | model=historical_median | error band=±13.46%
- 6M: ₹334.12 | model=historical_median | error band=±17.04%
- 9M: ₹328.80 | model=historical_median | error band=±14.33%
- 12M: ₹331.07 | model=historical_median | error band=±17.45%
- 18M: ₹437.28 | model=historical_median | error band=±43.39%
- 24M: ₹536.66 | model=historical_median | error band=±79.04%
- 36M: ₹661.17 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 191.6300048828125
- Current P/L: ₹-8859.80
- First forecast horizon at/above purchase price: 24M

- 3M: ₹197.94 | model=extra_trees | error band=±8.94%
- 6M: ₹202.87 | model=extra_trees | error band=±21.50%
- 9M: ₹188.21 | model=extra_trees | error band=±27.64%
- 12M: ₹179.96 | model=extra_trees | error band=±24.48%
- 18M: ₹212.81 | model=hist | error band=±29.78%
- 24M: ₹249.09 | model=historical_median | error band=±45.45%
- 36M: ₹266.14 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 81.94000244140625
- Current P/L: ₹-10443.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹81.86 | model=historical_median | error band=±18.12%
- 6M: ₹84.73 | model=extra_trees | error band=±16.41%
- 9M: ₹73.61 | model=extra_trees | error band=±26.21%
- 12M: ₹73.08 | model=extra_trees | error band=±40.49%
- 18M: ₹80.75 | model=hist | error band=±38.65%
- 24M: ₹137.53 | model=hist | error band=±66.34%
- 36M: ₹163.86 | model=historical_median | error band=±106.12%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 29.729999542236328
- Current P/L: ₹-59539.90
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹25.00 | model=historical_median | error band=±12.25%
- 6M: ₹25.15 | model=hist | error band=±15.61%
- 9M: ₹17.82 | model=hist | error band=±9.69%
- 12M: ₹22.32 | model=extra_trees | error band=±4.71%
- 18M: ₹16.66 | model=hist | error band=±3.22%
- 24M: N/A — Insufficient history for target_24M: 13 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 169.63999938964844
- Current P/L: ₹-8682.56
- First forecast horizon at/above purchase price: 24M

- 3M: ₹168.93 | model=historical_median | error band=±20.75%
- 6M: ₹169.79 | model=extra_trees | error band=±16.02%
- 9M: ₹173.50 | model=historical_median | error band=±23.01%
- 12M: ₹173.21 | model=historical_median | error band=±23.00%
- 18M: ₹184.83 | model=historical_median | error band=±23.68%
- 24M: ₹329.85 | model=extra_trees | error band=±38.29%
- 36M: ₹241.07 | model=historical_median | error band=±40.51%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 54.33000183105469
- Current P/L: ₹-3824.47
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹54.28 | model=extra_trees | error band=±17.32%
- 6M: ₹52.56 | model=historical_median | error band=±29.42%
- 9M: ₹52.69 | model=historical_median | error band=±35.31%
- 12M: ₹54.45 | model=historical_median | error band=±42.65%
- 18M: ₹61.44 | model=historical_median | error band=±66.42%
- 24M: ₹70.22 | model=historical_median | error band=±86.22%
- 36M: ₹96.19 | model=historical_median | error band=±95.23%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.420000076293945
- Current P/L: ₹-50827.50
- First forecast horizon at/above purchase price: 36M

- 3M: ₹16.07 | model=historical_median | error band=±26.45%
- 6M: ₹16.93 | model=historical_median | error band=±27.41%
- 9M: ₹15.30 | model=historical_median | error band=±42.49%
- 12M: ₹25.65 | model=extra_trees | error band=±61.50%
- 18M: ₹20.28 | model=historical_median | error band=±129.55%
- 24M: ₹31.15 | model=hist | error band=±99.85%
- 36M: ₹41.47 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 447.6499938964844
- Current P/L: ₹-28422.95
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹442.30 | model=extra_trees | error band=±10.50%
- 6M: ₹433.56 | model=historical_median | error band=±21.31%
- 9M: ₹430.98 | model=historical_median | error band=±32.40%
- 12M: ₹497.43 | model=historical_median | error band=±48.64%
- 18M: ₹567.43 | model=historical_median | error band=±68.18%
- 24M: ₹538.22 | model=historical_median | error band=±65.73%
- 36M: ₹552.95 | model=hist | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.699999809265137
- Current P/L: ₹-7225.02
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.46 | model=historical_median | error band=±15.24%
- 6M: ₹4.60 | model=historical_median | error band=±21.60%
- 9M: ₹3.48 | model=extra_trees | error band=±54.31%
- 12M: ₹3.54 | model=hist | error band=±49.47%
- 18M: ₹5.13 | model=historical_median | error band=±55.81%
- 24M: ₹5.47 | model=historical_median | error band=±65.43%
- 36M: ₹4.40 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
