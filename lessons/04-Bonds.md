# 4. Bonds

[Back to contents](../README.md)

## Summary

**What is a bond?**

A bond is similar to a loan. The issuer, for example a company or a
government, is the borrower, and the holder is the lender.

A bond pays coupons, smaller regular fixed amounts like interest, and the
face value $F$, a large sum paid at the end, like the amount lent. More
precisely, the final payment is $R\cdot F$, where the redemption rate $R$
is typically $`R=100\%`$. For example, a 10-year bond with face value £1m
and semi-annual coupons at rate 3% pays $`C=\frac{3\%}{2}\times £1\text{m}=£15{,}000`$
every half year, 20 times, and £1m at the end.

The payments are fixed, so if interest rates go up, their present value
goes down: the value of the bond goes down. If rates go down, it goes up.

Bonds issued by companies are called corporate bonds and carry more credit
risk. Bonds issued by governments are called sovereign bonds. They are
typically less risky, but usually pay less. For example, if Coca-Cola and
a small, unknown company, RandomCola, issue identical bonds, RandomCola is
more likely to default, so the Coca-Cola bond is worth more.

**Zero-coupon bonds and no-arbitrage**

A zero-coupon bond pays an amount $P$ only once, at time $T$, for example
US and UK Treasury Bills. With a continuously compounded rate $r$, its
price should be its present value $D(T)\cdot P=e^{-rT}P$. We can prove this using arbitrage, which means
making money with no risk.

If someone quotes a price $P_0<e^{-rT}P$, we borrow $P_0$ from the bank to
buy the bond. At $t=T$, we receive $P$ and pay back the loan with
interest, $e^{rT}P_0$, so we are left with

```math
P-e^{rT}P_0=e^{rT}\left(e^{-rT}P-P_0\right)>0
```

If $P_0>e^{-rT}P$, we write a promise to pay $P$ at $t=T$, which is a
bond, sell it for $P_0$ and save $P_0$ in the bank. At $t=T$, we pay $P$
to the holder, and what is left is pure profit:

```math
e^{rT}P_0-P=e^{rT}\left(P_0-e^{-rT}P\right)>0
```

In the real world there is no arbitrage, so the price must be $e^{-rT}P$.
This is called a proof by no-arbitrage.

**Coupon bonds and bond yield**

The price of a bond with coupons is the sum of the discounted values of all
its cash flows. For the 10-year bond above, the $i$-th coupon is paid after
$\frac{i}{2}$ years, so

```math
\text{price}=\sum_{i=1}^{20}e^{-r\cdot\frac{i}{2}}\times £15{,}000+e^{-10r}\times £1\text{m}
```

This can also be proved by no-arbitrage. However, it does not take into
account credit risk, or different interest rates for different dates.

We can look at an investment in cash terms or as a rate of return in %. A
percentage is nicer, because we can compare it with interest rates and
inflation rates, and compare bonds in different currencies or with
different maturities. The rate of return is the internal rate of return
(IRR), and for a bond the IRR is called the bond yield. With
$\beta=\frac{1}{1+r}$, its equation is a polynomial in $\beta$, which in
general is solved numerically, for example by trial and error in Excel.

**Spot rates, forward rates and FRAs**

Now different dates have different rates. With yearly compounding, the
spot rate $s_T$ is the interest rate for time $T$, and plotting $s_T$
against $T$ gives the yield curve:

```math
D(T)=\frac{1}{(1+s_T)^T}
```

For example, a customer will receive \$150m in one year and use it to pay
for a factory in two years. They ask the bank for a guaranteed interest
rate to save the money between year 1 and year 2. This rate is the forward
rate $f_{12}$: it is decided today, but used for a period in the future.
The contract is called a forward rate agreement (FRA).

If the bank just chooses some rate and interest rates go down, it will
lose money, because it pays the customer more than the market rate. The
fair rate is decided by today's spot rates:

```math
1+f_{12}=\frac{(1+s_2)^2}{1+s_1}
```

With this rate, the NPV of the deal is zero, and the bank can hedge the
risk. At $t=0$, it borrows $`\$150\text{m}\cdot\frac{1}{1+s_1}`$ and saves
it in a deposit until $t=2$ at the rate $s_2$. At $t=1$, the customer's
\$150m exactly repays the loan. At $t=2$, the deposit has grown to
$`\$150\text{m}\cdot(1+f_{12})`$, exactly what the bank has to pay the
customer.

