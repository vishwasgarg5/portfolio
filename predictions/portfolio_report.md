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
- Current price: 24.0
- Current P/L: ₹-7840.00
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
- Current price: 17.510000228881836
- Current P/L: ₹-5466.12
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.44 | model=historical_median | error band=±20.21%
- 6M: ₹17.14 | model=historical_median | error band=±14.98%
- 9M: ₹16.69 | model=historical_median | error band=±23.03%
- 12M: ₹18.91 | model=extra_trees | error band=±21.77%
- 18M: ₹13.59 | model=historical_median | error band=±21.77%
- 24M: ₹21.22 | model=extra_trees | error band=±13.49%
- 36M: ₹32.13 | model=hist | error band=±16.12%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1339.0
- Current P/L: ₹163.54
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1360.73 | model=historical_median | error band=±13.20%
- 6M: ₹1385.02 | model=historical_median | error band=±21.97%
- 9M: ₹1301.16 | model=extra_trees | error band=±18.95%
- 12M: ₹1366.05 | model=hist | error band=±26.03%
- 18M: ₹1273.41 | model=hist | error band=±33.73%
- 24M: ₹1385.72 | model=extra_trees | error band=±37.53%
- 36M: ₹2394.54 | model=historical_median | error band=±43.16%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 328.75
- Current P/L: ₹-999.18
- First forecast horizon at/above purchase price: 12M

- 3M: ₹336.85 | model=historical_median | error band=±15.08%
- 6M: ₹354.45 | model=historical_median | error band=±23.64%
- 9M: ₹359.70 | model=historical_median | error band=±19.87%
- 12M: ₹378.50 | model=historical_median | error band=±19.03%
- 18M: ₹435.29 | model=historical_median | error band=±28.07%
- 24M: ₹438.05 | model=historical_median | error band=±49.44%
- 36M: ₹508.35 | model=historical_median | error band=±57.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 122.2699966430664
- Current P/L: ₹-780.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹104.84 | model=extra_trees | error band=±5.99%
- 6M: ₹96.06 | model=hist | error band=±9.02%
- 9M: ₹85.32 | model=hist | error band=±2.25%
- 12M: ₹90.93 | model=historical_median | error band=±2.65%
- 18M: ₹73.48 | model=hist | error band=±3.88%
- 24M: ₹74.72 | model=hist | error band=±8.10%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 80.0
- Current P/L: ₹-2142.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹67.69 | model=hist | error band=±12.89%
- 6M: ₹75.38 | model=historical_median | error band=±29.55%
- 9M: ₹61.59 | model=hist | error band=±59.58%
- 12M: ₹67.06 | model=hist | error band=±74.04%
- 18M: ₹144.21 | model=historical_median | error band=±205.32%
- 24M: ₹138.70 | model=hist | error band=±56.54%
- 36M: ₹682.56 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 329.0
- Current P/L: ₹-7612.50
- First forecast horizon at/above purchase price: 18M

- 3M: ₹328.72 | model=historical_median | error band=±13.46%
- 6M: ₹336.28 | model=historical_median | error band=±17.04%
- 9M: ₹331.09 | model=historical_median | error band=±14.33%
- 12M: ₹333.35 | model=historical_median | error band=±17.45%
- 18M: ₹440.23 | model=historical_median | error band=±43.39%
- 24M: ₹540.80 | model=historical_median | error band=±79.04%
- 36M: ₹653.68 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 200.8999938964844
- Current P/L: ₹-5986.10
- First forecast horizon at/above purchase price: 24M

