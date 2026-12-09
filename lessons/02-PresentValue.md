# 2. Present value

[Back to contents](../README.md)

## Summary

**Present value and discount factor**

The present value of £$C$ paid at time $t$ is the amount we must deposit now,
so that at time $t$ we get £$C$. The discount factor $D(t)$ is the present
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

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 2.x (from Exercise Sheet 2)

Question, then your solution.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx): what it
does, which cells to change and what to look at.
