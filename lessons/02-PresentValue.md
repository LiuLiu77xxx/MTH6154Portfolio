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
interest: to compare £1 today with £1 in one year, we have to multiply £1
today by the exchange rate $1+r$.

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
$r\to -1$, $f(r)\to +\infty$, and as $r\to\infty$, $f(r)\to C_0<0$. So by the
intermediate value theorem the IRR exists, and it is unique because $f(r)$ is
decreasing: the curve always goes down, so it can only cross zero once.

If the signs change more than once, for example negative, positive,
negative, there may be more than one IRR. If all the cash flows are
positive, the IRR does not exist.

## My example

An alumnus wants to set up a scholarship for the maths department, paying
£3,000 a year forever. The interest rate is the Bank of England Bank Rate,
4% (5 November 2026). We assume it is compounded annually and stays
constant.

**Step 1.** If the first scholarship is paid in one year, the alumnus must
put in

```math
\text{NPV}=\frac{C}{r}=\frac{3000}{0.04}=£75{,}000
```

This is enough because the interest each year is
$`75{,}000\times 4\%=£3{,}000`$, exactly one scholarship, so the fund only
pays out the interest and the £75,000 is never used up.

**Step 2.** If the first scholarship is paid today, we pay £3,000 now and
then a perpetuity starting in one year, so

```math
\text{NPV}=3000+\frac{3000}{0.04}=£78{,}000
```

The payment today does not need discounting, because $D(0)=1$.

**Step 3.** If the student starts in five years and the first scholarship is
paid at the end of year 5, then by Step 1 the fund must hold £75,000 at the
end of year 4. We discount this back four years with the one-year discount
factor $\beta=\frac{1}{1+r}$:

```math
\text{NPV}=75{,}000\,\beta^4=\frac{75{,}000}{1.04^4}=£64{,}110.31
```

This is less than £75,000 because the fund pays nothing for the first four
years. It only earns interest, and the interest fills the gap: the money
grows to £75,000 by the end of year 4.

**Step 4.** Suppose the alumnus has put in £75,000 at 4% and then the rate
changes. If the rate falls to 3.5%, we need

```math
\frac{3000}{0.035}=£85{,}714.29
```

because we earn less interest: £75,000 only earns £2,625 a year, which is
£375 short, so the £75,000 is not enough. If the rate rises to 4.5%, we only
need

```math
\frac{3000}{0.045}=£66{,}666.67
```

because the same money earns more interest: £75,000 earns £3,375 a year,
which is £375 more than we need.

This is market risk. At 4% the fund is balanced: we never use the £75,000
and only give the students the interest we earn. But if the rate changes,
the balance is broken. A higher rate is good for us, because we earn more,
or we could have saved less. A lower rate is bad, because we earn less, so
we need to save more if we still want to give the students £3,000 a year.

## Solved exercises

### Exercise 2.2 (from Exercise Sheet 2)

**Question.** After graduation you have two job offers, both for a fixed term
of 3 years:

- Company A offers you a salary of £65,000 at the end of the first year,
  £75,000 at the end of the second year, and £115,000 at the end of your
  final year.
- Company B offers you a signing bonus of £15,000 when you start the job,
  and then a constant salary of £79,000 at the end of each of the three
  years.

By comparing the present values of the pay packages, determine which company
offers the better deal if the interest rate is 3.75% and is compounded
(a) annually, (b) continuously.

**Solution.**

(a) With annual compounding, $D(t)=\frac{1}{(1+r)^t}$ and $r=0.0375$.

```math
\text{PV}_A=\frac{65{,}000}{1.0375}+\frac{75{,}000}{1.0375^2}+\frac{115{,}000}{1.0375^3}=£235{,}302.31
```

The signing bonus is paid today, so it is not discounted:

```math
\text{PV}_B=15{,}000+\frac{79{,}000}{1.0375}+\frac{79{,}000}{1.0375^2}+\frac{79{,}000}{1.0375^3}=£235{,}276.57
```

A is better, by £25.74.

(b) With continuous compounding, $D(t)=e^{-rt}$.

```math
\text{PV}_A=65{,}000e^{-0.0375}+75{,}000e^{-0.0375\times 2}+115{,}000e^{-0.0375\times 3}=£234{,}952.09
```

