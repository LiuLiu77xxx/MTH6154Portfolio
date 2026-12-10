# 3. Immunisation

[Back to contents](../README.md)

## Summary

**Market risk and immunisation**

The NPV of a sequence of cash flows depends on the interest rate, so we
write it as $\text{NPV}(r)$. Immunisation is protecting against interest
rate risk; investment bankers call it hedging.

For example, suppose we borrow money to buy a house and repay a fixed amount
every month. If rates go up, the borrower gains: the monthly payments are
fixed, so their present value goes down, and in today's money we owe less
than we borrowed. If rates go down, the borrower loses.

Near the prevailing rate $r_0$, $\text{NPV}(r)$ has one of four shapes: it
goes down through zero, it goes up through zero, or it touches zero from
above or from below:

![Four shapes of NPV(r) near the prevailing rate r0](../images/03-shapes.png)

In the top two shapes the slope at $r_0$ is not zero, so when $r$ changes a
little, the NPV changes clearly: this is market risk. In the bottom two
shapes the curve is flat at $r_0$, i.e. $\text{NPV}'(r_0)=0$, so if $r$
moves a little, the NPV hardly changes and we are indifferent.

**Immunisation to zero and first order**

A sequence of cash flows is immune to zero order if

```math
\text{NPV}(r_0)=0
```

where $r_0$ is the current rate. This is the same as assets and liabilities
being balanced: the present value of the positive cash flows equals the
present value of the negative ones.

It is immune to first order if

```math
\text{NPV}(r_0)=0\quad\text{and}\quad \text{NPV}'(r_0)=0
```

We need the second condition because otherwise, when the rate changes, the
NPV also changes, and that causes market risk.

In banking, $\text{NPV}'(r_0)$ is called Delta, $\Delta$. If $\Delta=0$, we
say our position (all the cash flows we hold) is delta neutral, or hedged.

**Gamma and Reddington immunisation**

After first-order immunisation, if the rate moves a bit more, the U shape
makes money and the ∩ shape loses money. We tell them apart with the second
derivative $\text{NPV}''(r_0)$, which in trading is called Gamma, $\Gamma$.
Long gamma means $\text{NPV}''(r_0)>0$ and short gamma means
$\text{NPV}''(r_0)<0$.

A sequence of cash flows is Reddington immunised if

```math
\text{NPV}(r_0)=0,\qquad \text{NPV}'(r_0)=0,\qquad \text{NPV}''(r_0)\ge 0
```

i.e. it is immune to zero order and to first order, and it is long gamma.
Then $\text{NPV}(r)$ near $r_0$ is a U shape with its lowest point at $r_0$
on the $r$-axis, so if the rate moves a bit in either direction, we make
money.

But if the rate moves a lot, we don't know what happens: $\text{NPV}(r_0)$,
$\text{NPV}'(r_0)$ and $\text{NPV}''(r_0)$ only tell us what happens near
$r_0$, not the shape of the whole curve.

**It does not matter which type of rate we use**

Suppose team A uses an annually compounded rate $r_A$ and team B uses a
continuously compounded rate $r_B$, for the same cash flows. They are in the
same market, so their one-year discount factors are the same,
$\frac{1}{1+r_A}=e^{-r_B}$, and so their NPVs are the same.

But their Deltas are different. Since $r_B=\ln(1+r_A)$, by the chain rule

```math
\Delta_A=\Delta_B\cdot\frac{\partial r_B}{\partial r_A}=\frac{\Delta_B}{1+r_A}
```

The factor $\frac{1}{1+r_A}$ is positive and not zero, so $\Delta_A$ and
$\Delta_B$ have the same sign, and $\Delta_A=0$ if and only if $\Delta_B=0$.
The same is true for the second derivatives when $\Delta=0$. So both teams
agree on whether the cash flows are Reddington immune: Reddington
immunisation is independent of what rates we use.

**Assets, liabilities, duration and convexity**

If we separate the positive cash flows (assets) from the negative ones
(liabilities), then

```math
\text{NPV}(r)=\text{NPV}_+(r)-\text{NPV}_-(r)
```

so the cash flows are immune to zero order if
$`\text{NPV}_+(r_0)=\text{NPV}_-(r_0)`$, to first order if also
$`\text{NPV}_+'(r_0)=\text{NPV}_-'(r_0)`$, and Reddington immune if also
$`\text{NPV}_+''(r_0)\ge\text{NPV}_-''(r_0)`$.

The duration $\tau$ of a sequence of positive cash flows is the weighted
average of the times at which we are paid, weighted by the present value of
each cash flow. In other words, it is the average time until we get paid, in
years. With a continuously compounded rate $r$,

```math
\tau=-\frac{\text{NPV}_+'(r)}{\text{NPV}_+(r)}
```