## My example

A 3-year bond has face value £1,000, annual coupons at rate 5%, and is
redeemable at par. Its market price today is £950. I want to find its bond
yield $y$, using yearly compounding.

**Step 1: cash flows.** Each coupon is $`5\%\times £1{,}000=£50`$, so the
cash flows at the end of years 1, 2 and 3 are

```math
(£50,\ £50,\ £1{,}050)
```

**Step 2: the equation.** With $\beta=\frac{1}{1+y}$, the bond yield solves

```math
950=50\beta+50\beta^2+1050\beta^3
```

This is a cubic in $\beta$, so I solve it by trial and error: if the
calculated price is higher than £950, $y$ is too small, and if it is lower,
$y$ is too large.

**Step 3: trial and error.**

| Guess for $y$ | Calculated price (£) | Next step |
|---|---|---|
| 5% | 1,000.00 | too high, increase $y$ |
| 6% | 973.27 | too high, increase $y$ |
| 7% | 947.51 | too low, decrease $y$ |
| 6.9% | 950.05 | within £1, stop |

So the bond yield is about 6.9%.

**Step 4: what this shows.** At 5% the price is exactly the face value, so
a bond sold at par has a yield equal to its coupon rate. Here the price is
below par, so the yield is higher than the coupon rate: as well as the £50
coupons, I pay only £950 but get back £1,000 at the end, an extra gain of
£50.

## Solved exercises

### Exercise 4.2 (from Exercise Sheet 4)

**Question.** A 3-year bond has face value £200,000, semi-annual coupons at
rate 6% per annum, and is redeemable at par, so its cash flows at times
0.5, 1.0, …, 3.0 are £6,000 five times and then £206,000. The semiannually
compounded rate is $r$. Show by no-arbitrage that the price of the bond
must be the present value of its cash flows,

```math
\text{PV}=\sum_{i=1}^{6}\frac{£6{,}000}{(1+r/2)^i}+\frac{£200{,}000}{(1+r/2)^6}
```

Suppose a market participant quotes a price $P_0<\text{PV}$.

(a) To take advantage of this mispricing, should you buy or sell the bond?

(b) What do you need to buy it, and how can you get it?

(c) What happens at time $t=1/2$?

(d) What happens at times $t=2/2,\dots,6/2$, and what is your net position
at maturity?

(e) Is there an arbitrage? What can we conclude?

(f) What could you do if the bond were overvalued?

(g) What is the conclusion of this exercise?

**Solution.**

(a) The market participant undervalues the bond, so I buy it from them,
because it is cheaper than its present value.

(b) I need an amount $P_0$ in cash, which I borrow from a bank. The loan is repaid
with interest at maturity, so I will owe $`P_0(1+r/2)^6`$.

(c) At $t=1/2$ I receive the first coupon of £6,000, which I put in a bank
deposit.

(d) At $t=2/2,\dots,6/2$ I receive the other coupons and put them in the
deposit too. At maturity the first coupon has been in the deposit for five
half-years, the second for four, and so on, so the deposit has grown to

```math
£6{,}000\left(1+\tfrac{r}{2}\right)^5+£6{,}000\left(1+\tfrac{r}{2}\right)^4+\dots+£6{,}000\left(1+\tfrac{r}{2}\right)+£6{,}000
```

I also receive the face value £200,000 and repay the loan, so my net
position is

```math
£6{,}000\left(1+\tfrac{r}{2}\right)^5+\dots+£6{,}000+£200{,}000-P_0\left(1+\tfrac{r}{2}\right)^6=\left(1+\tfrac{r}{2}\right)^6\left(\text{PV}-P_0\right)
```

This is positive, because $`(1+r/2)^6>0`$ and $`\text{PV}-P_0>0`$ by
hypothesis.

(e) Yes, this is an arbitrage: I used no money of my own, all the cash
flows are known today, so there is no risk, and my net position at maturity
is positive. So no one in the market would quote a price $P_0<\text{PV}$.

