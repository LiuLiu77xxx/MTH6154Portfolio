# 6. Equities and derivatives

[Back to contents](../README.md)

## Summary

**Variance of a lognormal**

For a lognormal random variable $X$, we use
$\text{Var}(X)=E(X^2)-E(X)^2$. $E(X)^2$ is last week's formula
$E(X)=e^{\mu+\frac{\sigma^2}{2}}$ squared. If $X=e^Y$ with
$Y\sim N(\mu,\sigma^2)$, then $X^2=e^{2Y}$ is also lognormal, with
parameters $2\mu$ and $4\sigma^2$, so $E(X^2)$ also comes from last week's
formula. This gives

```math
\text{Var}(X)=e^{2\mu+\sigma^2}\left(e^{\sigma^2}-1\right)
```

For example, suppose we will deposit £1m in one year's time for one month,
and $`R(1,1+\frac{1}{12})\sim N(3\%,0.01^2)`$. The expected amount at the
end is

```math
£1\text{m}\cdot e^{3\%\cdot\frac{1}{12}}\cdot e^{\frac{1}{2}\cdot0.01^2\cdot\left(\frac{1}{12}\right)^2}
```

The first part is the naive guess, which just uses the expected rate. The
second part is called the convexity adjustment. A bank that forgets it
prices too low, so others can use it for arbitrage. The variance of the
amount is found in the same way, but its units are £², so we take the
square root to get the standard deviation.

**Rolling investment**

In a rolling investment, the money is reinvested every year, for example
for 10 years. Today's one-year rate $R(0,1)$ is known, but the later rates
$R(1,2),\dots,R(9,10)$ are unknown, so they are modelled by random
variables, with three assumptions:

1. $R(1,2),\dots,R(9,10)$ are normal random variables.
2. They are independent.
3. They have the same mean and variance.

Assumption 1 is generally fine. Assumption 2 is not realistic, because a
high $R(1,2)$ makes high later rates more likely. Assumption 3 is not
realistic either, because later rates are more uncertain.

For example, £1000 at 3% now, with later rates $`N(3\%,0.01^2)`$, grows to

```math
£1000\cdot e^{3\%}\cdot e^{R(1,2)+\dots+R(9,10)}
```

A sum of independent normal random variables is normal, with the means and
variances added, so $`R(1,2)+\dots+R(9,10)\sim N(9\times3\%,\,9\times0.01^2)`$.
So the amount is lognormal, with expected value
$`£1000\cdot e^{10\times3\%}\cdot e^{\frac{9\times0.01^2}{2}}`$, the naive
answer times a convexity adjustment, and by standardisation the probability
of at least £1400 is about 11.2%. This is used in market risk, for example
Value at Risk (VaR).

**Variable income**

Variable income assets, such as stocks, stock indices (FTSE 100), foreign
exchange rates (EURUSD) and commodities (gold, oil), do not pay a fixed
amount. They are easier to model than interest rates, because only one
number, the price, is moving, while for interest rates the whole yield
curve moves. We write $S_t$ for the price at time $t$. Modelling $S_t$ for
all $t$ (a continuous-time stochastic process) is hard, so we use discrete
time steps and look at only one or two times.

**Forward contracts**

An airline needs oil in three months' time and is afraid that the oil price
will go up. This is market risk, so it asks a bank for a fixed price. A
contract to buy $N$ shares of an asset at time $T$ for a price $K$ agreed
today is called a forward contract. It is similar to an FRA, but it fixes
a price instead of an interest rate. If the bank does nothing, it has a
naked position. To hedge, at $t=0$ the bank buys $N$ shares at the current
price $S_0$, funded by a loan of $NS_0$ to be repaid at time $T$. At time
$T$ it hands the shares to the customer, who pays $NK$, and it owes
$NS_0/D(T)$ on the loan. The net position is $NK-NS_0/D(T)$, which is zero
if

```math
K=\frac{S_0}{D(T)}
```

Then there is no risk, and this $K$ is called the fair forward price. The
value of the forward is zero on the day it is agreed. At expiry, its payoff
(its value on that day) is $S_T-K$ per share: the buyer gains if $S_T>K$,
because it pays less than the asset is worth, and loses if $S_T<K$, for
example if the oil price falls, because it still has to pay $K$.

**Options**

A forward has both upside and downside, and its initial cost is zero. An
option is a contract to buy or sell an asset at price $K$ at time $T$, but
optionally. If the price is not good for the holder, it does not use the
option, so the payoff is always at least zero. So an option has no downside
and has a positive value. If it were free, this would be arbitrage, so the
seller charges a price for it, called the premium, like an insurance fee.
A call option is an option to buy, and a put option is an option to sell.
A European option can only be used at time $T$, while an American option
can be used at any time up to $T$.

## My example

I will deposit £500,000 for 3 months ($`\Delta T=0.25`$ years). The interest
rate is continuously compounded and $`R\sim N(4\%,\,0.02^2)`$, so the amount at
the end is

```math
£500{,}000\times e^{R\times0.25}
```

**Step 1: the exponent.** A normal random variable times a constant is
still normal, with the mean times the constant and the variance times its
square, so

```math
R\times0.25\sim N\left(4\%\times0.25,\ 0.02^2\times0.25^2\right)=N(0.01,\ 0.000025)
```

