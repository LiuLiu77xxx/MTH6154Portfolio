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

**Return and rate of return**

If we invest $P_0$ for $T$ years and get back $P_1$, then $P_1-P_0$ is the
return. The rate of return $R$ is the percentage return, i.e. the money we
earn divided by the money we invest:

```math
R=\frac{P_1-P_0}{P_0}
```

All interest rates are annualised, so the annualised rate is

```math
r=\frac{R}{T}
```

where $T$ is the length of the investment in years, e.g. $T=10/365$ for a
10-day deposit.

**Daily compounding**

If we deposit $P$ in the bank for one night at SONIA, then on the next day
deposit the total amount again, and keep doing this for many days, the amount
after $n$ days is

```math
P\left(1+\frac{\text{SONIA}}{365}\right)^n
```

**Yield curve**

The rate for a 10-day deposit is not exactly what we get from compounding
today's SONIA, for two reasons:

1. If the base rate changes, SONIA changes.
2. Deposits for different dates have different supply and demand.

So rates for different dates are different. The yield curve is the graph of
interest rates against maturity (1W, 1M, 1Y, 10Y, 30Y, ...).

In a healthy economy the short end is lower than the long end. Everyone has a
salary and firms have business, so there is plenty of money to save in the
bank. Short-term deposits have more supply, so short-term rates are low. In
the long term, firms need to invest in buildings and factories, and
individuals need to borrow for mortgages. The demand for long-term borrowing
is big, so long-term rates are high. In an unhealthy economy it is the other
way around.

We only know a few values of the yield curve (O/N, 1W, 1M, ...). The rest are
interpolated using sophisticated proprietary models.

**Continuously compounded rates**

If we break $[0,t]$ into $n$ smaller bits, where $n$ is the number of time
chunks, the amount is

```math
P\left(1+\frac{rt}{n}\right)^n
```

If $n\to\infty$ (we compound every millisecond), from calculus this becomes

```math
Pe^{rt}
```

This rate $r$ is called the continuous rate. It is not used in trading, it
just makes the maths easier.

**Instantaneous rate and the yield curve**

$r(t)$ is a given function: the continuous interest rate valid in
$(t, t+\delta t)$. If the rate changes over time, the amount at time $t$ is

```math
Pe^{\int_0^t r(s)\,ds}
```

$`\int_0^t r(s)\,ds`$ is the area under $r$ from $0$ to $t$. Dividing by $t$
gives the average of $r$:

```math
\bar r(t)=\frac{1}{t}\int_0^t r(s)\,ds
```

So the amount is $`Pe^{\bar r(t)\,t}`$, and $\bar r(t)$ is the value of the
yield curve at $t$. If we do this for every $t$ and connect all the points,
we get the whole yield curve.

**Inflation and the real interest rate**

CPI measures the price level of a basket of goods. Inflation is the
percentage increase in CPI over a year:

```math
i=\frac{\mathrm{CPI}_t-\mathrm{CPI}_{t-1}}{\mathrm{CPI}_{t-1}}
```

The real interest rate measures the rate of return after adjusting for
inflation, i.e. how many more things we can buy after one year:

```math
1+r_{\text{real}}=\frac{1+r}{1+i},\qquad r_{\text{real}}\approx r-i
```

where $r$ is the nominal rate and $i$ is the inflation rate. The
approximation works when $r$ and $i$ are small.

**Nominal vs effective rate**

The nominal rate is the rate written on the quote or contract. It is not
what you actually pay when the interest is compounded more than once a
year. The effective rate is how much the money actually grows in one year:

```math
r_{\text{eff}}=\left(1+\frac{r}{n}\right)^n-1
```

where $n$ is the number of times interest is compounded per year. Rates with
different compounding frequencies cannot be compared directly, and the
nominal rate can be misleading, so the regulator (FCA) requires lenders to
show the APR (Annual Percentage Rate), which is the effective rate.

## My example

I won the lottery and want to put all £80,000 in a savings account for 30
years. There are two accounts:

- Account A: nominal rate 4.23%, compounded annually ($n=1$).
- Account B: nominal rate 4.17%, compounded monthly ($n=12$).

UK CPI inflation was 3.6% in the 12 months to October 2026 (ONS). I assume
the interest rates and inflation stay the same for 30 years.

**Step 1: amount after 30 years**

```math
A:\quad 80000\left(1+\frac{0.0423}{1}\right)^{1\times 30}=277250.36
```

```math
B:\quad 80000\left(1+\frac{0.0417}{12}\right)^{12\times 30}=278901.32
```

So A gives £277,250.36 and B gives £278,901.32.

**Step 2: effective rates**

```math
A:\quad r_{\text{eff}}=\left(1+\frac{0.0423}{1}\right)^{1}-1=4.23\%
```

This is the same as the nominal rate because $n=1$.

```math
B:\quad r_{\text{eff}}=\left(1+\frac{0.0417}{12}\right)^{12}-1=4.2506\%
```

**Step 3: real rates**

```math
A:\quad r_{\text{real}}=\frac{1+0.0423}{1+0.036}-1=0.6081\%,\qquad
r_{\text{real}}\approx 4.23\%-3.6\%=0.63\%
```

```math
B:\quad r_{\text{real}}=\frac{1+0.042506}{1+0.036}-1=0.6280\%,\qquad
r_{\text{real}}\approx 4.2506\%-3.6\%=0.6506\%
```

The approximation is about 0.02% too high for both accounts.

**Conclusion**

If we only look at the nominal rate, we choose A. This is wrong, because B
is compounded 12 times a year, so the interest earned every month also earns
interest, and over one year B grows more than A. After 30 years B gives
£1,650.96 more than A. After 3.6% inflation the real rate is only about
0.6%, so the purchasing power of the money hardly grows.

