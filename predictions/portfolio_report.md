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

Completed forecast evaluations: 42
Mean absolute forecast error: 13.62%

## Vedanta Iron & Steel (VISL.NS)
- Quantity: 1000.0
- Purchase price: 31.84
- Current price: 22.229999542236328
- Current P/L: ₹-9610.00
- First forecast horizon at/above purchase price: Unavailable: insufficient history

- 3M: N/A — Insufficient history for target_3M: 7 labelled rows < 80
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
- Current price: 18.57999992370605
- Current P/L: ₹-4500.98
- First forecast horizon at/above purchase price: 36M

- 3M: ₹18.49 | model=historical_median | error band=±20.21%
- 6M: ₹18.10 | model=historical_median | error band=±15.03%
- 9M: ₹17.68 | model=historical_median | error band=±23.03%
- 12M: ₹19.93 | model=extra_trees | error band=±21.68%
- 18M: ₹14.48 | model=historical_median | error band=±21.87%
- 24M: ₹21.59 | model=extra_trees | error band=±16.56%
- 36M: ₹31.08 | model=hist | error band=±11.72%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1246.0
- Current P/L: ₹-1045.46
- First forecast horizon at/above purchase price: 9M

- 3M: ₹1265.29 | model=historical_median | error band=±13.20%
- 6M: ₹1287.01 | model=historical_median | error band=±21.97%
- 9M: ₹1386.96 | model=extra_trees | error band=±19.02%
- 12M: ₹1492.35 | model=historical_median | error band=±26.03%
- 18M: ₹1525.65 | model=hist | error band=±33.73%
- 24M: ₹1519.76 | model=extra_trees | error band=±37.53%
- 36M: ₹2217.72 | model=historical_median | error band=±43.08%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 322.54998779296875
- Current P/L: ₹-1160.38
- First forecast horizon at/above purchase price: 12M

- 3M: ₹336.05 | model=historical_median | error band=±15.08%
- 6M: ₹347.40 | model=historical_median | error band=±23.64%
- 9M: ₹352.32 | model=historical_median | error band=±19.87%
- 12M: ₹368.35 | model=historical_median | error band=±19.03%
- 18M: ₹429.13 | model=historical_median | error band=±22.96%
- 24M: ₹416.02 | model=historical_median | error band=±47.29%
- 36M: ₹500.53 | model=historical_median | error band=±56.65%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 113.43000030517578
- Current P/L: ₹-3874.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹101.94 | model=extra_trees | error band=±6.88%
- 6M: ₹98.44 | model=historical_median | error band=±9.03%
- 9M: ₹83.60 | model=hist | error band=±2.31%
- 12M: ₹80.23 | model=extra_trees | error band=±2.65%
- 18M: ₹76.11 | model=hist | error band=±3.88%
- 24M: ₹67.30 | model=hist | error band=±7.36%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 76.69999694824219
- Current P/L: ₹-2802.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹68.55 | model=hist | error band=±12.89%
- 6M: ₹67.53 | model=hist | error band=±29.55%
- 9M: ₹70.72 | model=hist | error band=±59.58%
- 12M: ₹78.85 | model=hist | error band=±74.04%
- 18M: ₹136.71 | model=historical_median | error band=±205.32%
- 24M: ₹167.35 | model=hist | error band=±56.35%
- 36M: ₹687.17 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 322.95001220703125
- Current P/L: ₹-8036.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹322.64 | model=historical_median | error band=±13.46%
- 6M: ₹329.73 | model=historical_median | error band=±17.04%
- 9M: ₹324.77 | model=historical_median | error band=±14.33%
- 12M: ₹323.47 | model=historical_median | error band=±15.41%
- 18M: ₹423.30 | model=historical_median | error band=±38.93%
- 24M: ₹532.30 | model=historical_median | error band=±80.35%
- 36M: ₹613.63 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 186.8000030517578
- Current P/L: ₹-10357.10
- First forecast horizon at/above purchase price: 24M

