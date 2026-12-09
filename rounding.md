# Rounding numbers in Python

In this lesson, we learn how to round numbers in Python. Rounding looks simple, but  
it hides several surprises. We look at the built-in `round` function, at the different  
ways of rounding, and at the pitfalls that catch almost every beginner.

## What is rounding

Rounding means replacing a number with a simpler number that is close to it.  
For example, `3.14159` rounded to two decimal places is `3.14`.

The tricky part is the *tie*: a number exactly halfway between two candidates, such  
as `2.5`. Should it become `2` or `3`? At school, most of us learned to round halves  
up. Python does something different by default, as we will soon see.

## The round function

The built-in `round` function takes a number and, optionally, the number of decimal  
places.

```python
# round_basic.py

print(round(3.2))
print(round(3.7))
print(round(-3.7))

print(round(3.14159, 2))
print(round(3.14159, 4))
```

Without the second argument, `round` rounds to a whole number. With the second  
argument, it keeps the given number of decimal places.

```
$ python round_basic.py
3
4
-4
3.14
3.1416
```

### The type of the result

The result of `round` has a different type depending on how we call it.

```python
# round_type.py

a = round(3.7)
b = round(3.7, 0)
c = round(3.14159, 2)

print(a, type(a))
print(b, type(b))
print(c, type(c))
```

```
$ python round_type.py
4 <class 'int'>
4.0 <class 'float'>
3.14 <class 'float'>
```

When we leave out the second argument, we get an `int`. When we give it, even as `0`,  
we get a `float`. This matters, for example, when we use the result as a list index:  
only an `int` works there.

## Pitfall 1: halves are rounded to even

Let's round a few numbers that end in `.5`.

```python
# halves.py

for x in [0.5, 1.5, 2.5, 3.5, 4.5, -0.5, -1.5, -2.5]:
    print(f'round({x}) = {round(x)}')
```

```
$ python halves.py
round(0.5) = 0
round(1.5) = 2
round(2.5) = 2
round(3.5) = 4
round(4.5) = 4
round(-0.5) = 0
round(-1.5) = -2
round(-2.5) = -2
```

This surprises most people. `2.5` becomes `2`, not `3`. And `0.5` becomes `0`.

Python does not round halves up. It rounds a half to the nearest *even* number:  
`1.5` and `2.5` both go to `2`, `3.5` and `4.5` both go to `4`. This method is called  
**round half to even**, or **banker's rounding**.

> **Note:** Only exact halves are affected. `2.51` still becomes `3`, and `2.49`  
> still becomes `2`. Ties are the only case where the methods differ.

### Why round to even?

The school method (always round halves up) has a hidden problem: it pushes results  
upward. When we round many numbers, the errors add up in one direction. Rounding  
to even sends half of the ties up and half down, so the errors cancel out.

```python
# bias.py

import math

values = [0.5, 1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5]

exact = sum(values)
half_even = sum(round(x) for x in values)
half_up = sum(math.floor(x + 0.5) for x in values)

print(f'Exact sum:          {exact}')
print(f'Round half to even: {half_even}')
print(f'Round half up:      {half_up}')
```

We round eight numbers, each of them a tie, and sum the results. `math.floor(x + 0.5)`  
is a quick way to round halves up; we return to it later.

```
$ python bias.py
Exact sum:          32.0
Round half to even: 32
Round half up:      36
```

Rounding half up gives a sum that is 4 too high. Rounding to even gives the exact sum.  
This is why banks, statistics, and scientific software prefer rounding to even. It is  
also the default rounding in the IEEE 754 standard, which describes how computers  
store decimal numbers.

## Pitfall 2: the number is not what you think

Now let's round to two decimal places.

```python
# surprise.py

print(round(2.675, 2))
print(round(1.005, 2))
print(round(0.125, 2))
print(round(0.375, 2))
```

```
$ python surprise.py
2.67
1.0
0.12
0.38
```

`2.675` became `2.67` and `1.005` became `1.0`. These look like ties rounded *down*.  
But even rounding to even would give `2.68`, since 8 is even. What is going on?

### How floats are stored

Computers store floats in binary (base 2). Many decimal numbers, such as `0.1`  
or `2.675`, cannot be written exactly in binary, just as 1/3 cannot be written exactly  
in decimal (0.3333...). Python stores the closest binary number it can, and that number  
is slightly different from what we typed.

