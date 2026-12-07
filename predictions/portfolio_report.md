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
- Current price: 24.399999618530277
- Current P/L: ₹-7440.00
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
- Current price: 17.600000381469727
- Current P/L: ₹-5384.94
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.53 | model=historical_median | error band=±20.21%
- 6M: ₹17.23 | model=historical_median | error band=±14.97%
- 9M: ₹16.77 | model=historical_median | error band=±23.03%
- 12M: ₹18.77 | model=extra_trees | error band=±21.67%
- 18M: ₹13.61 | model=historical_median | error band=±21.96%
- 24M: ₹21.84 | model=extra_trees | error band=±12.97%
- 36M: ₹31.21 | model=hist | error band=±16.62%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1341.5999755859375
- Current P/L: ₹197.34
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1363.37 | model=historical_median | error band=±13.20%
- 6M: ₹1387.82 | model=historical_median | error band=±21.97%
- 9M: ₹1297.83 | model=extra_trees | error band=±18.98%
- 12M: ₹1329.07 | model=hist | error band=±26.03%
- 18M: ₹1266.23 | model=hist | error band=±33.73%
- 24M: ₹1399.00 | model=extra_trees | error band=±37.53%
- 36M: ₹2399.13 | model=historical_median | error band=±43.26%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 322.0
- Current P/L: ₹-1174.68
- First forecast horizon at/above purchase price: 12M

- 3M: ₹336.30 | model=historical_median | error band=±15.08%
- 6M: ₹352.31 | model=historical_median | error band=±23.41%
- 9M: ₹352.44 | model=historical_median | error band=±19.87%
- 12M: ₹370.13 | model=historical_median | error band=±19.03%
- 18M: ₹426.23 | model=historical_median | error band=±28.07%
- 24M: ₹427.01 | model=historical_median | error band=±49.52%
- 36M: ₹496.37 | model=historical_median | error band=±56.64%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 124.54000091552734
- Current P/L: ₹14.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹106.79 | model=extra_trees | error band=±5.99%
- 6M: ₹95.74 | model=hist | error band=±9.02%
- 9M: ₹85.98 | model=hist | error band=±2.22%
- 12M: ₹92.51 | model=historical_median | error band=±2.65%
- 18M: ₹76.34 | model=hist | error band=±3.88%
- 24M: ₹71.24 | model=hist | error band=±7.88%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 79.56999969482422
- Current P/L: ₹-2228.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹69.41 | model=hist | error band=±12.89%
- 6M: ₹75.58 | model=historical_median | error band=±28.16%
- 9M: ₹59.93 | model=hist | error band=±59.58%
- 12M: ₹62.03 | model=hist | error band=±74.04%
- 18M: ₹143.44 | model=historical_median | error band=±205.32%
- 24M: ₹177.08 | model=hist | error band=±56.25%
- 36M: ₹678.25 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 323.0
- Current P/L: ₹-8032.50
- First forecast horizon at/above purchase price: 24M

- 3M: ₹322.72 | model=historical_median | error band=±13.46%
- 6M: ₹330.23 | model=historical_median | error band=±17.04%
- 9M: ₹325.11 | model=historical_median | error band=±14.33%
- 12M: ₹327.27 | model=historical_median | error band=±17.45%
- 18M: ₹432.24 | model=historical_median | error band=±43.39%
- 24M: ₹530.88 | model=historical_median | error band=±79.04%
- 36M: ₹657.88 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 195.4900054931641
- Current P/L: ₹-7663.20
- First forecast horizon at/above purchase price: 24M

