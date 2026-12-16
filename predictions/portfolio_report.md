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

Completed forecast evaluations: 2
Mean absolute forecast error: 23.73%

## Vedanta Iron & Steel (VISL.NS)
- Quantity: 1000.0
- Purchase price: 31.84
- Current price: 23.06999969482422
- Current P/L: ₹-8770.00
- First forecast horizon at/above purchase price: Unavailable: insufficient history

- 3M: N/A — Insufficient history for target_3M: 5 labelled rows < 80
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
- Current price: 17.829999923706055
- Current P/L: ₹-5177.48
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.75 | model=historical_median | error band=±20.21%
- 6M: ₹17.42 | model=historical_median | error band=±14.98%
- 9M: ₹16.97 | model=historical_median | error band=±23.03%
- 12M: ₹20.05 | model=extra_trees | error band=±21.68%
- 18M: ₹13.91 | model=historical_median | error band=±22.08%
- 24M: ₹21.19 | model=extra_trees | error band=±15.14%
- 36M: ₹31.57 | model=hist | error band=±12.58%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1261.4000244140625
- Current P/L: ₹-845.26
- First forecast horizon at/above purchase price: 9M

- 3M: ₹1281.10 | model=historical_median | error band=±13.20%
- 6M: ₹1303.53 | model=historical_median | error band=±21.97%
- 9M: ₹1367.98 | model=extra_trees | error band=±19.02%
- 12M: ₹1502.11 | model=hist | error band=±26.03%
- 18M: ₹1359.62 | model=hist | error band=±33.73%
- 24M: ₹1518.25 | model=extra_trees | error band=±37.53%
- 36M: ₹2244.74 | model=historical_median | error band=±43.22%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 317.70001220703125
- Current P/L: ₹-1286.48
- First forecast horizon at/above purchase price: 18M

- 3M: ₹325.40 | model=historical_median | error band=±15.08%
- 6M: ₹347.43 | model=historical_median | error band=±23.41%
- 9M: ₹347.22 | model=historical_median | error band=±19.87%
- 12M: ₹364.31 | model=historical_median | error band=±19.03%
- 18M: ₹422.50 | model=historical_median | error band=±28.07%
- 24M: ₹408.72 | model=historical_median | error band=±47.29%
- 36M: ₹493.45 | model=historical_median | error band=±57.52%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 117.55999755859376
- Current P/L: ₹-2429.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹103.79 | model=extra_trees | error band=±6.72%
- 6M: ₹102.06 | model=historical_median | error band=±9.01%
- 9M: ₹81.94 | model=hist | error band=±2.31%
- 12M: ₹80.62 | model=extra_trees | error band=±2.65%
- 18M: ₹70.70 | model=hist | error band=±3.88%
- 24M: ₹69.02 | model=hist | error band=±7.34%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 77.9000015258789
- Current P/L: ₹-2562.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹71.35 | model=hist | error band=±12.89%
- 6M: ₹69.28 | model=hist | error band=±29.55%
- 9M: ₹71.79 | model=hist | error band=±59.58%
- 12M: ₹77.67 | model=hist | error band=±74.04%
- 18M: ₹139.17 | model=historical_median | error band=±205.32%
- 24M: ₹102.21 | model=hist | error band=±56.97%
- 36M: ₹676.37 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 325.6000061035156
- Current P/L: ₹-7850.50
- First forecast horizon at/above purchase price: 24M

- 3M: ₹325.30 | model=historical_median | error band=±13.46%
- 6M: ₹332.67 | model=historical_median | error band=±17.04%
- 9M: ₹327.46 | model=historical_median | error band=±14.33%
- 12M: ₹328.34 | model=historical_median | error band=±17.45%
- 18M: ₹435.64 | model=historical_median | error band=±43.39%
- 24M: ₹535.45 | model=historical_median | error band=±80.35%
- 36M: ₹620.53 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 192.0500030517578
- Current P/L: ₹-8729.60
- First forecast horizon at/above purchase price: 24M

