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

Completed forecast evaluations: 16
Mean absolute forecast error: 13.25%

## Vedanta Iron & Steel (VISL.NS)
- Quantity: 1000.0
- Purchase price: 31.84
- Current price: 22.25
- Current P/L: ₹-9590.00
- First forecast horizon at/above purchase price: Unavailable: insufficient history

- 3M: N/A — Insufficient history for target_3M: 6 labelled rows < 80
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
- Current price: 17.729999542236328
- Current P/L: ₹-5267.68
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.65 | model=historical_median | error band=±20.21%
- 6M: ₹17.27 | model=historical_median | error band=±14.98%
- 9M: ₹16.88 | model=historical_median | error band=±23.03%
- 12M: ₹19.73 | model=extra_trees | error band=±21.57%
- 18M: ₹13.85 | model=historical_median | error band=±21.98%
- 24M: ₹20.94 | model=extra_trees | error band=±15.78%
- 36M: ₹31.63 | model=hist | error band=±13.69%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1244.0
- Current P/L: ₹-1071.46
- First forecast horizon at/above purchase price: 9M

- 3M: ₹1263.34 | model=historical_median | error band=±13.20%
- 6M: ₹1284.97 | model=historical_median | error band=±21.97%
- 9M: ₹1372.58 | model=extra_trees | error band=±19.02%
- 12M: ₹1577.35 | model=hist | error band=±26.03%
- 18M: ₹1418.81 | model=hist | error band=±33.73%
- 24M: ₹1502.65 | model=extra_trees | error band=±37.69%
- 36M: ₹2213.90 | model=historical_median | error band=±43.13%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 318.0
- Current P/L: ₹-1278.68
- First forecast horizon at/above purchase price: 18M

- 3M: ₹331.35 | model=historical_median | error band=±15.08%
- 6M: ₹347.76 | model=historical_median | error band=±23.41%
- 9M: ₹347.54 | model=historical_median | error band=±19.87%
- 12M: ₹363.17 | model=historical_median | error band=±19.03%
- 18M: ₹422.91 | model=historical_median | error band=±22.96%
- 24M: ₹409.38 | model=historical_median | error band=±47.29%
- 36M: ₹493.76 | model=historical_median | error band=±56.68%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 115.83999633789062
- Current P/L: ₹-3031.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹103.15 | model=extra_trees | error band=±6.88%
- 6M: ₹100.67 | model=historical_median | error band=±9.04%
- 9M: ₹84.26 | model=hist | error band=±2.31%
- 12M: ₹79.99 | model=extra_trees | error band=±2.65%
- 18M: ₹70.09 | model=hist | error band=±3.88%
- 24M: ₹68.70 | model=hist | error band=±7.37%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 77.4000015258789
- Current P/L: ₹-2662.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹72.00 | model=hist | error band=±12.89%
- 6M: ₹66.60 | model=hist | error band=±28.16%
- 9M: ₹66.25 | model=hist | error band=±59.58%
- 12M: ₹79.51 | model=hist | error band=±74.04%
- 18M: ₹138.13 | model=historical_median | error band=±205.32%
- 24M: ₹141.39 | model=hist | error band=±56.06%
- 36M: ₹672.89 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 327.0
- Current P/L: ₹-7752.50
- First forecast horizon at/above purchase price: 24M

- 3M: ₹326.69 | model=historical_median | error band=±13.46%
- 6M: ₹334.06 | model=historical_median | error band=±17.04%
- 9M: ₹328.87 | model=historical_median | error band=±14.33%
- 12M: ₹327.79 | model=historical_median | error band=±15.41%
- 18M: ₹428.57 | model=historical_median | error band=±38.93%
- 24M: ₹538.36 | model=historical_median | error band=±80.35%
- 36M: ₹615.89 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 187.6999969482422
- Current P/L: ₹-10078.10
- First forecast horizon at/above purchase price: 24M