- 3M: ₹188.44 | model=extra_trees | error band=±8.94%
- 6M: ₹192.03 | model=extra_trees | error band=±21.50%
- 9M: ₹169.47 | model=extra_trees | error band=±27.50%
- 12M: ₹174.14 | model=extra_trees | error band=±24.53%
- 18M: ₹191.04 | model=hist | error band=±24.68%
- 24M: ₹230.77 | model=historical_median | error band=±49.99%
- 36M: ₹258.87 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 80.0
- Current P/L: ₹-11025.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹89.74 | model=extra_trees | error band=±18.12%
- 6M: ₹79.97 | model=extra_trees | error band=±16.41%
- 9M: ₹74.91 | model=extra_trees | error band=±26.21%
- 12M: ₹72.56 | model=extra_trees | error band=±40.49%
- 18M: ₹64.21 | model=hist | error band=±38.65%
- 24M: ₹83.98 | model=hist | error band=±66.34%
- 36M: ₹158.64 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 29.979999542236328
- Current P/L: ₹-58829.40
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹25.35 | model=historical_median | error band=±12.08%
- 6M: ₹24.46 | model=historical_median | error band=±15.58%
- 9M: ₹16.51 | model=hist | error band=±8.95%
- 12M: ₹20.73 | model=extra_trees | error band=±4.71%
- 18M: ₹15.90 | model=hist | error band=±2.90%
- 24M: N/A — Insufficient history for target_24M: 25 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 158.77000427246094
- Current P/L: ₹-9617.38
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹158.29 | model=historical_median | error band=±20.75%
- 6M: ₹147.90 | model=extra_trees | error band=±16.02%
- 9M: ₹162.83 | model=historical_median | error band=±22.66%
- 12M: ₹160.50 | model=historical_median | error band=±23.15%
- 18M: ₹173.56 | model=historical_median | error band=±23.97%
- 24M: ₹219.44 | model=extra_trees | error band=±29.43%
- 36M: ₹245.45 | model=historical_median | error band=±43.41%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 53.540000915527344
- Current P/L: ₹-3882.14
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹50.88 | model=extra_trees | error band=±17.32%
- 6M: ₹51.74 | model=historical_median | error band=±29.42%
- 9M: ₹51.86 | model=historical_median | error band=±35.31%
- 12M: ₹53.54 | model=historical_median | error band=±42.65%
- 18M: ₹60.55 | model=historical_median | error band=±63.48%
- 24M: ₹68.54 | model=historical_median | error band=±88.09%
- 36M: ₹93.82 | model=historical_median | error band=±95.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 15.93000030517578
- Current P/L: ₹-54180.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹14.70 | model=historical_median | error band=±26.45%
- 6M: ₹15.57 | model=historical_median | error band=±27.31%
- 9M: ₹14.02 | model=historical_median | error band=±42.49%
- 12M: ₹22.53 | model=extra_trees | error band=±54.90%
- 18M: ₹17.71 | model=historical_median | error band=±89.51%
- 24M: ₹21.28 | model=hist | error band=±103.56%
- 36M: ₹37.73 | model=historical_median | error band=±146.79%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 437.8500061035156
- Current P/L: ₹-29020.75
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹406.42 | model=extra_trees | error band=±10.50%
- 6M: ₹425.54 | model=historical_median | error band=±21.31%
- 9M: ₹419.28 | model=historical_median | error band=±32.40%
- 12M: ₹483.04 | model=historical_median | error band=±48.64%
- 18M: ₹550.57 | model=historical_median | error band=±68.18%
- 24M: ₹523.48 | model=historical_median | error band=±70.90%
- 36M: ₹769.44 | model=extra_trees | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 3.2699999809265137
- Current P/L: ₹-8624.99
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹3.10 | model=historical_median | error band=±15.24%
- 6M: ₹3.17 | model=historical_median | error band=±21.60%
- 9M: ₹2.01 | model=hist | error band=±54.31%
- 12M: ₹3.13 | model=extra_trees | error band=±49.47%
- 18M: ₹3.49 | model=historical_median | error band=±55.81%
- 24M: ₹3.86 | model=historical_median | error band=±63.93%
- 36M: ₹3.12 | model=historical_median | error band=±61.15%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
