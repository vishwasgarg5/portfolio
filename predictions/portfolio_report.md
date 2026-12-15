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
- Current price: 23.450000762939453
- Current P/L: ₹-8390.00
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
- Current price: 17.8799991607666
- Current P/L: ₹-5132.38
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.80 | model=historical_median | error band=±20.21%
- 6M: ₹17.43 | model=historical_median | error band=±14.98%
- 9M: ₹17.03 | model=historical_median | error band=±23.03%
- 12M: ₹19.75 | model=extra_trees | error band=±21.73%
- 18M: ₹13.90 | model=historical_median | error band=±21.35%
- 24M: ₹21.11 | model=extra_trees | error band=±13.06%
- 36M: ₹31.24 | model=hist | error band=±16.16%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1276.0
- Current P/L: ₹-655.46
- First forecast horizon at/above purchase price: 9M

- 3M: ₹1295.93 | model=historical_median | error band=±13.20%
- 6M: ₹1318.62 | model=historical_median | error band=±21.97%
- 9M: ₹1389.10 | model=extra_trees | error band=±18.95%
- 12M: ₹1499.04 | model=historical_median | error band=±26.03%
- 18M: ₹1296.32 | model=hist | error band=±33.73%
- 24M: ₹1484.54 | model=extra_trees | error band=±37.59%
- 36M: ₹2271.36 | model=historical_median | error band=±43.33%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 320.0
- Current P/L: ₹-1226.68
- First forecast horizon at/above purchase price: 12M

- 3M: ₹333.90 | model=historical_median | error band=±15.08%
- 6M: ₹349.90 | model=historical_median | error band=±23.41%
- 9M: ₹349.92 | model=historical_median | error band=±19.87%
- 12M: ₹367.25 | model=historical_median | error band=±19.03%
- 18M: ₹425.78 | model=historical_median | error band=±28.07%
- 24M: ₹427.82 | model=historical_median | error band=±49.44%
- 36M: ₹496.13 | model=historical_median | error band=±57.02%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 119.37999725341795
- Current P/L: ₹-1792.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹103.35 | model=extra_trees | error band=±6.83%
- 6M: ₹103.54 | model=historical_median | error band=±9.05%
- 9M: ₹83.57 | model=hist | error band=±2.31%
- 12M: ₹80.75 | model=extra_trees | error band=±2.65%
- 18M: ₹70.22 | model=hist | error band=±3.88%
- 24M: ₹70.73 | model=hist | error band=±7.35%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 78.12000274658203
- Current P/L: ₹-2518.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹72.23 | model=hist | error band=±12.89%
- 6M: ₹73.60 | model=historical_median | error band=±29.55%
- 9M: ₹58.41 | model=hist | error band=±59.58%
- 12M: ₹78.33 | model=hist | error band=±74.04%
- 18M: ₹139.71 | model=historical_median | error band=±205.32%
- 24M: ₹112.41 | model=hist | error band=±56.32%
- 36M: ₹671.80 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 328.8999938964844
- Current P/L: ₹-7619.50
- First forecast horizon at/above purchase price: 18M

- 3M: ₹328.60 | model=historical_median | error band=±13.46%
- 6M: ₹336.04 | model=historical_median | error band=±17.04%
- 9M: ₹330.80 | model=historical_median | error band=±14.33%
- 12M: ₹331.75 | model=historical_median | error band=±17.45%
- 18M: ₹440.10 | model=historical_median | error band=±43.39%
- 24M: ₹540.79 | model=historical_median | error band=±79.04%
- 36M: ₹622.68 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 196.83999633789065
- Current P/L: ₹-7244.70
- First forecast horizon at/above purchase price: 24M

