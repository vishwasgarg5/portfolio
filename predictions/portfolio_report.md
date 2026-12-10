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
- Current price: 24.020000457763672
- Current P/L: ₹-7820.00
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
- Current price: 17.729999542236328
- Current P/L: ₹-5267.68
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.66 | model=historical_median | error band=±20.21%
- 6M: ₹17.35 | model=historical_median | error band=±14.95%
- 9M: ₹16.90 | model=historical_median | error band=±23.03%
- 12M: ₹18.73 | model=extra_trees | error band=±21.82%
- 18M: ₹13.77 | model=historical_median | error band=±21.84%
- 24M: ₹20.76 | model=extra_trees | error band=±13.36%
- 36M: ₹31.70 | model=hist | error band=±16.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1327.0999755859375
- Current P/L: ₹8.84
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1348.51 | model=historical_median | error band=±13.20%
- 6M: ₹1372.49 | model=historical_median | error band=±21.97%
- 9M: ₹1292.44 | model=extra_trees | error band=±18.98%
- 12M: ₹1420.86 | model=hist | error band=±26.03%
- 18M: ₹1319.69 | model=hist | error band=±33.73%
- 24M: ₹1401.27 | model=extra_trees | error band=±37.59%
- 36M: ₹2372.89 | model=historical_median | error band=±43.13%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 322.5
- Current P/L: ₹-1161.68
- First forecast horizon at/above purchase price: 12M

- 3M: ₹336.18 | model=historical_median | error band=±15.08%
- 6M: ₹347.62 | model=historical_median | error band=±23.64%
- 9M: ₹352.74 | model=historical_median | error band=±19.87%
- 12M: ₹370.43 | model=historical_median | error band=±19.03%
- 18M: ₹427.01 | model=historical_median | error band=±28.07%
- 24M: ₹428.78 | model=historical_median | error band=±49.44%
- 36M: ₹498.55 | model=historical_median | error band=±56.84%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 122.45999908447266
- Current P/L: ₹-714.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹103.25 | model=extra_trees | error band=±6.00%
- 6M: ₹94.38 | model=hist | error band=±9.04%
- 9M: ₹82.12 | model=hist | error band=±2.24%
- 12M: ₹91.18 | model=historical_median | error band=±2.65%
- 18M: ₹67.63 | model=hist | error band=±3.88%
- 24M: ₹71.07 | model=hist | error band=±7.94%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 79.94999694824219
- Current P/L: ₹-2152.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹70.37 | model=hist | error band=±12.89%
- 6M: ₹75.33 | model=historical_median | error band=±29.55%
- 9M: ₹58.22 | model=hist | error band=±59.58%
- 12M: ₹66.37 | model=hist | error band=±74.04%
- 18M: ₹144.01 | model=historical_median | error band=±205.32%
- 24M: ₹133.54 | model=hist | error band=±56.42%
- 36M: ₹713.99 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 327.70001220703125
- Current P/L: ₹-7703.50
- First forecast horizon at/above purchase price: 18M

- 3M: ₹327.42 | model=historical_median | error band=±13.46%
- 6M: ₹334.95 | model=historical_median | error band=±17.04%
- 9M: ₹329.73 | model=historical_median | error band=±14.33%
- 12M: ₹331.87 | model=historical_median | error band=±17.45%
- 18M: ₹438.49 | model=historical_median | error band=±43.39%
- 24M: ₹538.66 | model=historical_median | error band=±79.04%
- 36M: ₹632.89 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 202.3600006103516
- Current P/L: ₹-5533.50
- First forecast horizon at/above purchase price: 24M

