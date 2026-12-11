# 6. Equities and derivatives

[Back to contents](../README.md)

## Summary

**Variance of a lognormal**

To find the variance of a lognormal random variable $X$, we use
$\text{Var}(X)=E(X^2)-E(X)^2$ and calculate the two parts separately.
$E(X)^2$ comes from squaring last week's formula $E(X)=e^{\mu+\frac{\sigma^2}{2}}$.
For $E(X^2)$, if $X=e^Y$ with $Y\sim N(\mu,\sigma^2)$, then $X^2=e^{2Y}$ is
also lognormal, with parameters $2\mu$ and $4\sigma^2$, so we can
substitute these into last week's formula. This gives

```math
\text{Var}(X)=e^{2\mu+\sigma^2}\left(e^{\sigma^2}-1\right)
```

For example, suppose we will deposit £1m in one year's time for one month,
and $`R(1,1+\frac{1}{12})\sim N(3\%,0.01^2)`$. The expected amount at the
end is

```math
£1\text{m}\cdot e^{3\%\cdot\frac{1}{12}}\cdot e^{\frac{1}{2}\cdot0.01^2\cdot\left(\frac{1}{12}\right)^2}
```

The first part is the naive guess: we just put the expected rate into the
formula, without thinking about the random variable. The second part is
called the convexity adjustment. If a bank only uses the naive guess and
forgets the convexity adjustment, its price is incorrect and too low, so
others can use it for arbitrage and earn money with no risk. The variance
of the amount can be found in the same way, but its units are £², so we
take the square root to get the standard deviation.

**Rolling investment**

In a rolling investment, the money is reinvested at one-year intervals,
for example for 10 years. $R(0,1)$ is the one-year interest rate valid
today, so it is known now and not random. $R(1,2)$ is valid in one year,
and so on, up to $R(9,10)$, which is valid in nine years. These are
unknown, so they are modelled by random variables, with three assumptions:

1. $R(1,2),\dots,R(9,10)$ are normal random variables.
2. They are independent.
3. They have the same mean and variance.

Assumption 1 is generally fine. Assumption 2 is not realistic, because if
$R(1,2)$ is high, then later rates are more likely to be high. Assumption 3
is not realistic either: each later rate includes the changes over more
years, so it is more uncertain, and the variances should not be equal.

For example, £1000 in a rolling one-year deposit for 10 years, where the
rate now is 3% and later rates are $`N(3\%,0.01^2)`$, grows to

```math
£1000\cdot e^{3\%}\cdot e^{R(1,2)+\dots+R(9,10)}
```

The sum of independent normal random variables is normal, with the means
added and the variances added, so
$`R(1,2)+\dots+R(9,10)\sim N(9\times3\%,\,9\times0.01^2)`$. So the amount is
lognormal, its expected value is
$`£1000\cdot e^{10\times3\%}\cdot e^{\frac{9\times0.01^2}{2}}`$, the naive
answer times a convexity adjustment, and we can use standardisation to
calculate probabilities. For example, the probability that we get at least
£1400 is about 11.2%. These techniques allow us to calculate the
probability that profit and loss are beyond certain levels, which is used
in market risk, for example Value at Risk (VaR).

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 6.x (from Exercise Sheet 6)

Question, then your solution.

## Spreadsheet

[06-EquitiesAndDerivatives.xlsx](../spreadsheets/06-EquitiesAndDerivatives.xlsx):
what it does, which cells to change and what to look at.