So the cash flows are immune to first order if and only if
$`\text{NPV}_+=\text{NPV}_-`$ and $`\tau_+=\tau_-`$.

The convexity $c$ is the weighted average of $t^2$, weighted by the present
value, and $`c=\frac{\text{NPV}_+''(r)}{\text{NPV}_+(r)}`$. The cash flows are
Reddington immune if and only if $`\text{NPV}_+=\text{NPV}_-`$,
$`\tau_+=\tau_-`$ and $`c_+\ge c_-`$.

## My example

A company will receive two customer payments of £50,000, at the end of
years 2 and 6 (assets), and has to repay two loans of £50,000, at the end of
years 3 and 5 (liabilities). The interest rate is the Bank of England Bank
Rate, 4% (5 November 2026). We assume it is continuously compounded and
stays constant.

**Step 1: present values.**

```math
\text{NPV}_+=50{,}000e^{-0.04\times 2}+50{,}000e^{-0.04\times 6}=£85{,}487.21
```

```math
\text{NPV}_-=50{,}000e^{-0.04\times 3}+50{,}000e^{-0.04\times 5}=£85{,}282.56
```

They are not equal: the company's NPV is $`\text{NPV}_+-\text{NPV}_-=£204.65>0`$,
so it is not immune to zero order, but it is close.

**Step 2: durations.**

```math
\tau_+=\frac{2\times 50{,}000e^{-0.08}+6\times 50{,}000e^{-0.24}}{85{,}487.21}=3.84\text{ years}
```

```math
\tau_-=\frac{3\times 50{,}000e^{-0.12}+5\times 50{,}000e^{-0.20}}{85{,}282.56}=3.96\text{ years}
```

The liabilities have the longer duration, so the cash flows are not immune
to first order. Their present value is more sensitive to the rate, so if rates go up
the company gains, and if rates go down it loses.

**Step 3: convexities.**

```math
c_+=\frac{2^2\times 50{,}000e^{-0.08}+6^2\times 50{,}000e^{-0.24}}{85{,}487.21}=18.72,\qquad
c_-=\frac{3^2\times 50{,}000e^{-0.12}+5^2\times 50{,}000e^{-0.20}}{85{,}282.56}=16.68
```

The assets have the larger convexity, because they are more spread out
(years 2 and 6 instead of 3 and 5).

**Step 4: what happens if the rate changes.**

| Rate | $`\text{NPV}_+`$ (£) | $`\text{NPV}_-`$ (£) | NPV (£) | Change (£) |
|---|---|---|---|---|
| 3% | 88,851.74 | 88,731.96 | 119.78 | −84.87 |
| 4% | 85,487.21 | 85,282.56 | 204.65 | |
| 5% | 82,282.78 | 81,975.44 | 307.34 | +102.69 |

This matches Step 2: when the rate rises the company gains, and when it falls
the company loses. Also, the gain (£102.69) is larger than the loss
(£84.87), because the assets have the larger convexity, so the curve bends
upwards.

## Solved exercises

### Exercise 3.1 (from Exercise Sheet 3)

**Question.** Find the duration of a perpetuity. Before any calculation, try
to guess intuitively what happens to the duration if the interest rate is
very large or very small.

**Solution.**

*Guess.* The larger the rate, the smaller the duration. If the rate is very
large, future money is worth almost nothing today, so almost all the weight
is on the first payment and the duration is close to 1 year. If the rate is
close to 0, all the payments have about the same weight, so the duration is
the average of $1,2,3,\dots$, which goes to infinity.

*Calculation.* Let $r$ be the annually compounded rate and
$\beta=\frac{1}{1+r}$. The payment $C$ in year $i$ has present value
$C\beta^i$, so we can cancel $C$:

```math
\tau=\frac{1\cdot C\beta+2\cdot C\beta^2+3\cdot C\beta^3+\cdots}{C\beta+C\beta^2+C\beta^3+\cdots}=\frac{\sum_{i=1}^{\infty}i\beta^i}{\sum_{i=1}^{\infty}\beta^i}
```

The denominator is a geometric series, $\sum_{i=1}^{\infty}\beta^i=\frac{\beta}{1-\beta}$.
For the numerator, we differentiate $\sum_{i=1}^{\infty}x^i=\frac{x}{1-x}$
with respect to $x$, using the quotient rule on the right:

```math
\sum_{i=1}^{\infty}i\,x^{i-1}=\frac{1\cdot(1-x)-x\cdot(-1)}{(1-x)^2}=\frac{1}{(1-x)^2}
```

Multiplying both sides by $x$ gives $`\sum_{i=1}^{\infty}i\,x^i=\frac{x}{(1-x)^2}`$,
so with $x=\beta$,

```math
\tau=\frac{\beta/(1-\beta)^2}{\beta/(1-\beta)}=\frac{1}{1-\beta}
```