- 3M: ₹205.79 | model=extra_trees | error band=±8.94%
- 6M: ₹209.20 | model=extra_trees | error band=±21.50%
- 9M: ₹194.84 | model=extra_trees | error band=±27.93%
- 12M: ₹204.31 | model=extra_trees | error band=±24.41%
- 18M: ₹218.69 | model=hist | error band=±29.78%
- 24M: ₹261.66 | model=historical_median | error band=±45.45%
- 36M: ₹278.95 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 79.0
- Current P/L: ₹-11325.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹86.52 | model=extra_trees | error band=±18.12%
- 6M: ₹80.83 | model=extra_trees | error band=±16.41%
- 9M: ₹73.96 | model=extra_trees | error band=±26.21%
- 12M: ₹71.26 | model=extra_trees | error band=±40.49%
- 18M: ₹50.93 | model=hist | error band=±38.65%
- 24M: ₹93.62 | model=hist | error band=±66.34%
- 36M: ₹157.49 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 32.27000045776367
- Current P/L: ₹-52321.22
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹27.18 | model=historical_median | error band=±12.25%
- 6M: ₹26.21 | model=historical_median | error band=±15.60%
- 9M: ₹17.35 | model=hist | error band=±9.69%
- 12M: ₹22.09 | model=extra_trees | error band=±4.71%
- 18M: ₹16.82 | model=extra_trees | error band=±2.77%
- 24M: N/A — Insufficient history for target_24M: 16 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 166.38999938964844
- Current P/L: ₹-8962.06
- First forecast horizon at/above purchase price: 24M

- 3M: ₹165.75 | model=historical_median | error band=±20.75%
- 6M: ₹158.35 | model=extra_trees | error band=±16.02%
- 9M: ₹170.39 | model=historical_median | error band=±23.57%
- 12M: ₹168.93 | model=historical_median | error band=±23.22%
- 18M: ₹183.44 | model=historical_median | error band=±26.28%
- 24M: ₹280.61 | model=extra_trees | error band=±37.72%
- 36M: ₹248.66 | model=historical_median | error band=±42.04%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 54.400001525878906
- Current P/L: ₹-3819.36
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹53.72 | model=extra_trees | error band=±17.32%
- 6M: ₹52.62 | model=historical_median | error band=±29.42%
- 9M: ₹52.74 | model=historical_median | error band=±35.31%
- 12M: ₹54.49 | model=historical_median | error band=±42.65%
- 18M: ₹61.52 | model=historical_median | error band=±60.32%
- 24M: ₹69.88 | model=historical_median | error band=±86.22%
- 36M: ₹96.40 | model=historical_median | error band=±97.30%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.440000534057617
- Current P/L: ₹-50782.50
- First forecast horizon at/above purchase price: 36M

- 3M: ₹16.09 | model=historical_median | error band=±26.45%
- 6M: ₹17.00 | model=historical_median | error band=±27.30%
- 9M: ₹15.33 | model=historical_median | error band=±42.49%
- 12M: ₹25.81 | model=extra_trees | error band=±61.50%
- 18M: ₹20.58 | model=historical_median | error band=±129.60%
- 24M: ₹20.84 | model=hist | error band=±99.85%
- 36M: ₹41.53 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 445.6499938964844
- Current P/L: ₹-28544.95
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹435.27 | model=extra_trees | error band=±10.52%
- 6M: ₹431.36 | model=historical_median | error band=±21.31%
- 9M: ₹428.45 | model=historical_median | error band=±32.40%
- 12M: ₹494.40 | model=historical_median | error band=±48.64%
- 18M: ₹564.28 | model=historical_median | error band=±68.18%
- 24M: ₹534.54 | model=historical_median | error band=±65.73%
- 36M: ₹874.05 | model=hist | error band=±114.35%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.300000190734863
- Current P/L: ₹-7616.62
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.10 | model=historical_median | error band=±15.24%
- 6M: ₹4.21 | model=historical_median | error band=±21.60%
- 9M: ₹2.79 | model=extra_trees | error band=±54.31%
- 12M: ₹2.68 | model=extra_trees | error band=±49.47%
- 18M: ₹4.67 | model=historical_median | error band=±55.81%
- 24M: ₹5.06 | model=historical_median | error band=±65.43%
- 36M: ₹4.04 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
