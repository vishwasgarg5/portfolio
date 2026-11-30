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
- Current price: 24.290000915527344
- Current P/L: ₹-7550.00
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
- Current price: 17.799999237060547
- Current P/L: ₹-5204.54
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.73 | model=historical_median | error band=±20.21%
- 6M: ₹17.45 | model=historical_median | error band=±14.97%
- 9M: ₹16.98 | model=historical_median | error band=±23.03%
- 12M: ₹18.99 | model=extra_trees | error band=±21.51%
- 18M: ₹13.76 | model=historical_median | error band=±22.13%
- 24M: ₹21.74 | model=extra_trees | error band=±13.31%
- 36M: ₹31.45 | model=hist | error band=±16.30%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1382.5999755859375
- Current P/L: ₹730.34
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1405.37 | model=historical_median | error band=±13.20%
- 6M: ₹1431.29 | model=historical_median | error band=±21.97%
- 9M: ₹1322.11 | model=extra_trees | error band=±19.16%
- 12M: ₹1384.70 | model=hist | error band=±26.03%
- 18M: ₹1472.44 | model=hist | error band=±33.73%
- 24M: ₹1494.96 | model=extra_trees | error band=±37.62%
- 36M: ₹2476.85 | model=historical_median | error band=±43.53%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 319.75
- Current P/L: ₹-1233.18
- First forecast horizon at/above purchase price: 12M

- 3M: ₹327.67 | model=historical_median | error band=±15.08%
- 6M: ₹344.66 | model=historical_median | error band=±23.64%
- 9M: ₹350.31 | model=historical_median | error band=±19.87%
- 12M: ₹367.78 | model=historical_median | error band=±19.03%
- 18M: ₹422.42 | model=historical_median | error band=±28.07%
- 24M: ₹422.77 | model=historical_median | error band=±49.52%
- 36M: ₹494.36 | model=historical_median | error band=±57.16%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 125.58999633789062
- Current P/L: ₹381.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹105.63 | model=hist | error band=±5.99%
- 6M: ₹109.77 | model=hist | error band=±8.98%
- 9M: ₹85.50 | model=hist | error band=±2.25%
- 12M: ₹93.24 | model=historical_median | error band=±2.65%
- 18M: ₹79.65 | model=hist | error band=±3.88%
- 24M: ₹72.85 | model=extra_trees | error band=±7.16%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 82.25
- Current P/L: ₹-1692.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹66.07 | model=hist | error band=±12.89%
- 6M: ₹64.49 | model=hist | error band=±30.77%
- 9M: ₹54.94 | model=hist | error band=±59.58%
- 12M: ₹66.04 | model=hist | error band=±74.04%
- 18M: ₹149.08 | model=historical_median | error band=±205.32%
- 24M: ₹143.14 | model=hist | error band=±56.58%
- 36M: ₹641.23 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 320.04998779296875
- Current P/L: ₹-8239.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹319.93 | model=historical_median | error band=±13.46%
- 6M: ₹327.70 | model=historical_median | error band=±17.04%
- 9M: ₹322.51 | model=historical_median | error band=±14.33%
- 12M: ₹324.65 | model=historical_median | error band=±17.45%
- 18M: ₹428.58 | model=historical_median | error band=±43.39%
- 24M: ₹525.90 | model=historical_median | error band=±79.04%
- 36M: ₹705.50 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 192.1000061035156
- Current P/L: ₹-8714.10
- First forecast horizon at/above purchase price: 24M

- 3M: ₹197.71 | model=extra_trees | error band=±8.94%
- 6M: ₹192.81 | model=extra_trees | error band=±21.50%
- 9M: ₹180.78 | model=extra_trees | error band=±27.74%
- 12M: ₹178.79 | model=extra_trees | error band=±24.50%
- 18M: ₹201.55 | model=hist | error band=±29.78%
- 24M: ₹249.70 | model=historical_median | error band=±45.45%
- 36M: ₹267.01 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 78.0
- Current P/L: ₹-11625.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹77.93 | model=historical_median | error band=±18.12%
- 6M: ₹83.00 | model=extra_trees | error band=±16.41%
- 9M: ₹72.50 | model=extra_trees | error band=±26.21%
- 12M: ₹75.62 | model=extra_trees | error band=±40.49%
- 18M: ₹93.23 | model=historical_median | error band=±38.65%
- 24M: ₹94.53 | model=hist | error band=±66.34%
- 36M: ₹156.08 | model=historical_median | error band=±106.12%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 32.040000915527344
- Current P/L: ₹-52974.88
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹26.89 | model=historical_median | error band=±12.25%
- 6M: ₹26.24 | model=extra_trees | error band=±15.53%
- 9M: ₹20.25 | model=hist | error band=±9.69%
- 12M: ₹23.65 | model=extra_trees | error band=±4.71%
- 18M: ₹16.82 | model=hist | error band=±3.83%
- 24M: N/A — Insufficient history for target_24M: 10 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 176.6300048828125
- Current P/L: ₹-8081.42
- First forecast horizon at/above purchase price: 24M

- 3M: ₹175.89 | model=historical_median | error band=±20.75%
- 6M: ₹173.27 | model=extra_trees | error band=±16.02%
- 9M: ₹180.79 | model=historical_median | error band=±23.03%
- 12M: ₹180.21 | model=historical_median | error band=±23.01%
- 18M: ₹194.23 | model=historical_median | error band=±26.32%
- 24M: ₹371.25 | model=extra_trees | error band=±38.36%
- 36M: ₹249.15 | model=historical_median | error band=±40.51%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 55.04999923706055
- Current P/L: ₹-3771.91
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹53.99 | model=extra_trees | error band=±17.32%
- 6M: ₹53.27 | model=historical_median | error band=±29.42%
- 9M: ₹53.42 | model=historical_median | error band=±35.31%
- 12M: ₹55.22 | model=historical_median | error band=±42.65%
- 18M: ₹62.25 | model=historical_median | error band=±66.42%
- 24M: ₹71.79 | model=historical_median | error band=±86.22%
- 36M: ₹97.41 | model=historical_median | error band=±95.50%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.110000610351562
- Current P/L: ₹-51525.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹15.79 | model=historical_median | error band=±26.45%
- 6M: ₹16.60 | model=historical_median | error band=±27.38%
- 9M: ₹15.02 | model=historical_median | error band=±42.49%
- 12M: ₹17.20 | model=historical_median | error band=±61.50%
- 18M: ₹19.95 | model=historical_median | error band=±129.47%
- 24M: ₹33.42 | model=hist | error band=±99.85%
- 36M: ₹40.65 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 458.6499938964844
- Current P/L: ₹-27751.95
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹463.99 | model=extra_trees | error band=±10.52%
- 6M: ₹444.44 | model=historical_median | error band=±21.31%
- 9M: ₹442.81 | model=historical_median | error band=±32.40%
- 12M: ₹510.32 | model=historical_median | error band=±48.64%
- 18M: ₹581.94 | model=historical_median | error band=±68.18%
- 24M: ₹552.37 | model=historical_median | error band=±65.73%
- 36M: ₹624.13 | model=hist | error band=±114.35%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.789999961853027
- Current P/L: ₹-7136.91
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.54 | model=historical_median | error band=±15.24%
- 6M: ₹4.68 | model=historical_median | error band=±21.60%
- 9M: ₹3.24 | model=extra_trees | error band=±54.31%
- 12M: ₹3.29 | model=hist | error band=±49.47%
- 18M: ₹5.23 | model=historical_median | error band=±55.81%
- 24M: ₹5.57 | model=historical_median | error band=±65.43%
- 36M: ₹4.47 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