We can see the stored value if we ask for many decimal places.

```python
# stored.py

print(f'{2.675:.20f}')
print(f'{1.005:.20f}')
print(f'{0.125:.20f}')
```

```
$ python stored.py
2.67499999999999982236
1.00499999999999989342
0.12500000000000000000
```

The number `2.675` is really stored as `2.67499999...`. That is a little less than  
the halfway point, so `round` correctly rounds it down to `2.67`. The same happens with  
`1.005`.

The number `0.125` can be stored exactly (it is 1/8, a power of two). It is a real  
tie, and it is rounded to even: `0.12`. The same is true for `0.375` (3/8), which  
becomes `0.38`.

> **Key point:** `round` is not broken. It works correctly with the number that  
> is actually stored. The problem is that the stored number is not exactly the  
> number we typed.

We will see how to avoid this problem with the `decimal` module later in this lesson.

## Rounding to tens, hundreds, thousands

The second argument of `round` can be negative. Then we round to the left of the  
decimal point.

```python
# neg_digits.py

print(round(1234, -1))
print(round(1234, -2))
print(round(1250, -2))
print(round(1350, -2))
print(round(98765.4, -3))
```

- `-1` rounds to tens
- `-2` rounds to hundreds
- `-3` rounds to thousands

```
$ python neg_digits.py
1230
1200
1200
1400
99000.0
```

Rounding to even applies here too: `1250` is a tie and becomes `1200`, while `1350`  
becomes `1400`.

## Rounding versus formatting

Very often, we do not need to change a number at all. We only want to *display* it  
with fewer decimal places. For this, we use formatting.

```python
# fmt.py

price = 2.675

print(f'{price:.2f}')
print(f'{price:.1f}')
print(f'{price:.0f}')
print(price)

print(f'{0.125:.2f}')
print(f'{1234567.891:,.2f}')
```

The `.2f` inside the curly brackets means "show as a float with two decimal places".  
The comma in `,.2f` adds a thousands separator.

```
$ python fmt.py
2.67
2.7
3
2.675
0.12
1,234,567.89
```

Formatting follows the same rules as `round`: `2.675` shows as `2.67` and `0.125`  
shows as `0.12`. But notice the fourth line: the variable `price` is unchanged.  
Formatting creates a string for display; it does not change the number.

> **Rule of thumb:** Keep full precision while calculating. Round only when you show  
> the result to a person or when you store it in its final form.

## Always down, always up: floor, ceil, trunc

Sometimes we do not want the nearest number. We want to always go down or always go up.  
The `math` module has three functions for this.

```python
# floor_ceil.py

import math

for x in [3.7, -3.7]:
    print(f'x = {x}')
    print(f'  math.floor: {math.floor(x)}')
    print(f'  math.ceil:  {math.ceil(x)}')
    print(f'  math.trunc: {math.trunc(x)}')
    print(f'  int:        {int(x)}')
    print(f'  round:      {round(x)}')
```

- `math.floor` goes down, to the smaller whole number
- `math.ceil` goes up, to the larger whole number
- `math.trunc` cuts off the decimal part; `int` does the same

```
$ python floor_ceil.py
x = 3.7
  math.floor: 3
  math.ceil:  4
  math.trunc: 3
  int:        3
  round:      4
x = -3.7
  math.floor: -4
  math.ceil:  -3
  math.trunc: -3
  int:        -3
  round:      -4
```

For positive numbers, `floor` and `trunc` give the same result. For negative numbers,  
they differ. "Down" means toward minus infinity, so `floor(-3.7)` is `-4`. `trunc`  
only removes the decimal part, so `trunc(-3.7)` is `-3`. It always moves toward zero.

### Integer division with negative numbers

The integer division operator `//` behaves like `floor`, not like `trunc`.

```python
# int_div.py

print(7 // 2)
print(-7 // 2)
print(int(-7 / 2))
```

```
$ python int_div.py
3
-4
-3
```

`-7 / 2` is `-3.5`. The `//` operator rounds it down to `-4`, while `int` cuts it  
to `-3`. Keep this in mind when you divide negative numbers.

### Floor and ceil with decimal places

`math.floor` and `math.ceil` do not take a number of decimal places. A common trick  
is to multiply, round, and divide back.

