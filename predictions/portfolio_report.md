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
- Current price: 24.31999969482422
- Current P/L: ₹-7520.00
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
- Current price: 17.399999618530273
- Current P/L: ₹-5565.34
- First forecast horizon at/above purchase price: 36M

- 3M: ₹17.33 | model=historical_median | error band=±20.21%
- 6M: ₹16.98 | model=historical_median | error band=±14.98%
- 9M: ₹16.59 | model=historical_median | error band=±23.03%
- 12M: ₹18.97 | model=extra_trees | error band=±21.66%
- 18M: ₹13.47 | model=historical_median | error band=±21.49%
- 24M: ₹21.68 | model=extra_trees | error band=±12.49%
- 36M: ₹31.24 | model=hist | error band=±16.55%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Industries (RELIANCE.NS)
- Quantity: 13.0
- Purchase price: 1326.42
- Current price: 1335.699951171875
- Current P/L: ₹120.64
- First forecast horizon at/above purchase price: 3M

- 3M: ₹1357.50 | model=historical_median | error band=±13.20%
- 6M: ₹1381.83 | model=historical_median | error band=±21.97%
- 9M: ₹1284.50 | model=extra_trees | error band=±19.03%
- 12M: ₹1250.96 | model=hist | error band=±26.03%
- 18M: ₹1235.97 | model=hist | error band=±33.73%
- 24M: ₹1376.68 | model=extra_trees | error band=±37.61%
- 36M: ₹2389.16 | model=historical_median | error band=±43.32%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## NTPC (NTPC.NS)
- Quantity: 26.0
- Purchase price: 367.18
- Current price: 326.29998779296875
- Current P/L: ₹-1062.88
- First forecast horizon at/above purchase price: 12M

- 3M: ₹334.36 | model=historical_median | error band=±15.08%
- 6M: ₹351.71 | model=historical_median | error band=±23.64%
- 9M: ₹357.28 | model=historical_median | error band=±19.87%
- 12M: ₹375.14 | model=historical_median | error band=±19.03%
- 18M: ₹431.80 | model=historical_median | error band=±28.07%
- 24M: ₹432.94 | model=historical_median | error band=±49.48%
- 36M: ₹504.38 | model=historical_median | error band=±57.63%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Indian Renewable Energy (IREDA.NS)
- Quantity: 350.0
- Purchase price: 124.5
- Current price: 121.38999938964844
- Current P/L: ₹-1088.50
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹99.35 | model=hist | error band=±5.99%
- 6M: ₹93.92 | model=hist | error band=±9.02%
- 9M: ₹90.22 | model=hist | error band=±2.25%
- 12M: ₹90.16 | model=historical_median | error band=±2.65%
- 18M: ₹77.51 | model=hist | error band=±3.88%
- 24M: ₹72.66 | model=hist | error band=±7.92%
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRFC (IRFC.NS)
- Quantity: 200.0
- Purchase price: 90.71
- Current price: 79.55000305175781
- Current P/L: ₹-2232.00
- First forecast horizon at/above purchase price: 18M

- 3M: ₹71.71 | model=hist | error band=±12.89%
- 6M: ₹75.58 | model=historical_median | error band=±28.16%
- 9M: ₹61.97 | model=hist | error band=±59.58%
- 12M: ₹66.30 | model=hist | error band=±74.04%
- 18M: ₹143.52 | model=historical_median | error band=±205.32%
- 24M: ₹182.07 | model=hist | error band=±57.24%
- 36M: ₹654.13 | model=hist | error band=±302.56%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Tata Power (TATAPOWER.NS)
- Quantity: 70.0
- Purchase price: 437.75
- Current price: 327.0
- Current P/L: ₹-7752.50
- First forecast horizon at/above purchase price: 24M

- 3M: ₹326.72 | model=historical_median | error band=±13.46%
- 6M: ₹334.41 | model=historical_median | error band=±17.04%
- 9M: ₹329.25 | model=historical_median | error band=±14.33%
- 12M: ₹331.49 | model=historical_median | error band=±17.45%
- 18M: ₹437.74 | model=historical_median | error band=±43.39%
- 24M: ₹537.43 | model=historical_median | error band=±79.04%
- 36M: ₹653.76 | model=extra_trees | error band=±157.00%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Wipro (WIPRO.NS)
- Quantity: 310.0
- Purchase price: 220.21
- Current price: 190.5500030517578
- Current P/L: ₹-9194.60
- First forecast horizon at/above purchase price: 24M

- 3M: ₹194.61 | model=extra_trees | error band=±8.94%
- 6M: ₹198.36 | model=extra_trees | error band=±21.50%
- 9M: ₹185.26 | model=extra_trees | error band=±27.73%
- 12M: ₹174.22 | model=extra_trees | error band=±24.62%
- 18M: ₹212.82 | model=hist | error band=±29.78%
- 24M: ₹247.89 | model=historical_median | error band=±45.45%
- 36M: ₹264.64 | model=historical_median | error band=±45.37%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Palash Securities (PALASHSECU.NS)
- Quantity: 300.0
- Purchase price: 116.75
- Current price: 81.94999694824219
- Current P/L: ₹-10440.00
- First forecast horizon at/above purchase price: 24M

