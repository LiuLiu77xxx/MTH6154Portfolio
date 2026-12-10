# 2. Present value

[Back to contents](../README.md)

## Summary

**Present value and discount factor**

The present value of a cash flow $C$ paid at time $t$ is the amount we must deposit now,
so that at time $t$ we get $C$. The discount factor $D(t)$ is the present
value of £1 paid at time $t$, i.e. what £1 at time $t$ is worth today. So

```math
PV=C\cdot D(t)
```

We cannot simply add £1 today and £1 in one year, because money earns
interest: to compare £1 today with £1 in one year, we have to multiply by the
exchange rate $1+r$.

For a yearly compounded rate and for a continuously compounded rate:

```math
D(t)=\frac{1}{(1+r)^t},\qquad D(t)=e^{-rt}
```

There are many ways of quoting rates, such as yearly or continuously
compounded rates, and they are all conventions. The discount factor is the
real thing: whichever rate we use, we get the same $D(t)$.

**Net present value**

The net present value (NPV) of cash flows $C_1,\dots,C_n$ paid at times
$t_1,\dots,t_n$ is the sum of their present values:

```math
\text{NPV}=C_1D(t_1)+C_2D(t_2)+\cdots+C_nD(t_n)
```

In the real world, different dates have different rates (the yield curve).
But in this module we assume the rate is the same for all dates, because
otherwise the calculation would be too complicated.

**Geometric sums and perpetuities**

If we get the same cash flow $C$ every year and $\beta=\frac{1}{1+r}$ is the
one-year discount factor, then

```math
\text{NPV}=C\beta+C\beta^2+\cdots+C\beta^n=C\left(\beta+\beta^2+\cdots+\beta^n\right)
```

The bracket is a geometric sum: a sum like $x^a+x^{a+1}+\cdots+x^b$, where
the exponents are in sequence. If we call it $S$, then
$xS=x^{a+1}+\cdots+x^b+x^{b+1}$, so $S-xS=x^a-x^{b+1}$ and

```math
S=\frac{x^a-x^{b+1}}{1-x}
```

When $\lvert x\rvert<1$, $x^n\to 0$ as $n\to\infty$, so if the sum goes on
forever we get the geometric series

```math
\sum_{i=1}^{\infty}x^i=\frac{x}{1-x}
```

A perpetuity pays the same amount every year forever. Using the geometric
series with $x=\beta$, its NPV is

```math
\text{NPV}=\frac{C}{r}
```

For example, £50k a year forever with $r=3.75$% has NPV
£50,000 / 0.0375 = £1.33m. The NPV is finite because the further in the future
the money is, the less it is worth today: $\beta^i\to 0$, so the sum of all
the payments is a limited number. This needs $r>0$, so that $\beta<1$.

**Assets, liabilities and market risk**

An asset is a positive cash flow, the money coming in, and a liability is a
negative cash flow, the money we owe and have to pay out. $`\text{NPV}_+`$ is
the present value of the assets and $`\text{NPV}_-`$ is the present value of
the liabilities. They are balanced (or flat) if

```math
\text{NPV}_+=\text{NPV}_-
```

i.e. the money coming in exactly equals the money going out, so we can pay
all our liabilities and have no money left over.

But this only holds at the current rate $r$. Market risk is losing money
unexpectedly because something financial changes. For example, if we put
£1.33m in the trust fund and the rate goes down, each year we get less than
£50k of interest, so the £1.33m is not enough. If the rate goes up, we get
more interest, so we have cash in excess.

Other types of risk:

- Reputational risk: the reputation of a firm is damaged, so customers do
  not want to work with it.
- Credit risk: someone who owes us money cannot pay it back at all.
- Settlement risk: someone will pay, but not on the agreed date.

**Internal rate of return (IRR)**

The IRR of cash flows $C_0,C_1,\dots,C_n$ at times $0,t_1,\dots,t_n$ is the
rate $r$ such that the NPV equals zero:

```math
f(r)=C_0+\frac{C_1}{(1+r)^{t_1}}+\cdots+\frac{C_n}{(1+r)^{t_n}}=0
```

The IRR is the investment's own interest rate. It is like a bank rate with
the same effect: if we put the money in a bank at the IRR, we would get
exactly the cash flows of the investment. If the IRR is larger than the
prevailing interest rate, the bank would give us less, so the investment is
good and NPV $>0$. If the IRR is smaller, the bank gives more interest, so
the investment is bad and NPV $<0$.

If $C_0<0$ and $C_1,\dots,C_n>0$, the IRR exists and is unique. As
$r\to -1$, the denominators $(1+r)^{t_i}$ go to 0, so the present values of
the future cash flows get larger and larger, and $f(r)\to +\infty$. As
$r\to\infty$, the future money is worth less and less today, so only $C_0$ is
left and $f(r)\to C_0<0$. So by the intermediate value theorem the IRR
exists, and it is unique because $f(r)$ is decreasing: the curve always goes
down, so it can only cross zero once.

If the signs change more than once, for example negative, positive,
negative, there may be more than one IRR. If all the cash flows are
positive, the IRR does not exist.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 2.x (from Exercise Sheet 2)

Question, then your solution.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx): what it
does, which cells to change and what to look at.