**Step 2: expected amount.** As in the summary, it is the naive guess times
the convexity adjustment:

```math
E(\text{amount})=£500{,}000\times e^{4\%\times\frac{3}{12}}\times e^{\frac{1}{2}\cdot0.02^2\cdot\left(\frac{3}{12}\right)^2}=£505{,}025.08\times1.0000125=£505{,}031.40
```

The convexity adjustment adds £6.31.

**Step 3: variance.** Using $`\text{Var}(X)=e^{2\mu+\sigma^2}\left(e^{\sigma^2}-1\right)`$
with $\mu=0.01$ and $`\sigma^2=0.000025`$, and multiplying by $`500{,}000^2`$,
because when a random variable is multiplied by a constant $c$, its
variance is multiplied by $c^2$:

```math
\text{Var}(\text{amount})=500{,}000^2\times e^{0.020025}\times\left(e^{0.000025}-1\right)\approx6{,}376{,}497\ £^2
```

**Step 4: standard deviation.** The unit of the variance is £², which we
cannot understand directly, so we take the square root and the unit
changes back to pounds:

```math
\text{standard deviation}=\sqrt{6{,}376{,}497}\approx£2{,}525
```

So the amount after 3 months is usually about £2,525 above or below the
expected £505,031.

## Solved exercises

### Exercise 6.2 (from Exercise Sheet 6)

**Question.** Plot the payoff function, in terms of the share price at
expiry $S_T$, of:

(a) A European call option with strike £40 to purchase 3 shares.

(b) A European put option with strike £100 to sell 2 shares.

(c) A forward contract to sell 2 shares at the current forward price
$F_T=80$.

**Solution.** An option is only used when it is good for the holder, so its
graph turns at the strike price $K$.

(a) If $S_T>40$, I use the option and the payoff is $3(S_T-40)$. If
$S_T<40$, I do not use it, because an option cannot make me lose money, so
the payoff is 0:

```math
V=3\max(S_T-40,\,0)
```

The graph is flat at 0 and turns upwards at $S_T=40$.

![Payoff of the European call with strike 40 on 3 shares](../images/06-call.png)

(b) If $S_T<100$, the payoff is $2(100-S_T)$. If $S_T>100$, I can sell at a
higher price in the market, so I do not sell at 100 and the payoff is 0:

```math
V=2\max(100-S_T,\,0)
```

The graph goes down to 0 at $S_T=100$ and is flat after that.

![Payoff of the European put with strike 100 on 2 shares](../images/06-put.png)

(c) A forward is not optional: I always sell at 80, whatever $S_T$ is, so

```math
V=2(80-S_T)
```

This is a straight line going down, through 0 at $S_T=80$, and the payoff
can be negative.

![Payoff of the forward to sell 2 shares at 80](../images/06-forward.png)

### Exercise 6.5 (from Exercise Sheet 6)

**Question.** The continuously compounded euro rate is $`r_{\text{€}}`$ and the
sterling rate is $`r_{\text{£}}`$. Company X is based in the UK and will buy goods
worth €10m from Europe in six months' time ($T=0.5$). EURGBP, written $S_t$,
is the value in pounds of one euro.

(a) What worries the company: that EURGBP increases or decreases?

(b) The company asks a bank for a forward to buy €10m at time $T$. At
$t=0$, what should the bank do, how does it fund this, and what is its net
position?

(c) What is the bank's position at time $T$?

(d) What should the bank charge to break even with no risk, and what is the
forward rate $F_T$?

**Solution.**

(a) The company has pounds and must change them into euros. It is worried
that EURGBP increases, because then each euro costs more pounds.

(b) The bank must hand the company €10m at time $T$, so today it buys $x$
euros and puts them in a euro deposit, where $`€10\text{m}=x\,e^{r_{\text{€}}T}`$:

```math
x=€10\text{m}\times e^{-r_{\text{€}}T}
```

To pay for them it borrows, in pounds,

```math
£\,S_0\times e^{-r_{\text{€}}T}\times10\text{m}
```

So at $t=0$ the bank has the euro deposit and owes the pound loan.

(c) At time $T$ the euro deposit has grown to exactly €10m, which the bank
hands to the company. The pound loan, with interest at $`r_{\text{£}}`$, is

```math
£\,S_0\times e^{-r_{\text{€}}T}\times e^{r_{\text{£}}T}\times10\text{m}
```

(d) The bank charges the company exactly this amount, so its net position
is zero and there is no risk. Per euro, the forward rate is

```math
F_T=S_0\,e^{(r_{\text{£}}-r_{\text{€}})T}
```

Compared with $K=\frac{S_0}{D(T)}=S_0\,e^{r_{\text{£}}T}$ for a share, there is an
extra factor $`e^{-r_{\text{€}}T}`$, because euros earn interest, so the bank buys
fewer euros today.

## Spreadsheet

[06-EquitiesAndDerivatives.xlsx](../spreadsheets/06-EquitiesAndDerivatives.xlsx) shows the payoffs at expiry for the call, put and short forward in Exercise 6.2.

Change the strike or forward prices in B6:B8 and the number of shares in C6:C8. Use B10 to set the gap between share prices in the table. Enter a share price from column A in B13 to check the payoffs at that price.

B15:B17 show the three payoffs, and C15:C17 tell you if they match the table. Look at A21:D51 and the charts to see how the payoffs change with the share price.