- 3M: ₹85.83 | model=hist | error band=±18.12%
- 6M: ₹81.82 | model=extra_trees | error band=±16.41%
- 9M: ₹73.79 | model=extra_trees | error band=±26.21%
- 12M: ₹69.48 | model=extra_trees | error band=±40.49%
- 18M: ₹60.47 | model=hist | error band=±38.65%
- 24M: ₹129.68 | model=hist | error band=±66.34%
- 36M: ₹163.82 | model=historical_median | error band=±112.39%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Ola Electric Mobility (OLAELEC.NS)
- Quantity: 2842.0
- Purchase price: 50.68
- Current price: 28.84000015258789
- Current P/L: ₹-62069.28
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹24.25 | model=historical_median | error band=±12.32%
- 6M: ₹32.18 | model=hist | error band=±15.55%
- 9M: ₹17.31 | model=hist | error band=±9.69%
- 12M: ₹21.74 | model=extra_trees | error band=±4.70%
- 18M: ₹16.30 | model=hist | error band=±3.61%
- 24M: N/A — Insufficient history for target_24M: 14 labelled rows < 80
- 36M: N/A — Insufficient history for target_36M: 0 labelled rows < 80

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Star Cement (STARCEMENT.NS)
- Quantity: 86.0
- Purchase price: 270.6
- Current price: 171.52999877929688
- Current P/L: ₹-8520.02
- First forecast horizon at/above purchase price: 24M

- 3M: ₹170.83 | model=historical_median | error band=±20.75%
- 6M: ₹165.50 | model=extra_trees | error band=±16.02%
- 9M: ₹175.43 | model=historical_median | error band=±22.93%
- 12M: ₹174.47 | model=historical_median | error band=±22.96%
- 18M: ₹188.76 | model=historical_median | error band=±25.20%
- 24M: ₹329.21 | model=extra_trees | error band=±40.62%
- 36M: ₹244.09 | model=historical_median | error band=±46.81%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SJVN (SJVN.NS)
- Quantity: 73.0
- Purchase price: 106.72
- Current price: 54.20000076293945
- Current P/L: ₹-3833.96
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹53.56 | model=extra_trees | error band=±17.32%
- 6M: ₹52.43 | model=historical_median | error band=±29.42%
- 9M: ₹52.56 | model=historical_median | error band=±35.31%
- 12M: ₹54.30 | model=historical_median | error band=±42.65%
- 18M: ₹61.29 | model=historical_median | error band=±60.32%
- 24M: ₹70.09 | model=historical_median | error band=±86.22%
- 36M: ₹95.96 | model=historical_median | error band=±95.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## Reliance Power (RPOWER.NS)
- Quantity: 2250.0
- Purchase price: 40.01
- Current price: 17.3700008392334
- Current P/L: ₹-50940.00
- First forecast horizon at/above purchase price: 36M

- 3M: ₹16.03 | model=historical_median | error band=±26.45%
- 6M: ₹16.90 | model=historical_median | error band=±27.40%
- 9M: ₹15.26 | model=historical_median | error band=±42.49%
- 12M: ₹24.78 | model=extra_trees | error band=±61.50%
- 18M: ₹20.31 | model=historical_median | error band=±129.72%
- 24M: ₹29.81 | model=hist | error band=±99.85%
- 36M: ₹41.38 | model=historical_median | error band=±119.70%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## IRCTC (IRCTC.NS)
- Quantity: 61.0
- Purchase price: 913.6
- Current price: 442.7000122070313
- Current P/L: ₹-28724.90
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹426.72 | model=extra_trees | error band=±10.52%
- 6M: ₹428.75 | model=historical_median | error band=±21.31%
- 9M: ₹425.97 | model=historical_median | error band=±32.40%
- 12M: ₹491.53 | model=historical_median | error band=±48.64%
- 18M: ₹560.74 | model=historical_median | error band=±68.18%
- 24M: ₹531.53 | model=historical_median | error band=±65.73%
- 36M: ₹580.25 | model=hist | error band=±114.45%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv

## SEPC (SEPC.NS)
- Quantity: 979.0
- Purchase price: 12.08
- Current price: 4.670000076293945
- Current P/L: ₹-7254.39
- First forecast horizon at/above purchase price: Not reached in available forecast

- 3M: ₹4.43 | model=historical_median | error band=±15.24%
- 6M: ₹4.57 | model=historical_median | error band=±21.60%
- 9M: ₹2.66 | model=hist | error band=±54.31%
- 12M: ₹3.19 | model=hist | error band=±49.47%
- 18M: ₹5.08 | model=historical_median | error band=±55.81%
- 24M: ₹5.43 | model=historical_median | error band=±65.43%
- 36M: ₹4.38 | model=historical_median | error band=±59.09%

Dividend data: upcoming and historical analysis are in the report CSV.
Averaging scenarios: see predictions/averaging_scenarios.csv