```math
\text{PV}_B=15{,}000+79{,}000\left(e^{-0.0375}+e^{-0.0375\times 2}+e^{-0.0375\times 3}\right)=£234{,}978.28
```

Now B is better, by £26.19.

The answer changes because the continuously compounded rate has a higher
effective rate, $e^{0.0375}-1\approx 3.82$%, so future money is discounted
more. Most of A's money comes later, and the later the money, the more it is
discounted, so A is affected more.

### Exercise 2.3 (from Exercise Sheet 2)

**Question.** You buy a car with a loan of £12,000, to be repaid in 36 equal
monthly instalments, the first one in a month's time. The interest rate is
6%, compounded monthly. Calculate the monthly instalment.

**Solution.** The monthly rate is 6% / 12 = 0.5%, so the one-month discount
factor is $\beta=\frac{1}{1.005}$. Let $C$ be the monthly instalment.

The present value of the 36 payments equals £12,000, because our asset
equals our liability: the present value of the positive cash flows equals
the present value of the negative ones, $`\text{NPV}_+=\text{NPV}_-`$. So

```math
12{,}000=C\beta+C\beta^2+\cdots+C\beta^{36}=C\left(\beta+\beta^2+\cdots+\beta^{36}\right)
```

The bracket is a geometric sum with $x=\beta$, $a=1$ and $b=36$, so

```math
\beta+\beta^2+\cdots+\beta^{36}=\frac{\beta-\beta^{37}}{1-\beta}
```

and

```math
C=\frac{12{,}000}{\dfrac{\beta-\beta^{37}}{1-\beta}}=£365.06
```

In total we pay back $36C\approx £13{,}142.28$, and the extra
£1,142.28 is the interest paid to the bank.

### Exercise 2.6 (from Exercise Sheet 2)

**Question.** Consider the cash flows $C_0=-10{,}000$, $C_1=20{,}800$ and
$C_2=-10{,}815$ (in £) at times $t_0=0$, $t_1=1$, $t_2=2$.

(a) Write down the net present value as a function of the yearly compounded
interest rate $r$, $\text{NPV}(r)$.

(b) What kind of equation do you need to solve to find the value of $r$ for
which $\text{NPV}(r)=0$? Hint: change to the variable $\beta=1/(1+r)$.

(c) What is the internal rate of return of this investment? Do you notice
something funny? What is going on?

(d) What happens to the IRR if rates go up or down a bit?

**Solution.**

(a)

```math
\text{NPV}(r)=-10{,}000+\frac{20{,}800}{1+r}-\frac{10{,}815}{(1+r)^2}
```

(b) With $\beta=\frac{1}{1+r}$, $\text{NPV}(r)=0$ becomes a quadratic
equation in $\beta$:

```math
-10{,}000+20{,}800\beta-10{,}815\beta^2=0
\quad\Longleftrightarrow\quad
10{,}815\beta^2-20{,}800\beta+10{,}000=0
```

(c) By the quadratic formula,

```math
\beta=\frac{20{,}800\pm\sqrt{20{,}800^2-4\times 10{,}815\times 10{,}000}}{2\times 10{,}815}=\frac{20{,}800\pm\sqrt{40{,}000}}{21{,}630}=\frac{20{,}800\pm 200}{21{,}630}
```

so $\beta_1=\frac{21{,}000}{21{,}630}\approx 0.9709$ and
$\beta_2=\frac{20{,}600}{21{,}630}\approx 0.9524$. Since
$r=\frac{1}{\beta}-1$, we get $r_1=3$% and $r_2=5$%.

There are two IRRs, because the curve crosses zero twice. This is because
the signs change twice: negative, positive, negative. The theorem only works
when the first cash flow is negative and all the others are positive (or the
other way around), so here the IRR is not well defined.

(d) The IRR does not change. It is only decided by the cash flows of the
investment, so it is not affected by the interest rate.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx) shows how much
you need today to fund a scholarship that pays every year forever.

Change the yellow cells B5 to B7 for the yearly payment, interest rate and
first payment year. Use a rate above 1% so all five rates in the table
are positive. Look at B10 to B12 to compare the three start dates, then
check the table below to see how the amount changes with the rate.