## Solved exercises

### Exercise 1.1 (from Exercise Sheet 1)

**Question.** Suppose you put £700 in a bank account with nominal interest
rate 3%.

(a) How much money will be in the account three years from now if the
interest is compounded (i) annually, (ii) monthly, (iii) semi-annually,
(iv) continuously?

(b) Find the effective interest rate for each case.

(c) Suppose the inflation rate is 2%. Calculate the inflation-adjusted
interest rate for each case.

(d) Suppose interest is compounded semi-annually. How long will it take for
the bank balance to grow to £1,000?

**Solution.**

(a) Here $P=700$, $r=0.03$ and $T=3$. The amount is
$P\left(1+\frac{r}{n}\right)^{nT}$, and $Pe^{rT}$ for continuous
compounding.

| Compounding | $n$ | Amount after 3 years |
|---|---|---|
| (i) annually | 1 | $700(1+0.03)^{3}=764.91$ |
| (ii) monthly | 12 | $700\left(1+\frac{0.03}{12}\right)^{36}=765.84$ |
| (iii) semi-annually | 2 | $700\left(1+\frac{0.03}{2}\right)^{6}=765.41$ |
| (iv) continuously | | $700e^{0.03\times 3}=765.92$ |

(b) The effective rate only looks at one year:
$r_{\text{eff}}=\left(1+\frac{r}{n}\right)^n-1$, and $e^{r}-1$ for continuous
compounding (put $P=1$ and $T=1$ in $Pe^{rT}$).

(c) The inflation-adjusted rate is
$r_{\text{real}}=\frac{1+r_{\text{eff}}}{1+0.02}-1$.

| Compounding | (b) $r_{\text{eff}}$ | (c) $r_{\text{real}}$ |
|---|---|---|
| (i) annually | 3.0000% | 0.9804% |
| (ii) monthly | 3.0416% | 1.0212% |
| (iii) semi-annually | 3.0225% | 1.0025% |
| (iv) continuously | 3.0455% | 1.0250% |

(d) We need $T$ such that

```math
700\left(1+\frac{0.03}{2}\right)^{2T}=1000
\quad\Longrightarrow\quad
1.015^{2T}=\frac{1000}{700}
```

Taking $\ln$ of both sides and using $\ln(a^b)=b\ln a$:

```math
2T\ln(1.015)=\ln\left(\frac{1000}{700}\right)
\quad\Longrightarrow\quad
T=\frac{\ln(1000/700)}{2\ln(1.015)}\approx 11.98 \text{ years}
```

Interest is only paid every half year, so the balance reaches £1,000 after
12 years.

### Exercise 1.7 (from Exercise Sheet 1)

**Question.** Suppose a bank offers interest that is continuously compounded
at nominal rate 4%, but offers an introductory interest rate of 3% for the
first year.

(a) Let $r(t)$ denote the interest rate at time $t$ (in years). Sketch the
graph of $r(t)$.

(b) By splitting the integral at $t=1$, find the yield curve $\bar r(t)$ and
sketch its graph.

(c) If you deposit £500 in the bank today, how much will you have in the bank
after three years?

**Solution.**

(a) The rate is 3% in the first year and 4% after that:

```math
r(t)=\begin{cases} 0.03, & t<1 \\ 0.04, & t\ge 1 \end{cases}
```

The graph is a step: it jumps from 3% to 4% at $t=1$ (blue line below).

(b) The yield curve is $`\bar r(t)=\frac{1}{t}\int_0^t r(s)\,ds`$.

If $t\le 1$, then $`\int_0^t 0.03\,ds=0.03t`$, so $\bar r(t)=0.03$.

If $t>1$, we split the integral at $t=1$:

```math
\int_0^t r(s)\,ds=\int_0^1 0.03\,ds+\int_1^t 0.04\,ds=0.03+0.04(t-1)=0.04t-0.01
```

so

```math
\bar r(t)=0.04-\frac{0.01}{t}
```

$\bar r(t)$ is flat at 3% until $t=1$, has no jump at $t=1$, and then
increases towards 4% but never reaches it (orange line below).

![Graph of r(t) and the yield curve](../images/01-ex7.png)

(c) Since $3>1$, $`\bar r(3)=0.04-\frac{0.01}{3}=3.6667\%`$, so after three
years we have

```math
500e^{\bar r(3)\times 3}=500e^{0.11}=558.14
```

Check: $\bar r(3)\times 3=0.03\times 1+0.04\times 2=0.11$.

### Exercise 1.10 (from Exercise Sheet 1)

**Question.** Derive a formula that expresses a nominal interest rate $r_n$
that is compounded $n$ times a year in terms of a nominal interest rate
$r_m$ that is compounded $m$ times a year, assuming that both give rise to
the same effective interest rate.

**Solution.** The two effective rates are equal, and the $-1$ on both sides
cancels:

```math
\left(1+\frac{r_n}{n}\right)^{n}=\left(1+\frac{r_m}{m}\right)^{m}
```

Taking the $n$-th root of both sides:

```math
1+\frac{r_n}{n}=\left(1+\frac{r_m}{m}\right)^{m/n}
```

Subtracting 1 and multiplying by $n$:

```math
r_n=n\left[\left(1+\frac{r_m}{m}\right)^{m/n}-1\right]
```

Check: if $m=n$, this gives $r_n=r_m$.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx) is a compound
interest calculator: it shows how much an investment grows, and what
effective and real rates it earns, for different compounding frequencies.

Change only the four yellow input cells, and everything else updates
automatically.

In the output table, compare the rows. Compounding more often raises the
final amount, but the gains get smaller and smaller, so daily compounding is
almost the same as continuous compounding.