(f) If $P_0>\text{PV}$, I sell them the bond, which means I promise to pay
them its cash flows. At $t=0$ I receive $P_0$ and put it in a deposit.
Every half-year I take £6,000 out of the deposit to pay the coupon, and the
rest keeps earning interest. At maturity I pay £206,000 and I am left with

```math
\left(1+\tfrac{r}{2}\right)^6\left(P_0-\text{PV}\right)>0
```

so this is also an arbitrage.

(g) If the price is too low or too high, there is an arbitrage, in
different ways. So if there is no arbitrage, the price of the bond can
only be equal to the sum of the discounted cash flows, $\text{PV}$.

### Exercise 4.5 (from Exercise Sheet 4)

**Question.** Suppose that the 1, 2 and 3-year LIBOR rates are 3.5%, 4% and
4.7%, respectively. Suppose also that the forward rates $`f_{3,5}`$ and
$`f_{4,5}`$ are 5% and 4.9% respectively. Calculate:

(a) The spot rates $s_1$, $s_2$ and $s_3$ and the forward rate $`f_{3,4}`$.

(b) The spot rate $s_4$.

(c) The present value of a cash-flow stream consisting of two payments of
£100 after 3 and 4 years, respectively.

**Solution.** LIBOR rates are simple interest, so first we change them into
spot rates.

(a) For one year, simple and compound interest are the same, so
$`s_1=3.5\%`$. For $T$ years, $`(1+s_T)^T=1+T\,r_T`$, where $r_T$ is the
LIBOR rate:

```math
(1+s_2)^2=1+2\times0.04=1.08,\qquad s_2=\sqrt{1.08}-1\approx3.92\%
```

```math
(1+s_3)^3=1+3\times0.047=1.141,\qquad s_3=1.141^{1/3}-1\approx4.49\%
```

From year 3 to year 5, saving two years at $`f_{3,5}`$ must give the same
as one year at $`f_{3,4}`$ and then one year at $`f_{4,5}`$:

```math
(1+f_{3,5})^2=(1+f_{3,4})(1+f_{4,5})\implies 1+f_{3,4}=\frac{1.05^2}{1.049}=1.05100
```

so $`f_{3,4}\approx5.10\%`$.

(b) Saving from year 0 to year 4 is the same as from year 0 to year 3, and
then from year 3 to year 4:

```math
(1+s_4)^4=(1+s_3)^3(1+f_{3,4})=1.141\times1.05100=1.19919
```

so $`s_4=1.19919^{1/4}-1\approx4.65\%`$.

(c) Each payment uses the spot rate for its own year, because $s_3$ covers
up to year 3 and $s_4$ up to year 4:

```math
\text{PV}=\frac{£100}{(1+s_3)^3}+\frac{£100}{(1+s_4)^4}=\frac{£100}{1.141}+\frac{£100}{1.19919}=£87.64+£83.39=£171.03
```

### Exercise 4.7 (from Exercise Sheet 4)

**Question.** Suppose that a broker quotes the prices of unit zero-coupon
bonds, with maturity times of 0.5, 1.0, 1.5 and 2.0 years, to be 0.95,
0.92, 0.86 and 0.84 respectively.

(a) What are these numbers also called?

(b) Calculate the no-arbitrage price of a 2-year bond with face value
£500,000, semi-annual coupons at rate 4% per annum, and no redemption
payment.

**Solution.**

(a) They are the discount factors $D(0.5)$, $D(1.0)$, $D(1.5)$ and $D(2.0)$.

(b) Each coupon is $`\frac{4\%}{2}\times £500{,}000=£10{,}000`$, paid 4
times, and there is no redemption payment. Each coupon is multiplied by the
discount factor for its time:

```math
P=£10{,}000\times0.95+£10{,}000\times0.92+£10{,}000\times0.86+£10{,}000\times0.84=£35{,}700
```

## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx) lets you find a bond’s yield by trial and error. It starts with the three-year bond in **My example**.

Change the bond details in B5:B8 and try a yield in B11. B27:B29 show the calculated price, the gap from the market price and what to try next. If the price is too high, raise the yield. If it’s too low, lower it.

For the example, try 6.9%. The price comes out at £950.05, just 5p above the market price. You can check your guess against the yield that Excel calculates in B30.
