# Finance Calculator

[Overview](../README.md) · [Interactive preview](https://lakshsuri.github.io/coding-journey/#finance) · [Scenario data](../examples/example_scenarios.csv)

## How much of a growing balance is new purchasing power?

Consider an initial 1,000 dollars and deposits of 100 dollars at the end
of each month for ten years. The deposits sum to 12,000 dollars, so the
total paid in is 13,000 dollars. What changes if the effective growth rate
stays fixed while inflation varies?

## Calculation

Let P be the starting balance, C the monthly deposit, t the number of
whole years, r the effective annual rate and i the annual inflation rate.
The Python interface accepts percentages. These equations use decimals.

    n = 12t
    m = (1 + r)^(1/12) - 1
    balance = P(1 + r)^t + C ((1 + m)^n - 1) / m
    purchasing power = balance / (1 + i)^t

The last deposit earns no interest. At zero growth the deposit term is
C times n. The [engine](../calculator.py) uses `log1p` and `expm1` to
reduce cancellation near zero. The portfolio preview uses
`combined_future_value`. The separate `future_value_monthly` function
uses a nominal annual rate divided by twelve.

## Results

The [experiment](../scenario_analysis.py) crosses four growth rates with
three inflation rates. Each cell gives the final balance in starting-year dollars.

| Annual growth | 0% inflation | 2% inflation | 4% inflation |
|---:|---:|---:|---:|
| −5% | 10,006.31 | 8,208.66 | 6,759.91 |
| 0% | 13,000.00 | 10,664.53 | 8,782.33 |
| 5% | 17,065.21 | 13,999.42 | 11,528.64 |
| 10% | 22,580.13 | 18,523.57 | 15,254.33 |

![Purchasing power across twelve scenarios](../examples/sensitivity_heatmap.png)

At 5% growth the nominal balance reaches 17,065.21 dollars. Raising
inflation from 2% to 4% cuts final purchasing power by 2,470.77 dollars
before rounding. The nominal balance stays the same because the deposits
and growth rate have not changed.

![Difference from the 5% growth and 2% inflation baseline](../examples/baseline_comparison.png)

## Reproduction and limits

Run `python scenario_analysis.py` and `python -m pytest -q` from the
repository root. An independent check starts with P and repeats
`balance = balance * (1 + m) + C` for 120 months, then discounts once.

The rates are constant, the deposits are fixed in nominal dollars and
the model excludes fees, taxes and market fluctuations. Measuring real
profit would also require discounting each deposit at its own date.