- 3M: ₹205.66 | model=extra_trees | error band=±8.94%
- 6M: ₹206.34 | model=extra_trees | error band=±21.50%
- 9M: ₹197.65 | model=extra_trees | error band=±27.70%
- 12M: ₹211.15 | model=extra_trees | error band=±24.60%
- 18M: ₹214.48 | model=hist | error band=±29.78%
- 24M: ₹263.56 | model=historical_median | error band=±45.45%
- 36M: ₹280.97 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 82.02999877929688
- Current P/L: ₹-10416.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹89.14 | model=extra_trees | error band=±18.12%
- 6M: ₹81.42 | model=extra_trees | error band=±16.41%
- 9M: ₹74.81 | model=extra_trees | error band=±26.21%
- 12M: ₹73.82 | model=extra_trees | error band=±40.49%
- 18M: ₹56.34 | model=hist | error band=±49.29%
- 24M: ₹95.74 | model=hist | error band=±66.34%
- 36M: ₹163.09 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 31.399999618530277
- Current P/L: ₹-54793.76
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹26.45 | model=historical_median | error band=±12.31%
- 6M: ₹25.53 | model=historical_median | error band=±15.61%
- 9M: ₹16.76 | model=hist | error band=±9.69%
- 12M: ₹21.60 | model=extra_trees | error band=±4.71%
- 18M: ₹16.77 | model=hist | error band=±3.45%
- 24M: N/A — Insufficient history for target_24M: 17 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 165.05999755859375
- Current P/L: ₹-9076.44
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹164.46 | model=historical_median | error band=±20.75%
- 6M: ₹157.34 | model=extra_trees | error band=±16.02%
- 9M: ₹169.02 | model=historical_median | error band=±23.57%
- 12M: ₹167.58 | model=historical_median | error band=±23.22%
- 18M: ₹181.98 | model=historical_median | error band=±26.28%
- 24M: ₹262.47 | model=extra_trees | error band=±37.83%
- 36M: ₹247.27 | model=historical_median | error band=±41.84%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 53.81999969482422
- Current P/L: ₹-3861.70
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹52.58 | model=extra_trees | error band=±17.32%
- 6M: ₹52.05 | model=historical_median | error band=±29.42%
- 9M: ₹52.17 | model=historical_median | error band=±35.31%
- 12M: ₹53.90 | model=historical_median | error band=±42.65%
- 18M: ₹60.86 | model=historical_median | error band=±60.32%
- 24M: ₹69.22 | model=historical_median | error band=±86.22%
- 36M: ₹95.44 | model=historical_median | error band=±95.87%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.1299991607666
- Current P/L: ₹-51480.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹15.81 | model=historical_median | error band=±26.45%
- 6M: ₹16.69 | model=historical_median | error band=±27.39%
- 9M: ₹15.06 | model=historical_median | error band=±42.49%
- 12M: ₹25.05 | model=extra_trees | error band=±61.50%
- 18M: ₹20.30 | model=historical_median | error band=±129.59%
- 24M: ₹18.76 | model=hist | error band=±99.85%
- 36M: ₹40.82 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 446.1499938964844
- Current P/L: ₹-28514.45
- First forecast horizon at/above purchase price: 36M

- 3M: ₹435.13 | model=extra_trees | error band=±10.51%
- 6M: ₹431.85 | model=historical_median | error band=±21.31%
- 9M: ₹428.73 | model=historical_median | error band=±32.40%
- 12M: ₹494.75 | model=historical_median | error band=±48.64%
- 18M: ₹564.71 | model=historical_median | error band=±68.18%
- 24M: ₹534.62 | model=historical_median | error band=±65.73%
- 36M: ₹941.33 | model=hist | error band=±114.35%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.230000019073486
- Current P/L: ₹-7685.15
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.02 | model=historical_median | error band=±15.24%
- 6M: ₹4.14 | model=historical_median | error band=±21.60%
- 9M: ₹2.67 | model=extra_trees | error band=±54.31%
- 12M: ₹2.50 | model=extra_trees | error band=±49.47%
- 18M: ₹4.59 | model=historical_median | error band=±55.81%
- 24M: ₹4.92 | model=historical_median | error band=±65.43%
- 36M: ₹3.98 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
