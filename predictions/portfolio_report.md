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
- Current price: 23.46999931335449
- Current P/L: ₹-8370.00
- First forecast horizon at/above purchase price: Unavailable: insufficient history

- 3M: N/A — Insufficient history for target_3M: 2 labelled rows < 80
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
- Current price: 18.06999969482422
- Current P/L: ₹-4961.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.99 | model=historical_median | error band=±20.21%
- 6M: ₹17.69 | model=historical_median | error band=±14.97%
- 9M: ₹17.22 | model=historical_median | error band=±23.03%
- 12M: ₹19.40 | model=extra_trees | error band=±21.77%
- 18M: ₹14.08 | model=historical_median | error band=±21.91%
- 24M: ₹21.12 | model=extra_trees | error band=±13.33%
- 36M: ₹32.66 | model=hist | error band=±16.32%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1278.800048828125
- Current P/L: ₹-619.06
- First forecast horizon at/above purchase price: 9M

- 3M: ₹1299.41 | model=historical_median | error band=±13.20%
- 6M: ₹1322.33 | model=historical_median | error band=±21.97%
- 9M: ₹1342.64 | model=extra_trees | error band=±19.02%
- 12M: ₹1363.85 | model=hist | error band=±26.03%
- 18M: ₹1208.79 | model=hist | error band=±33.73%
- 24M: ₹1429.43 | model=extra_trees | error band=±37.53%
- 36M: ₹2285.53 | model=historical_median | error band=±43.27%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 313.54998779296875
- Current P/L: ₹-1394.38
- First forecast horizon at/above purchase price: 18M

- 3M: ₹321.18 | model=historical_median | error band=±15.08%
- 6M: ₹338.05 | model=historical_median | error band=±23.64%
- 9M: ₹342.91 | model=historical_median | error band=±19.87%
- 12M: ₹360.05 | model=historical_median | error band=±19.03%
- 18M: ₹416.10 | model=historical_median | error band=±28.07%
- 24M: ₹417.99 | model=historical_median | error band=±49.44%
- 36M: ₹485.44 | model=historical_median | error band=±56.82%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 120.4800033569336
- Current P/L: ₹-1407.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹103.17 | model=extra_trees | error band=±5.99%
- 6M: ₹96.02 | model=hist | error band=±9.03%
- 9M: ₹83.85 | model=hist | error band=±2.31%
- 12M: ₹82.94 | model=extra_trees | error band=±2.65%
- 18M: ₹67.66 | model=hist | error band=±3.88%
- 24M: ₹75.61 | model=hist | error band=±7.96%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 79.55000305175781
- Current P/L: ₹-2232.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹69.45 | model=hist | error band=±12.89%
- 6M: ₹67.42 | model=hist | error band=±29.55%
- 9M: ₹55.97 | model=hist | error band=±59.58%
- 12M: ₹77.78 | model=hist | error band=±74.04%
- 18M: ₹142.30 | model=historical_median | error band=±205.32%
- 24M: ₹120.41 | model=hist | error band=±56.73%
- 36M: ₹704.04 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 325.75
- Current P/L: ₹-7840.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹325.46 | model=historical_median | error band=±13.46%
- 6M: ₹332.95 | model=historical_median | error band=±17.04%
- 9M: ₹327.71 | model=historical_median | error band=±14.33%
- 12M: ₹329.30 | model=historical_median | error band=±17.45%
- 18M: ₹436.07 | model=historical_median | error band=±43.39%
- 24M: ₹535.52 | model=historical_median | error band=±79.04%
- 36M: ₹639.71 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 200.02999877929688
- Current P/L: ₹-6255.80
- First forecast horizon at/above purchase price: 24M

