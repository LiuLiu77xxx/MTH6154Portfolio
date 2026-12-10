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

After first order immunisation, if the rate moves a bit more, the U shape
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

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 3.x (from Exercise Sheet 3)

Question, then your solution.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx): what it
does, which cells to change and what to look at.