Since $1-\beta=\frac{r}{1+r}$,

```math
\tau=\frac{1+r}{r}=1+\frac{1}{r}
```

Check: as $r\to\infty$, $\tau\to 1$, and as $r\to 0$, $\tau\to\infty$, as we
guessed.

### Exercise 3.3 (from Exercise Sheet 3)

**Question.** A pension fund has liabilities of £20 million due in 10 years'
time and £40 million due in 15 years' time, and has assets consisting of
$P$ million pounds worth of 25-year zero-coupon bonds (i.e. an asset that pays
$P$ million pounds in 25 years' time) and $Q$ million pounds in the bank. Suppose the
interest rate is 7% and is continuously compounded.

(a) By calculating present values and durations, find the values of $P$ and
$Q$ that achieve first-order immunisation.

(b) By calculating convexities, decide whether these values of $P$ and $Q$
also achieve Reddington immunisation.

(c) Explain briefly why the pension fund could not achieve first-order
immunisation if instead of 25-year zero-coupon bonds they own 5-year
zero-coupon bonds (i.e. an asset that pays a fixed sum in 5 years' time).

**Solution.** All amounts are in £ million. Let $\beta=e^{-0.07}$, so a cash
flow $C$ at time $t$ has present value $C\beta^t$.

(a) For the liabilities:

```math
\text{PV}_L=20\beta^{10}+40\beta^{15}=23.93,\qquad
\tau_L=\frac{10\times 20\beta^{10}+15\times 40\beta^{15}}{\text{PV}_L}=12.92\text{ years}
```

The assets are $Q$ in the bank at time 0 and the bond, with present value
$B=P\beta^{25}$ at time 25:

```math
\text{PV}_A=Q+B,\qquad \tau_A=\frac{0\times Q+25B}{\text{PV}_A}
```

First-order immunisation needs $\text{PV}_A=\text{PV}_L$ and
$\tau_A=\tau_L$, so

```math
25B=\tau_L\times\text{PV}_L=309.28\quad\Longrightarrow\quad B=12.37
```

```math
P=\frac{B}{\beta^{25}}=\frac{12.37}{0.1738}=71.2,\qquad Q=\text{PV}_L-B=23.93-12.37=11.6
```

So the fund should hold £71.2m of 25-year bonds and £11.6m in the bank.

(b) Convexity is the same as duration with $t^2$ instead of $t$:

```math
c_A=\frac{0^2\times Q+25^2B}{\text{PV}_A}=\frac{625\times 12.37}{23.93}=323.1,\qquad
c_L=\frac{10^2\times 20\beta^{10}+15^2\times 40\beta^{15}}{\text{PV}_L}=173.1
```

Since $c_A\ge c_L$, the position is also Reddington immunised.

(c) With 5-year bonds the assets would pay at times 0 and 5, so their
duration would be at most 5 years. The liabilities' duration is 12.92
years, which is too large, so the durations could never be equal.

### Exercise 3.9 (from Exercise Sheet 3)

**Question.** On Friday 10 March 2023, Silicon Valley Bank (SVB) collapsed.
This bank took in lots of deposits (~\$189 billion) from Silicon Valley
venture capital, and lent it to the US Government by buying long-dated US
Treasury bonds. Given this information, and the contents of the lesson, what
do you think might have happened?

**Solution.** SVB's assets were long-dated US Treasury bonds, which have a
long duration. Its liabilities were the customers' deposits, which can be
withdrawn at any time, so they have a short duration. The durations did not
match, so SVB was not immunised.

In 2022 and early 2023, US interest rates rose very quickly. When rates
increase a lot, the present value of long-dated bonds falls a lot. But the
deposits hardly change, because SVB still has to pay them back in full. So
the assets fell while the liabilities did not, and SVB lost money.

Then there was a bank run. Depositors heard that SVB had lost money and were
afraid they could not get their money back, so they went to withdraw it. The
bank did not have so much cash, because it had used the deposits to buy the
bonds, so it had to sell the bonds. Before, the loss was only on paper: if
SVB did not sell, it could wait for rates to fall again. But now it had to
sell, so the loss became real. Then more and more people withdrew their
money, a vicious circle, and SVB collapsed.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx) checks
whether a company's assets and liabilities are immunised against small
changes in interest rates. It starts with the company in **My example**.

Change the rate in B5 and the cash flow amounts and times in B8:C11. The
sheet shows the present value, duration and convexity of the assets and the
liabilities, and the company's NPV at different rates.

In B23:B25, the first check looks for equal present values. The second also
needs equal durations. The third needs both checks to pass and the asset
convexity to be at least as high as the liability convexity.

Try Exercise 3.3 with the rate at 7%. With the numbers from the exercise
(11.55803 at time 0 and 71.19127 at time 25, not rounded to one decimal
place), all three checks should say **Yes**.