- 3M: ₹198.72 | model=extra_trees | error band=±8.94%
- 6M: ₹202.58 | model=extra_trees | error band=±21.50%
- 9M: ₹189.41 | model=extra_trees | error band=±27.81%
- 12M: ₹201.01 | model=extra_trees | error band=±24.42%
- 18M: ₹199.95 | model=hist | error band=±29.78%
- 24M: ₹256.16 | model=historical_median | error band=±45.45%
- 36M: ₹272.82 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 79.0
- Current P/L: ₹-11325.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹93.37 | model=extra_trees | error band=±18.12%
- 6M: ₹81.83 | model=extra_trees | error band=±16.41%
- 9M: ₹84.46 | model=extra_trees | error band=±26.21%
- 12M: ₹78.59 | model=extra_trees | error band=±40.49%
- 18M: ₹90.38 | model=hist | error band=±38.65%
- 24M: ₹101.10 | model=hist | error band=±66.34%
- 36M: ₹156.91 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 30.670000076293945
- Current P/L: ₹-56868.42
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹25.93 | model=historical_median | error band=±12.32%
- 6M: ₹25.01 | model=historical_median | error band=±15.52%
- 9M: ₹16.65 | model=hist | error band=±8.95%
- 12M: ₹21.43 | model=extra_trees | error band=±4.70%
- 18M: ₹16.28 | model=hist | error band=±2.84%
- 24M: N/A — Insufficient history for target_24M: 22 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 161.58999633789062
- Current P/L: ₹-9374.86
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹161.07 | model=historical_median | error band=±20.75%
- 6M: ₹153.32 | model=extra_trees | error band=±16.02%
- 9M: ₹162.34 | model=historical_median | error band=±23.42%
- 12M: ₹163.86 | model=historical_median | error band=±22.92%
- 18M: ₹177.64 | model=historical_median | error band=±26.28%
- 24M: ₹247.72 | model=extra_trees | error band=±36.96%
- 36M: ₹248.61 | model=historical_median | error band=±41.53%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 56.13999938964844
- Current P/L: ₹-3692.34
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹52.24 | model=extra_trees | error band=±17.32%
- 6M: ₹54.28 | model=historical_median | error band=±29.42%
- 9M: ₹54.38 | model=historical_median | error band=±35.31%
- 12M: ₹56.19 | model=historical_median | error band=±42.65%
- 18M: ₹63.48 | model=historical_median | error band=±60.32%
- 24M: ₹73.44 | model=historical_median | error band=±86.22%
- 36M: ₹99.66 | model=historical_median | error band=±97.02%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 16.18000030517578
- Current P/L: ₹-53617.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹14.93 | model=historical_median | error band=±26.45%
- 6M: ₹15.79 | model=historical_median | error band=±27.30%
- 9M: ₹14.23 | model=historical_median | error band=±42.49%
- 12M: ₹25.66 | model=extra_trees | error band=±61.50%
- 18M: ₹19.05 | model=historical_median | error band=±129.44%
- 24M: ₹23.63 | model=hist | error band=±99.85%
- 36M: ₹38.74 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 438.1000061035156
- Current P/L: ₹-29005.50
- First forecast horizon at/above purchase price: 36M

- 3M: ₹418.34 | model=extra_trees | error band=±10.52%
- 6M: ₹423.32 | model=historical_median | error band=±21.31%
- 9M: ₹419.89 | model=historical_median | error band=±32.40%
- 12M: ₹484.45 | model=historical_median | error band=±48.64%
- 18M: ₹552.05 | model=historical_median | error band=±68.18%
- 24M: ₹524.03 | model=historical_median | error band=±70.90%
- 36M: ₹960.57 | model=hist | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 3.609999895095825
- Current P/L: ₹-8292.13
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹3.42 | model=historical_median | error band=±15.24%
- 6M: ₹3.54 | model=historical_median | error band=±21.60%
- 9M: ₹2.82 | model=extra_trees | error band=±54.31%
- 12M: ₹2.88 | model=extra_trees | error band=±49.47%
- 18M: ₹3.86 | model=historical_median | error band=±55.81%
- 24M: ₹4.29 | model=historical_median | error band=±65.43%
- 36M: ₹3.44 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