- 3M: ₹194.38 | model=extra_trees | error band=±8.94%
- 6M: ₹197.63 | model=extra_trees | error band=±21.50%
- 9M: ₹179.80 | model=extra_trees | error band=±27.50%
- 12M: ₹190.63 | model=extra_trees | error band=±24.31%
- 18M: ₹202.76 | model=hist | error band=±29.78%
- 24M: ₹237.45 | model=historical_median | error band=±49.99%
- 36M: ₹266.16 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 79.0999984741211
- Current P/L: ₹-11295.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹89.85 | model=extra_trees | error band=±18.12%
- 6M: ₹80.38 | model=extra_trees | error band=±16.41%
- 9M: ₹74.44 | model=extra_trees | error band=±26.21%
- 12M: ₹72.27 | model=extra_trees | error band=±40.49%
- 18M: ₹54.56 | model=hist | error band=±38.65%
- 24M: ₹82.48 | model=hist | error band=±66.34%
- 36M: ₹156.95 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 30.690000534057617
- Current P/L: ₹-56811.58
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹25.94 | model=historical_median | error band=±12.25%
- 6M: ₹25.03 | model=historical_median | error band=±15.61%
- 9M: ₹16.24 | model=hist | error band=±8.95%
- 12M: ₹21.48 | model=extra_trees | error band=±4.71%
- 18M: ₹16.36 | model=hist | error band=±2.97%
- 24M: N/A — Insufficient history for target_24M: 23 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 157.4499969482422
- Current P/L: ₹-9730.90
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹156.94 | model=historical_median | error band=±20.75%
- 6M: ₹149.74 | model=extra_trees | error band=±16.02%
- 9M: ₹160.99 | model=historical_median | error band=±24.37%
- 12M: ₹159.99 | model=historical_median | error band=±23.19%
- 18M: ₹173.71 | model=historical_median | error band=±26.28%
- 24M: ₹218.35 | model=extra_trees | error band=±28.42%
- 36M: ₹245.38 | model=historical_median | error band=±41.79%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 53.86000061035156
- Current P/L: ₹-3858.78
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹52.47 | model=extra_trees | error band=±17.32%
- 6M: ₹52.07 | model=historical_median | error band=±29.42%
- 9M: ₹52.17 | model=historical_median | error band=±35.31%
- 12M: ₹53.89 | model=historical_median | error band=±42.65%
- 18M: ₹60.91 | model=historical_median | error band=±66.42%
- 24M: ₹68.97 | model=historical_median | error band=±88.09%
- 36M: ₹94.20 | model=historical_median | error band=±96.23%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 16.09000015258789
- Current P/L: ₹-53820.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹14.85 | model=historical_median | error band=±26.45%
- 6M: ₹15.69 | model=historical_median | error band=±27.32%
- 9M: ₹14.15 | model=historical_median | error band=±42.49%
- 12M: ₹23.08 | model=extra_trees | error band=±61.50%
- 18M: ₹18.97 | model=historical_median | error band=±129.60%
- 24M: ₹19.72 | model=hist | error band=±103.56%
- 36M: ₹38.01 | model=historical_median | error band=±146.79%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 440.3999938964844
- Current P/L: ₹-28865.20
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹419.64 | model=extra_trees | error band=±10.52%
- 6M: ₹425.50 | model=historical_median | error band=±21.31%
- 9M: ₹422.09 | model=historical_median | error band=±32.40%
- 12M: ₹486.39 | model=historical_median | error band=±48.64%
- 18M: ₹554.50 | model=historical_median | error band=±68.18%
- 24M: ₹526.67 | model=historical_median | error band=±70.90%
- 36M: ₹901.91 | model=hist | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 3.5199999809265137
- Current P/L: ₹-8380.24
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹3.34 | model=historical_median | error band=±15.24%
- 6M: ₹3.43 | model=historical_median | error band=±21.60%
- 9M: ₹2.36 | model=hist | error band=±54.31%
- 12M: ₹3.09 | model=extra_trees | error band=±49.47%
- 18M: ₹3.76 | model=historical_median | error band=±55.81%
- 24M: ₹4.17 | model=historical_median | error band=±65.43%
- 36M: ₹3.36 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
