# 1. Interest rates

[Back to contents](../README.md)

## Summary

**Base rate, SONIA and spreads**

The Bank of England (BoE) sets the base rate. It is the interest rate for an
overnight deposit at the BoE, and only a selected list of about 160 entities,
mostly big banks, can use it.

SONIA is the Sterling Overnight Index Average. Every day the BoE collects lots
of transactions from all banks, takes the average of the overnight (O/N)
deposit rates and publishes it as SONIA. SONIA is usually 1 or 2 bp below the
base rate.

A spread is the difference between the rate a bank gets (e.g. NatWest from
the BoE) and the rate it pays to another institution. Spreads are measured in
basis points: 1 bp = 0.01%.

**Inflation and the real interest rate**

CPI measures the price level of a basket of goods. Inflation is the
percentage increase in CPI over a year:

$$
i=\frac{\mathrm{CPI}_t-\mathrm{CPI}_{t-1}}{\mathrm{CPI}_{t-1}}
$$

The real interest rate measures the rate of return after adjusting for
inflation, i.e. how many more things we can buy after one year:

$$
1+r_{\text{real}}=\frac{1+r}{1+i},\qquad r_{\text{real}}\approx r-i
$$

where $r$ is the nominal rate and $i$ is the inflation rate. The
approximation works when $r$ and $i$ are small.

**Nominal vs effective rate**

The nominal rate is the rate written on the quote or contract. It is not
what you actually pay, because the interest is compounded several times a
year. The effective rate is how much the money actually grows in one year:

$$
r_{\text{eff}}=\left(1+\frac{r}{n}\right)^n-1
$$

where $n$ is the number of times interest is compounded per year. Rates with
different compounding frequencies cannot be compared directly, and the
nominal rate can be misleading, so the regulator (FCA) requires lenders to
show the APR.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