```python
# floor_digits.py

import math

price = 19.987

print(math.floor(price * 100) / 100)
print(math.ceil(price * 100) / 100)
```

```
$ python floor_digits.py
19.98
19.99
```

This works for everyday values, but the multiplication can suffer from the same float  
problem we saw above. For exact results, use the `decimal` module.

## Rounding half up, the school way

What if we need the school method, where halves always go up? Some tasks require it,  
for example when the rules of a tax office or a business say so.

### A naive attempt

A popular trick is to add `0.5` and take the floor.

```python
# half_up_naive.py

import math


def round_half_up(x):
    return math.floor(x + 0.5)


print(round_half_up(2.5))
print(round_half_up(3.5))
print(round_half_up(-2.5))
print(round_half_up(0.49999999999999994))
```

```
$ python half_up_naive.py
3
4
-2
1
```

The first two results look good. But there are two problems:

- `-2.5` becomes `-2`. Most people expect `-3`, the same as `2.5` becoming `3`  
  but with a minus sign. This method rounds negative halves toward zero instead.
- `0.49999999999999994` is less than a half, yet it becomes `1`. Adding `0.5` creates  
  a tiny float error that pushes the sum to exactly `1.0`.

The trick is fine for quick scripts with positive numbers, but not for anything  
that must be correct.

## The decimal module

The `decimal` module stores numbers in base 10, the same way we write them. There is  
no hidden binary error, and we can choose exactly how to round.

### Creating decimals correctly

```python
# dec_from.py

from decimal import Decimal

print(Decimal('2.675'))
print(Decimal(2.675))
```

```
$ python dec_from.py
2.675
2.67499999999999982236431605997495353221893310546875
```

This is the most important rule of the `decimal` module: **create a decimal from a  
string, not from a float**. `Decimal(2.675)` receives the float, with its binary  
error already inside, and keeps it faithfully. `Decimal('2.675')` receives exactly  
the digits we typed.

### Rounding with quantize

Decimals are rounded with the `quantize` method. We give it a decimal that shows the  
precision we want and, optionally, the rounding mode.

```python
# dec_round.py

from decimal import Decimal, ROUND_HALF_UP, ROUND_HALF_EVEN

price = Decimal('2.675')
cent = Decimal('0.01')

print(price.quantize(cent, rounding=ROUND_HALF_UP))
print(price.quantize(cent, rounding=ROUND_HALF_EVEN))
print(Decimal('2.665').quantize(cent, rounding=ROUND_HALF_EVEN))
```

`Decimal('0.01')` means "round to two decimal places". `Decimal('1')` would mean  
"round to a whole number", and `Decimal('0.1')` to one decimal place.

```
$ python dec_round.py
2.68
2.68
2.66
```

Now `2.675` is a real tie. With `ROUND_HALF_UP`, it goes up to `2.68`. With  
`ROUND_HALF_EVEN`, it also becomes `2.68`, because 8 is even. `2.665` with  
`ROUND_HALF_EVEN` goes down to `2.66`, because 6 is even.

### All rounding modes

The `decimal` module offers several rounding modes. The following program shows  
what each of them does with a few numbers.

```python
# dec_modes.py

from decimal import (Decimal, ROUND_HALF_UP, ROUND_HALF_EVEN,
                     ROUND_HALF_DOWN, ROUND_UP, ROUND_DOWN,
                     ROUND_CEILING, ROUND_FLOOR)

modes = [ROUND_HALF_UP, ROUND_HALF_EVEN, ROUND_HALF_DOWN,
         ROUND_UP, ROUND_DOWN, ROUND_CEILING, ROUND_FLOOR]

values = ['2.5', '3.5', '2.4', '2.6', '-2.5', '-2.6']

print(f'{"mode":16}' + ''.join(f'{v:>6}' for v in values))

for mode in modes:
    row = f'{mode:16}'
    for v in values:
        r = Decimal(v).quantize(Decimal('1'), rounding=mode)
        row += f'{str(r):>6}'
    print(row)
```

Each row is one rounding mode; each column is one value rounded to a whole number.

```
$ python dec_modes.py
mode               2.5   3.5   2.4   2.6  -2.5  -2.6
ROUND_HALF_UP        3     4     2     3    -3    -3
ROUND_HALF_EVEN      2     4     2     3    -2    -3
ROUND_HALF_DOWN      2     3     2     3    -2    -3
ROUND_UP             3     4     3     3    -3    -3
ROUND_DOWN           2     3     2     2    -2    -2
ROUND_CEILING        3     4     3     3    -2    -2
ROUND_FLOOR          2     3     2     2    -3    -3
```

