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
$E(g(X))\neq g(E(X))$. In fact, by Jensen's theorem, $E(g(X))\geq g(E(X))$ for
a convex function $g$, so $E(e^X)>e^{\mu}$. The correct result is

```math
E(Y)=e^{\mu+\frac{\sigma^2}{2}}
```

It is proved by writing $X=\mu+\sigma Z$ with $Z\sim N(0,1)$ and using
completion of the square.

## My example

A company will receive £2m in 3 months ($t_1=0.25$) and needs it in 9
months ($t_2=0.75$). It is afraid that interest rates will fall, so it
signs an FRA with a bank to fix the deposit rate from $t_1$ to $t_2$. Today
the discount factors are $D(0.25)=0.99$ and $D(0.75)=0.97$.

**Step 1: the bank's hedge.** At $t=0$, the bank gets a loan of

```math
£2\text{m}\times D(0.25)=£2\text{m}\times0.99=£1.98\text{m}
```

At $t_1$, the customer pays the £2m it receives to the bank, and the bank
uses this money to repay the loan. The £1.98m is placed in a deposit until
$t_2$, where it grows to

```math
£2\text{m}\times\frac{0.99}{0.97}=£2{,}041{,}237
```

**Step 2: the forward rate.**

```math
f_{0.25,0.75}=\frac{1}{0.75-0.25}\left(\frac{0.99}{0.97}-1\right)=2\times0.020619\approx4.12\%
```

Check: the customer's £2m at this rate for half a year grows to
$`£2\text{m}\times(1+0.5f_{0.25,0.75})=£2{,}041{,}237`$, the same as the
bank's deposit.

**Step 3: why there is no risk.** The amount of the loan is fixed today
using $D(0.25)$, and the deposit rate is fixed today using
$\frac{D(0.25)}{D(0.75)}$. So every amount is fixed today. At $t_2$ the
deposit is exactly the money paid to the customer, so the bank's net
position is zero. Whether interest rates go up or down, it does not affect
the bank.

## Solved exercises

### Exercise 5.2 (from Exercise Sheet 5)

**Question.** The interest rate for a one-year deposit is a random variable
$R$, equal to 3% with probability 0.3 and 3.5% with probability 0.7. It is
continuously compounded, so over one year a deposit grows by the factor
$e^R$.

(a) Find the expected rate $E(R)$.

(b) Find $e^{E(R)}$, the growth factor using the expected rate.

(c) Find $E(e^R)$, the expected growth factor.

(d) Should $E(e^R)$ be the same as $e^{E(R)}$?

**Solution.**

(a) $`E(R)=0.3\times3\%+0.7\times3.5\%=3.35\%`$.

(b) $`e^{E(R)}=e^{0.3\times3\%+0.7\times3.5\%}=e^{0.0335}=1.034067`$.

(c) Each growth factor is multiplied by its probability:

```math
E(e^R)=0.3\times e^{3\%}+0.7\times e^{3.5\%}=1.034070
```

(d) No. $e^x$ is a convex function, so by Jensen's inequality
$`E(e^R)\geq e^{E(R)}`$, and here $E(e^R)$ is larger. The difference is
very small, because the two values of $R$ are close to each other.

### Exercise 5.4 (from Exercise Sheet 5)

**Question.** The interest rate for a one-year deposit in one year's time
is a random variable $R$. You invest an amount $P$ of £1,000.

(a) Suppose $R$ is the effective rate, so the deposit grows to $(1+R)P$,
and $`1+R\sim\text{LogNormal}(0.03,0.01^2)`$. What is the amount at the end
of the term, and what is its expected value?

(b) Suppose instead $R$ is the continuously compounded rate, so the deposit
grows to $e^RP$, and $`R\sim N(0.03,0.01^2)`$. What is the amount at the end
of the term, and what is its expected value?

**Solution.**

(a) The amount is $`£1{,}000\,(1+R)`$. It is not a fixed number, because
$R$ is random, so it is a random variable. $1+R$ is lognormal, so the amount
is also lognormal, and we can only describe its distribution, for example
its expectation. Using $`E(Y)=e^{\mu+\frac{\sigma^2}{2}}`$ with $\mu=0.03$
and $`\sigma^2=0.01^2`$:

```math
E(\text{amount})=£1{,}000\times e^{0.03+\frac{0.01^2}{2}}=£1{,}000\times e^{0.03005}=£1{,}030.51
```

(b) The amount is $`£1{,}000\,e^R`$. $R$ is normal, so $e^R$ is
$`\text{LogNormal}(0.03,0.01^2)`$, and the same formula gives
$`E(\text{amount})=£1{,}030.51`$.

The two answers are the same, because in both cases the deposit is
multiplied by a growth factor with the same distribution,
$`\text{LogNormal}(0.03,0.01^2)`$.

### Exercise 5.6 (from Exercise Sheet 5)

**Question.** You deposit £100 in a bank account for 10 years. The annual
interest rates $R_i$ (from $t=i-1$ to $t=i$) are modelled as i.i.d. random
variables.

(a) Why do we assume that the interest rates are i.i.d.? Is this realistic?

(b) Suppose $R_i$ is the continuously compounded rate, with
$`R_i\sim N(0.057,\,0.0008)`$. Calculate the mean of the amount after 10
years. Where do you need independence?

(c) Find the probability that the amount will be greater than 110% of its
mean.

(d), (e) Repeat (b) and (c) if instead $R_i$ is the effective rate, with
$`1+R_i\sim\text{LogNormal}(0.057,\,0.0008)`$.

**Solution.**

(a) It makes the calculation easier. It is not realistic: a high rate in
the early years makes high rates in later years more likely, so the rates
are not independent. Also, later rates are more uncertain, so they should
not have the same variance.

(b) After 10 years the amount is

```math
£100\times e^{R_1}\times\dots\times e^{R_{10}}=£100\times e^{W},\qquad W=R_1+\dots+R_{10}
```

A sum of independent normal random variables is normal, and for 10 years
we multiply the mean and the variance by 10, so $`W\sim N(0.57,\,0.008)`$.
Independence is needed here, to add the variances. So $e^W$ is lognormal,
and

```math
E(\text{amount})=£100\times e^{0.57+\frac{0.008}{2}}=£100\times e^{0.574}=£177.54
```

(c) The amount is greater than 110% of its mean when

```math
£100\times e^{W}>1.1\times £100\times e^{0.574}\iff W>0.574+\ln(1.1)=0.669310
```

Standardising with $`Z=\frac{W-0.57}{\sqrt{0.008}}`$:

```math
P(W>0.669310)=P\left(Z>\frac{0.669310-0.57}{0.089443}\right)=P(Z>1.1103)=0.1334
```

so the probability is about 13.3%.

(d), (e) The answers are the same, £177.54 and about 13.3%. In (b) every
year the money is multiplied by $e^{R_i}$, which is
$`\text{LogNormal}(0.057,\,0.0008)`$, and in (d) it is multiplied by
$1+R_i$, which is also $`\text{LogNormal}(0.057,\,0.0008)`$. So every year's
growth factor has the same distribution, the 10-year growth factor has the
same distribution, and the expectation and probability do not change.

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx) shows how a deposit grows when interest rates vary. It compares the amount you get using the average rate with the expected amount under random rates.

Change B5:B9 to set the starting amount, mean rate, rate variance, number of years and target. For example, enter 1.10 in B9 for a target of 110% of the expected amount.

Compare the two amounts in B17:B18. B22 shows the target in pounds, and B25 shows the chance of beating it. The starting values come from Exercise 5.6.