- 3M: ₹204.63 | model=extra_trees | error band=±8.94%
- 6M: ₹205.91 | model=extra_trees | error band=±21.50%
- 9M: ₹193.58 | model=extra_trees | error band=±27.72%
- 12M: ₹208.91 | model=extra_trees | error band=±24.73%
- 18M: ₹203.26 | model=hist | error band=±29.78%
- 24M: ₹260.52 | model=historical_median | error band=±45.45%
- 36M: ₹277.73 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 80.72000122070312
- Current P/L: ₹-10809.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹88.77 | model=extra_trees | error band=±18.12%
- 6M: ₹82.08 | model=extra_trees | error band=±16.41%
- 9M: ₹78.21 | model=extra_trees | error band=±26.21%
- 12M: ₹74.63 | model=extra_trees | error band=±40.49%
- 18M: ₹63.49 | model=hist | error band=±38.65%
- 24M: ₹82.41 | model=hist | error band=±66.34%
- 36M: ₹160.46 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 33.810001373291016
- Current P/L: ₹-47944.54
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹28.48 | model=historical_median | error band=±12.25%
- 6M: ₹27.52 | model=historical_median | error band=±15.61%
- 9M: ₹17.73 | model=hist | error band=±9.69%
- 12M: ₹22.43 | model=extra_trees | error band=±4.67%
- 18M: ₹17.49 | model=hist | error band=±3.00%
- 24M: N/A — Insufficient history for target_24M: 19 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 166.10000610351562
- Current P/L: ₹-8987.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹165.53 | model=historical_median | error band=±20.75%
- 6M: ₹158.35 | model=extra_trees | error band=±16.02%
- 9M: ₹170.07 | model=historical_median | error band=±23.49%
- 12M: ₹168.57 | model=historical_median | error band=±22.95%
- 18M: ₹183.17 | model=historical_median | error band=±26.28%
- 24M: ₹263.83 | model=extra_trees | error band=±37.88%
- 36M: ₹250.25 | model=historical_median | error band=±42.22%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 53.869998931884766
- Current P/L: ₹-3858.05
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹52.12 | model=extra_trees | error band=±17.32%
- 6M: ₹52.10 | model=historical_median | error band=±29.42%
- 9M: ₹52.21 | model=historical_median | error band=±35.31%
- 12M: ₹53.92 | model=historical_median | error band=±42.65%
- 18M: ₹60.92 | model=historical_median | error band=±60.32%
- 24M: ₹68.92 | model=historical_median | error band=±86.22%
- 36M: ₹95.54 | model=historical_median | error band=±95.69%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 16.610000610351562
- Current P/L: ₹-52650.00
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹15.33 | model=historical_median | error band=±26.45%
- 6M: ₹16.20 | model=historical_median | error band=±27.46%
- 9M: ₹14.60 | model=historical_median | error band=±42.49%
- 12M: ₹24.33 | model=extra_trees | error band=±61.50%
- 18M: ₹19.61 | model=historical_median | error band=±129.47%
- 24M: ₹26.38 | model=hist | error band=±99.85%
- 36M: ₹39.63 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 439.3500061035156
- Current P/L: ₹-28929.25
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹420.99 | model=extra_trees | error band=±10.50%
- 6M: ₹424.80 | model=historical_median | error band=±21.31%
- 9M: ₹422.01 | model=historical_median | error band=±32.40%
- 12M: ₹486.72 | model=historical_median | error band=±48.64%
- 18M: ₹556.09 | model=historical_median | error band=±68.18%
- 24M: ₹526.27 | model=historical_median | error band=±65.73%
- 36M: ₹858.23 | model=hist | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 3.819999933242798
- Current P/L: ₹-8086.54
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹3.62 | model=historical_median | error band=±15.24%
- 6M: ₹3.74 | model=historical_median | error band=±21.60%
- 9M: ₹2.85 | model=extra_trees | error band=±54.31%
- 12M: ₹3.41 | model=hist | error band=±49.47%
- 18M: ₹4.12 | model=historical_median | error band=±55.81%
- 24M: ₹4.45 | model=historical_median | error band=±65.43%
- 36M: ₹3.62 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
