# 5. Stochastic interest rates

[Back to contents](../README.md)

## Summary

**Forward rate agreements and risk**

Today we know the interest rates for different periods, such as one month,
one year and two years, but they keep changing. So in one year's time, the
one-month rate will be different. Interest rates in the future are
uncertain numbers, so they are modelled by random variables. These are
called stochastic interest rates.

For example, a company will receive money from a customer at time $t_1$
and needs to pay for a new factory at a later time $t_2$. It does not know
the interest rate it will get on this money between $t_1$ and $t_2$, so it
has a financial risk. The company has two options. It can do nothing and
sit on the risk, which is called a naked position. Or it can hedge: call a
bank and sign a contract guaranteeing a fixed rate, which is a forward rate
agreement (FRA).

After the company signs the FRA, it has no risk, but the risk moves to the
bank. If the bank sits on this naked position and interest rates go down,
it cannot make the promised interest from the money, so it loses money.
There are two types of banks. Small retail banks call larger banks and get
an FRA to cancel out their position. Large investment banks hedge the risk
themselves.

**The forward rate**

The bank hedges in the same way as in Week 4. At $t=0$, it gets a loan of
$P\cdot D(t_1)$, which is repaid with the customer's $P$ at $t_1$, and
places it in a deposit until $t_2$, where it grows to
$P\cdot\frac{D(t_1)}{D(t_2)}$. All these numbers are known today, so the
bank can guarantee this amount to the customer.

Mathematically this is fine, but in the real world people like annualised
rates. $\frac{D(t_1)}{D(t_2)}-1$ is the return over the period from $t_1$ to
$t_2$, for example one month, so we divide it by the length of the period,
$t_2-t_1$, to annualise it. This gives the forward rate

```math
f_{t_1,t_2}=\frac{1}{t_2-t_1}\left(\frac{D(t_1)}{D(t_2)}-1\right)
```

For example, if $D(1)=0.99$ and $D(1+\frac{1}{12})=0.98$, then
$`f_{1,1+\frac{1}{12}}=12\left(\frac{0.99}{0.98}-1\right)\approx 12.24\%`$.
This is the one-month deposit rate that a bank would guarantee in one
year. The course website uses compounding instead,
$`(1+f_{t_1,t_2})^{t_2-t_1}=\frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}`$,
which gives the same rate when $t_2-t_1$ is one year.

**Stochastic interest rates**

$R(t,t+\Delta T)$ is the interest rate valid at time $t$ for a deposit of
length $\Delta T$. For example, $R(1,1+\frac{1}{12})$ is the rate for a
one-month deposit made in one year's time. We do not know it today, so it
is a random variable, and we model it as a normal random variable,
$R(t,t+\Delta T)\sim N(\mu,\sigma^2)$. Here $\mu$ is the interest rate that
we expect, and the standard deviation $\sigma$ represents how unsure we
are.

$R(t,t+\Delta T)$ is a continuously compounded rate, so an amount $P$ deposited
at time $t$ grows to

```math
£P\cdot e^{R(t,t+\Delta T)\cdot\Delta T}
```

at time $t+\Delta T$. Here $P$, $\Delta T$, $\mu$ and $\sigma$ are numbers,
but $R(t,t+\Delta T)$ is random, so the amount of cash is random too. We
can then calculate probabilities, for example the probability that we get
more than a certain amount. Probabilities like this can measure risk.

**The lognormal distribution**

If $X$ is a normal random variable, $X\sim N(\mu,\sigma^2)$, then $Y=e^X$ is
said to be lognormal. $e^X$ is not normal, because it is only positive.
Lognormal random variables are often used in finance, because they are
bigger than zero, and financial assets always have values bigger than
zero. The amount of cash in the deposit above is lognormal, so its
expected value is the expectation of a lognormal random variable.

We cannot simply say $E(e^X)=e^{E(X)}=e^{\mu}$, because in general
$E(g(X))\neq g(E(X))$. In fact, by Jensen's theorem, $E(g(X))>g(E(X))$ for
a convex function $g$, so $E(e^X)>e^{\mu}$. The correct result is

```math
E(Y)=e^{\mu+\frac{\sigma^2}{2}}
```

It is proved by writing $X=\mu+\sigma Z$ with $Z\sim N(0,1)$ and using
completion of the square.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 5.x (from Exercise Sheet 5)

Question, then your solution.

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx): what it
does, which cells to change and what to look at.
