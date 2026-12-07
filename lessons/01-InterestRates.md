# 1. Interest rates

[Back to contents](../README.md)

## Summary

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