- 3M: ₹191.75 | model=extra_trees | error band=±8.94%
- 6M: ₹189.87 | model=extra_trees | error band=±21.50%
- 9M: ₹170.76 | model=extra_trees | error band=±27.80%
- 12M: ₹176.98 | model=extra_trees | error band=±24.82%
- 18M: ₹189.69 | model=hist | error band=±24.68%
- 24M: ₹231.98 | model=historical_median | error band=±49.99%
- 36M: ₹260.13 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 81.77999877929688
- Current P/L: ₹-10491.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹91.03 | model=extra_trees | error band=±18.12%
- 6M: ₹79.73 | model=extra_trees | error band=±16.41%
- 9M: ₹75.20 | model=extra_trees | error band=±26.21%
- 12M: ₹70.24 | model=extra_trees | error band=±40.49%
- 18M: ₹60.89 | model=hist | error band=±38.65%
- 24M: ₹82.56 | model=hist | error band=±66.34%
- 36M: ₹162.22 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 29.899999618530277
- Current P/L: ₹-59056.76
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹25.28 | model=historical_median | error band=±12.07%
- 6M: ₹24.39 | model=historical_median | error band=±15.61%
- 9M: ₹16.15 | model=hist | error band=±8.95%
- 12M: ₹20.86 | model=extra_trees | error band=±4.70%
- 18M: ₹16.05 | model=hist | error band=±2.92%
- 24M: N/A — Insufficient history for target_24M: 24 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 156.14999389648438
- Current P/L: ₹-9842.70
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹155.68 | model=historical_median | error band=±20.75%
- 6M: ₹147.38 | model=extra_trees | error band=±16.02%
- 9M: ₹157.16 | model=historical_median | error band=±22.64%
- 12M: ₹158.05 | model=historical_median | error band=±23.12%
- 18M: ₹170.42 | model=historical_median | error band=±23.90%
- 24M: ₹219.35 | model=extra_trees | error band=±29.58%
- 36M: ₹241.20 | model=historical_median | error band=±42.94%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 53.470001220703125
- Current P/L: ₹-3887.25
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹51.10 | model=extra_trees | error band=±17.32%
- 6M: ₹51.68 | model=historical_median | error band=±29.42%
- 9M: ₹51.79 | model=historical_median | error band=±35.31%
- 12M: ₹53.48 | model=historical_median | error band=±42.65%
- 18M: ₹60.47 | model=historical_median | error band=±63.48%
- 24M: ₹68.47 | model=historical_median | error band=±88.09%
- 36M: ₹93.56 | model=historical_median | error band=±95.17%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 15.800000190734863
- Current P/L: ₹-54472.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹14.58 | model=historical_median | error band=±26.45%
- 6M: ₹15.42 | model=historical_median | error band=±27.39%
- 9M: ₹13.90 | model=historical_median | error band=±42.49%
- 12M: ₹23.76 | model=extra_trees | error band=±54.87%
- 18M: ₹17.46 | model=historical_median | error band=±89.51%
- 24M: ₹24.78 | model=hist | error band=±103.56%
- 36M: ₹37.32 | model=historical_median | error band=±146.79%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 436.5
- Current P/L: ₹-29103.10
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹406.70 | model=extra_trees | error band=±10.50%
- 6M: ₹421.68 | model=historical_median | error band=±21.31%
- 9M: ₹418.08 | model=historical_median | error band=±32.40%
- 12M: ₹481.55 | model=historical_median | error band=±48.64%
- 18M: ₹549.14 | model=historical_median | error band=±68.18%
- 24M: ₹521.89 | model=historical_median | error band=±70.90%
- 36M: ₹761.76 | model=extra_trees | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 3.2799999713897705
- Current P/L: ₹-8615.20
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹3.13 | model=historical_median | error band=±15.24%
- 6M: ₹3.19 | model=historical_median | error band=±21.60%
- 9M: ₹2.18 | model=hist | error band=±54.31%
- 12M: ₹3.27 | model=hist | error band=±49.47%
- 18M: ₹3.51 | model=historical_median | error band=±55.81%
- 24M: ₹3.89 | model=historical_median | error band=±65.43%
- 36M: ₹3.13 | model=historical_median | error band=±61.15%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
