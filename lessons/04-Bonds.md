# 4. Bonds

[Back to contents](../README.md)

## Summary

**What is a bond?**

A bond is similar to a loan. The issuer, for example a company or a
government, is the borrower, and the holder is the lender: an investor who
pays money today and is paid back later.

A bond makes two types of payments. Coupons are smaller regular fixed
amounts, like interest. The face value $F$ is a large sum paid at the end,
like the amount lent. On the last date the holder receives the last coupon
and the face value. More precisely, the final payment is $R\cdot F$, where
the redemption rate $R$ is the fraction of the face value paid back,
typically $`R=100\%`$.

For example, a 10-year bond with face value £1m and semi-annual coupons at
rate 3% pays a coupon $`C=\frac{3\%}{2}\times £1\text{m}=£15{,}000`$ every half
year, 20 times in total, and £1m at the end.

The payments are fixed in the contract. So if interest rates go up, the
holder still receives the same cash flows, but their present value goes
down: the value of the bond goes down. If rates go down, its value goes up.

Bonds issued by companies are called corporate bonds and carry more credit
risk. Bonds issued by governments are called sovereign bonds. They are
typically less risky, but they usually pay less. For example, suppose
Coca-Cola and a small, unknown company, RandomCola, issue identical bonds.
Coca-Cola is a large, well-known company, so it is less likely to default.
RandomCola is more likely to default, and then the holder may get neither
the coupons nor the face value back. So the Coca-Cola bond is worth more.

**Zero-coupon bonds and no-arbitrage**

A zero-coupon bond pays no coupons: it pays an amount $P$ only once, at
time $T$. Zero-coupon bonds are typically short term (less than one year),
for example US and UK Treasury Bills.

Intuitively, its price today should be its present value $D(T)\cdot P$,
and with a continuously compounded rate $r$, $D(T)=e^{-rT}$. We can prove
this using arbitrage, which means making money with no risk.

Suppose someone quotes the bond at a price $P_0<e^{-rT}P$. Then we buy it.
At $t=0$, we borrow $P_0$ from the bank to buy the bond. At $t=T$, we
receive $P$ and pay the bank back $e^{rT}P_0$, the loan with interest. What
is left is

```math
P-e^{rT}P_0=e^{rT}\left(e^{-rT}P-P_0\right)>0
```

It is positive because $P_0$ is smaller than the present value today, so
even after paying the interest we still make money.

If instead $P_0>e^{-rT}P$, we sell. At $t=0$, we write a promise to pay $P$
at $t=T$. This promise is a bond. We sell it for $P_0$ and save $P_0$ in the
bank. At $t=T$, the bank gives us $e^{rT}P_0$, the money plus interest. We
pay $P$ to the holder, and what is left is pure profit:

```math
e^{rT}P_0-P=e^{rT}\left(P_0-e^{-rT}P\right)>0
```

In the real world there is no arbitrage, so the price of the bond must be
$e^{-rT}P$, its present value today. This is called a proof by
no-arbitrage.

**Coupon bonds**

The price of a bond with coupons is the sum of the discounted values of all
its cash flows: the coupons and the face value. For the 10-year bond above,
with a continuously compounded rate $r$, the $i$-th coupon is paid after
$\frac{i}{2}$ years, so

```math
\text{price}=\sum_{i=1}^{20}e^{-r\cdot\frac{i}{2}}\times £15{,}000+e^{-10r}\times £1\text{m}
```

This can also be proved by no-arbitrage, as above. However, this formula
does not take into account credit risk, or different interest rates for
different dates.

**Bond yield**

We can look at an investment in cash terms, for example the price $P_0$,
the amount received $P_1$ and the profit $P_1-P_0$, or as a rate of return
in %. A percentage is nicer, because we can compare it with other rates,
such as interest rates and inflation rates. Cash amounts also cannot
compare bonds in different currencies, or a 10-year bond with a 15-year
bond, but a percentage can.

The rate of return of an investment is its internal rate of return (IRR).
In the case of a bond, the IRR is called the bond yield. With
$\beta=\frac{1}{1+r}$, the equation for the yield is a polynomial in
$\beta$. Only in simple cases, such as three cash flows, can it be solved
by hand. In general it is solved numerically, for example by trial and
error in Excel.

**Spot rates, forward rates and FRAs**

So far we assumed that all rates are $r$ and stay the same over time. Now
different dates have different rates. With yearly compounding, the spot
rate $s_T$ is the interest rate for time $T$:

```math
D(T)=\frac{1}{(1+s_T)^T}
```

If we plot $s_T$ against $T$, we get the yield curve.

For example, a customer will receive \$150m in one year, and two years from
now they will use this money to pay for a factory. So they want to save
the money in the bank between year 1 and year 2, and they ask the bank for
a guaranteed interest rate for this period. This rate is the forward rate
$f_{12}$: it is decided today, but used for a period in the future. The
contract in which both sides agree to use this rate is called a forward
rate agreement (FRA).

The bank has a risk. If it just chooses some rate and interest rates go
down, it will lose money, because it has to pay the customer more interest
than the market rate. The fair rate is decided by today's spot rates:

```math
1+f_{12}=\frac{(1+s_2)^2}{1+s_1}
```

With this rate, the NPV of the deal is zero, so it is fair for both sides,
and the bank can hedge the risk in two steps. At $t=0$, it borrows
$`\$150\text{m}\cdot\frac{1}{1+s_1}`$, to be repaid at $t=1$, and saves
this money in a deposit until $t=2$ at the rate $s_2$. At $t=1$, the
customer gives the bank \$150m, which exactly repays the loan. At $t=2$,
the deposit has grown to

```math
\$150\text{m}\cdot\frac{(1+s_2)^2}{1+s_1}=\$150\text{m}\cdot(1+f_{12}),
```

which is exactly what the bank has to pay the customer. So the bank has no
risk.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 4.x (from Exercise Sheet 4)

Question, then your solution.

## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx): what it
does, which cells to change and what to look at.
