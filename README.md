# Asian_Option_Pricing
Pricing of an Asian Option - Brent Oil
# Pricing Asian options on commodity futures

Pricing an arithmetic average-price option (Asian option) on a commodity futures,
and measuring how much cheaper it is than the equivalent European option. Built in
a single notebook, priced with Monte Carlo and a control variate for accuracy.

## Why Asian options

Most commodity contracts settle on an **average** price over a period, not on a
single date. A month of daily fixings, for example. That has three consequences:

1. **The hedge should match the exposure.** If the exposure is an average, hedging
   it with a European option leaves a timing mismatch: the option pays on one day,
   the exposure builds over the whole averaging window. An Asian option pays on the
   same average, so it lines up with what the client is actually exposed to.

2. **Averaging compresses volatility, so the option is cheaper.** The average of a
   price path moves less than its endpoint. Lower effective vol means a lower
   premium. The client gets a better-matched hedge *and* pays less for it.

3. **The arithmetic average has no closed form.** The average of lognormals is not
   lognormal, so there is no Black-76 formula. It has to be priced numerically. The
   geometric average *does* have a closed form and is almost perfectly correlated
   with the arithmetic one, so I use it as a control variate to cut the Monte Carlo
   error.

## Method

- Underlying modelled as a futures price under Black-76 (zero drift, so it is a
  martingale under the risk-neutral measure).
- European benchmark priced with the Black-76 formula.
- Geometric Asian priced in closed form.
- Arithmetic Asian priced by Monte Carlo, then again with the geometric price as a
  control variate.

The control variate keeps the same number of paths but removes almost all the
noise, because the two payoffs move together. Standard error dropped by roughly
300x in testing.

## Results

Brent, ATM-forward strike, 42% realised vol, one-month terminal average:

| Method                     | Price   | Std. error |
|----------------------------|---------|------------|
| European (Black-76)        | 15.41   | —          |
| Arithmetic Asian (MC)      | 15.00   | ~0.06      |
| Arithmetic Asian (MC + CV) | 14.99   | ~0.0003    |

The four estimates agree, and the Asian comes out about **2.7%** below the European.

The discount depends heavily on the length of the averaging window, since a longer
average compresses more vol:

| Averaging window | Discount vs European |
|------------------|----------------------|
| 1 month          | 2.8%                 |
| 3 months         | 8.7%                 |
| 6 months         | 18.4%                |
| 12 months        | 42.7%                |

![Asian discount vs averaging window](figures/asian_discount_vs_window.png)

## Running it

```
pip install -r requirements.txt
```

Then run the notebook top to bottom. The empirical cells pull Brent data from
Yahoo Finance, so they need an internet connection.

## Layout

```
.
├── asian_options.ipynb   # the full build, cell by cell
├── figures/
└── requirements.txt
```