The modes fall into two groups.

**Nearest number**: these modes differ only for exact ties.

| Mode              | A tie goes...                 | Example: 2.5 / −2.5 |
|-------------------|-------------------------------|---------------------|
| `ROUND_HALF_UP`   | away from zero (school way)   | 3 / −3              |
| `ROUND_HALF_EVEN` | to the even neighbour         | 2 / −2              |
| `ROUND_HALF_DOWN` | toward zero                   | 2 / −2              |

**Always in one direction**: these ignore how close the number is.

| Mode            | Direction                | Same as      |
|-----------------|--------------------------|--------------|
| `ROUND_UP`      | away from zero           | —            |
| `ROUND_DOWN`    | toward zero              | `math.trunc` |
| `ROUND_CEILING` | toward plus infinity     | `math.ceil`  |
| `ROUND_FLOOR`   | toward minus infinity    | `math.floor` |

> **Watch out for the names.** In the `decimal` module, `ROUND_HALF_UP` means "away  
> from zero", so `-2.5` becomes `-3`. And `ROUND_UP` and `ROUND_DOWN` mean away from  
> and toward zero, not toward bigger and smaller numbers.

### A reliable round half up for floats

We can wrap the `decimal` module in a small function that rounds floats the school way.

```python
# dec_float.py

from decimal import Decimal, ROUND_HALF_UP


def round_half_up(x, digits=0):
    exp = Decimal(1).scaleb(-digits)
    d = Decimal(str(x)).quantize(exp, rounding=ROUND_HALF_UP)
    return float(d)


print(round_half_up(2.5))
print(round_half_up(-2.5))
print(round_half_up(2.675, 2))
print(round_half_up(1.005, 2))
```

Two lines need an explanation:

- `Decimal(1).scaleb(-digits)` builds the precision: `1` for 0 digits, `0.01` for 2 digits.
- `Decimal(str(x))` converts the float to a string first. `str(2.675)` gives  
  `'2.675'`, the short form Python shows us, so the binary error is left behind.

```
$ python dec_float.py
3.0
-3.0
2.68
1.01
```

Now `2.675` becomes `2.68` and `1.005` becomes `1.01`, as most people would expect.

> **Tip:** For money, it is even better to use `Decimal` for all calculations, not  
> only for rounding. Or store amounts in whole cents as integers.

## Rounding to the nearest step

Sometimes we need to round to a step other than a power of ten: to the nearest 5,  
to the nearest quarter of an hour, or to the nearest 5 cents. The trick is to divide  
by the step, round, and multiply back.

```python
# nearest.py

def round_to(x, step):
    return round(x / step) * step


print(round_to(17, 5))
print(round_to(23, 10))
print(round_to(1.13, 0.05))
print(round(round_to(1.13, 0.05), 2))
```

```
$ python nearest.py
15
20
1.1500000000000001
1.15
```

With whole numbers, the result is clean. With a decimal step such as `0.05`,  
a float error appears again. We remove it by rounding the result to the number  
of decimal places of the step.

## Significant figures

In science, we often round to *significant figures* instead of decimal places.  
`123456` to three significant figures is `123000`; `0.000123456` is `0.000123`.  
The `g` format does this.

```python
# sigfig.py

for x in [123456, 0.000123456, 3.14159, 299792458]:
    print(f'{x:.3g}')
```

```
$ python sigfig.py
1.23e+05
0.000123
3.14
3e+08
```

The `g` format switches to scientific notation for very large and very small numbers.  
`1.23e+05` means 1.23 × 10⁵. Notice also that `3e+08` shows only one digit: the `g`  
format removes trailing zeros.

## Pitfall 3: rounding too early

When we round several numbers and then add them up, the result can differ from rounding  
the total.

```python
# invoice.py

items = [1.004, 1.004, 1.004]

total_rounded = round(sum(items), 2)
sum_of_rounded = round(sum(round(x, 2) for x in items), 2)

print(f'Round the total:      {total_rounded}')
print(f'Sum of rounded items: {sum_of_rounded}')
```

```
$ python invoice.py
Round the total:      3.01
Sum of rounded items: 3.0
```