- 3M: ₹202.11 | model=extra_trees | error band=±8.94%
- 6M: ₹208.09 | model=extra_trees | error band=±21.50%
- 9M: ₹188.61 | model=extra_trees | error band=±27.80%
- 12M: ₹190.93 | model=extra_trees | error band=±24.67%
- 18M: ₹205.85 | model=hist | error band=±29.78%
- 24M: ₹254.51 | model=historical_median | error band=±45.45%
- 36M: ₹271.45 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 78.5199966430664
- Current P/L: ₹-11469.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹83.56 | model=extra_trees | error band=±18.12%
- 6M: ₹80.92 | model=extra_trees | error band=±16.41%
- 9M: ₹71.06 | model=extra_trees | error band=±26.21%
- 12M: ₹70.94 | model=extra_trees | error band=±40.49%
- 18M: ₹44.75 | model=hist | error band=±38.65%
- 24M: ₹83.61 | model=hist | error band=±66.34%
- 36M: ₹156.54 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 34.11000061035156
- Current P/L: ₹-47091.94
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹28.72 | model=historical_median | error band=±12.31%
- 6M: ₹23.53 | model=hist | error band=±15.52%
- 9M: ₹19.41 | model=hist | error band=±9.69%
- 12M: ₹22.50 | model=extra_trees | error band=±4.67%
- 18M: ₹18.00 | model=hist | error band=±3.73%
- 24M: N/A — Insufficient history for target_24M: 15 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 170.0800018310547
- Current P/L: ₹-8644.72
- First forecast horizon at/above purchase price: 24M

- 3M: ₹169.43 | model=historical_median | error band=±20.75%
- 6M: ₹163.62 | model=extra_trees | error band=±16.02%
- 9M: ₹174.31 | model=historical_median | error band=±23.58%
- 12M: ₹172.74 | model=historical_median | error band=±22.97%
- 18M: ₹187.34 | model=historical_median | error band=±26.28%
- 24M: ₹306.81 | model=extra_trees | error band=±37.81%
- 36M: ₹248.28 | model=historical_median | error band=±42.83%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 54.11000061035156
- Current P/L: ₹-3840.53
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹53.69 | model=extra_trees | error band=±17.32%
- 6M: ₹52.34 | model=historical_median | error band=±29.42%
- 9M: ₹52.46 | model=historical_median | error band=±35.31%
- 12M: ₹54.20 | model=historical_median | error band=±42.65%
- 18M: ₹61.19 | model=historical_median | error band=±60.32%
- 24M: ₹69.14 | model=historical_median | error band=±86.22%
- 36M: ₹95.81 | model=historical_median | error band=±96.15%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.440000534057617
- Current P/L: ₹-50782.50
- First forecast horizon at/above purchase price: 36M

- 3M: ₹16.09 | model=historical_median | error band=±26.45%
- 6M: ₹16.97 | model=historical_median | error band=±27.41%
- 9M: ₹15.32 | model=historical_median | error band=±42.49%
- 12M: ₹25.90 | model=extra_trees | error band=±61.50%
- 18M: ₹20.60 | model=historical_median | error band=±129.59%
- 24M: ₹25.42 | model=hist | error band=±99.85%
- 36M: ₹41.49 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 445.1499938964844
- Current P/L: ₹-28575.45
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹432.67 | model=extra_trees | error band=±10.52%
- 6M: ₹431.11 | model=historical_median | error band=±21.31%
- 9M: ₹428.14 | model=historical_median | error band=±32.40%
- 12M: ₹494.25 | model=historical_median | error band=±48.64%
- 18M: ₹563.65 | model=historical_median | error band=±68.18%
- 24M: ₹533.94 | model=historical_median | error band=±65.73%
- 36M: ₹894.90 | model=extra_trees | error band=±114.35%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.599999904632568
- Current P/L: ₹-7322.92
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.37 | model=historical_median | error band=±15.24%
- 6M: ₹4.50 | model=historical_median | error band=±21.60%
- 9M: ₹3.17 | model=extra_trees | error band=±54.31%
- 12M: ₹4.22 | model=hist | error band=±49.47%
- 18M: ₹5.00 | model=historical_median | error band=±55.81%
- 24M: ₹5.35 | model=historical_median | error band=±65.43%
- 36M: ₹4.31 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