Each item loses `0.004` when rounded. Three small losses add up to one whole cent.  
Neither result is "wrong", but you must decide which one you want and use it  
consistently. On an invoice, for example, the total should usually be the sum of the  
rounded lines the customer sees.

## Pitfall 4: splitting an amount

Three friends split a bill of 100 euros.

```python
# split_bill.py

total = 100
people = 3

share = round(total / people, 2)
print(f'Each pays {share}')
print(f'Collected {round(share * people, 2)}')
```

```
$ python split_bill.py
Each pays 33.33
Collected 99.99
```

One cent is lost. No rounding method can fix this, because 100 cannot be split into  
three equal parts in whole cents. The solution is to work in cents and give the  
remainder to some of the people.

```python
# split_cents.py

def split(total_cents, people):
    base, rest = divmod(total_cents, people)
    return [base + 1 if i < rest else base for i in range(people)]


shares = split(10000, 3)
print(shares)
print(sum(shares))

for s in shares:
    print(f'{s / 100:.2f}')
```

The `divmod` function returns two values at once: the result of integer division  
and the remainder. `divmod(10000, 3)` gives `(3333, 1)`. Everyone pays 3333 cents,  
and one extra cent goes to the first `rest` people.

```
$ python split_cents.py
[3334, 3333, 3333]
10000
33.34
33.33
33.33
```

The shares now add up to exactly 100 euros.

## Pitfall 5: rounding to compare

We know that `0.1 + 0.2` is not exactly `0.3`. It is tempting to round before comparing.

```python
# compare.py

import math

a = 0.1 + 0.2
print(a)
print(a == 0.3)
print(round(a, 2) == 0.3)
print(math.isclose(a, 0.3))
```

```
$ python compare.py
0.30000000000000004
False
True
True
```

Rounding works here, but it can fail for numbers close to a rounding boundary: two  
numbers very close to each other can be rounded in different directions. The  
`math.isclose` function was made for this job. It checks whether two floats are  
close enough to be considered equal.

## Rounding in other tools

When you later work with data, you will use other tools besides plain Python.  
They do not all round the same way.

| Tool                         | Rounding of ties                          |
|------------------------------|-------------------------------------------|
| Python `round`               | to even                                   |
| Python f-strings (`.2f`)     | to even                                   |
| NumPy `round`, pandas `round`| to even                                   |
| `decimal` module             | your choice; to even by default           |
| Excel `ROUND`                | away from zero (2.5 → 3, −2.5 → −3)       |

If your Python results differ from a spreadsheet by one cent here and there,  
different rounding rules are the most likely cause.

## Summary

- `round(x)` returns an `int`; `round(x, n)` returns a `float`.
- Python rounds exact halves to the nearest even number (banker's rounding). This  
  avoids pushing sums upward.
- Many decimal numbers cannot be stored exactly as floats, so `round(2.675, 2)` gives  
  `2.67`. This is not a bug in `round`.
- Formatting (`f'{x:.2f}'`) changes only how a number is shown, not the number itself.
- `math.floor`, `math.ceil`, and `math.trunc` always round in one direction; they  
  differ for negative numbers.
- For exact decimal rounding and for choosing the rounding mode, use `Decimal` created  
  from a string, together with `quantize`.
- Round as late as possible. When splitting money, work in cents and hand out  
  the remainder.
- Compare floats with `math.isclose`, not with rounding.

## Exercises

1. Without running the code, guess the results of `round(6.5)`, `round(7.5)`,  
   `round(-6.5)`, and `round(0.5)`. Then check your guesses.
2. Find two numbers with two decimal places (like `2.675`) for which `round(x, 2)`  
   gives an unexpected result. Use `f'{x:.20f}'` to explain why.
3. Write a function `round_up_to(x, step)` that always rounds up to the next multiple  
   of `step`. For example, `round_up_to(17, 5)` returns `20`. A parking garage that  
   charges for every started 15 minutes could use it.
4. Write a program that reads a price with VAT as a string, for example `'12.99'`,  
   and prints the price without 20% VAT, rounded half up to cents. Use the `decimal`  
   module for the whole calculation.
5. Extend the `split` function so that it takes a list of weights. For example,  
   `split(10000, [2, 1, 1])` should split 100 euros so that the first person pays  
   twice as much as each of the others, and the shares still add up to exactly 10000.
