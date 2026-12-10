# Type hints

In this article we learn how to add type hints to Python code. We start with  
simple variables and functions, check our code with the `mypy` tool, and  
gradually move to collections, optional values, and classes.  

## What are type hints

Python is a *dynamically typed* language. We never have to say what type a  
variable has; Python finds out while the program runs. A variable can even hold  
an integer first and a string later.  

```python
count = 10
count = 'ten'
```

This flexibility is convenient, but it has a price. When we read a function, we  
often have to guess what kind of values it expects.  

```python
def total_price(price, qty):
    return price * qty
```

Is `price` a number or a string? Can `qty` be a float? The code does not say.  

*Type hints* (also called *type annotations*) let us write the expected types  
directly into the code.  

```python
def total_price(price: float, qty: int) -> float:
    return price * qty
```

Now it is clear: `price` is a float, `qty` is an integer, and the function  
returns a float. The `: float` after a parameter and the `-> float` after the  
parentheses are the type hints.  

## Python does not check type hints

This is the most important thing to understand about type hints: Python itself  
ignores them. They are notes for people and for tools, not rules that Python  
enforces.  

```python
def total_price(price: float, qty: int) -> float:
    return price * qty


print(total_price(2.5, 4))
print(total_price('2.5', 4))
```

In the second call, we pass a string, although the hint says `float`.  

```
$ ./with_hints.py
10.0
2.52.52.52.5
```

Python runs the program without complaint. Multiplying a string by an integer  
repeats the string, so instead of `10.0` we get `2.52.52.52.5`. This is a bug,  
and it is a sneaky one: there is no error message, just a wrong result.  

So what are type hints good for, if Python ignores them? There are three main  
benefits:  

- *readability*: the code documents itself; we see what a function expects and  
  what it returns  
- *better editor support*: editors such as VS Code and PyCharm use the hints to  
  offer completion and to underline mistakes while we type  
- *type checkers*: tools such as `mypy` read the hints and find bugs like the  
  one above before we even run the program  

## Checking types with mypy

`mypy` is the most widely used type checker for Python. It is a separate  
program, so we install it first.  

```
$ pip install mypy
```

We run it on a file in the terminal.  

```
$ mypy with_hints.py
with_hints.py:6: error: Argument 1 to "total_price" has incompatible type "str"; expected "float"  [arg-type]
Found 1 error in 1 file (checked 1 source file)
```

`mypy` found the bug without running the program. The message tells us the file  
and the line number (`6`), what is wrong, and the name of the error in square  
brackets.  

When everything is fine, `mypy` says so.  

```
$ mypy variables.py
Success: no issues found in 1 source file
```

> **Note:** `mypy` only checks the code; it never runs it and never changes it.  
> A program with type errors still runs with `python` exactly as before. It is  
> up to us to fix what `mypy` reports.  

## Overview of basic types

The following table lists the types we use most often in hints.  

| Hint | Meaning | Example value |
|---|---|---|
| `int` | an integer | `42` |
| `float` | a floating-point number | `3.14` |
| `str` | a string | `'hello'` |
| `bool` | a boolean value | `True` |
| `None` | no value | `None` |
| `list[int]` | a list of integers | `[1, 2, 3]` |
| `tuple[str, int]` | a tuple of a string and an integer | `('Jan', 34)` |
| `dict[str, int]` | a dictionary with string keys and integer values | `{'Jan': 34}` |
| `set[str]` | a set of strings | `{'a', 'b'}` |
| `str \| None` | a string or `None` | `'Jan'` or `None` |
| `int \| float` | an integer or a float | `4` or `2.5` |

We go through all of them in the following sections.  

## Annotating variables

A hint for a variable is written after its name, separated with a colon.  

```python
name: str = 'Jan'
age: int = 34
height: float = 1.82
is_student: bool = False

print(name, age, height, is_student)
```

We read the first line as "the variable `name` is a string, and its value is  
`'Jan'`".  

```
$ ./variables.py
Jan 34 1.82 False
```

Once a variable has a type, `mypy` makes sure we keep to it.  

```python
age: int = 34
age = 'thirty-four'

print(age)
```

We try to put a string into an integer variable.  

```
$ mypy variables_wrong.py
variables_wrong.py:2: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]
Found 1 error in 1 file (checked 1 source file)
```

The error says that we assign a string to a variable which should hold an  
integer.  

## Type inference

Do we have to annotate every variable? No. In most cases, `mypy` works out the  
type from the value. This is called *type inference*.  

```python
count = 10
count = 'ten'
```

There are no hints here, but `mypy` sees that `count` starts as an integer and  
remembers it.  

```
$ mypy inference.py
inference.py:2: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]
Found 1 error in 1 file (checked 1 source file)
```

The rule of thumb for beginners: annotate function parameters and return values;  
for variables, add a hint only when the type is not clear from the value. A  
typical case is an empty collection.  

```python
names = []
print(names)
```

From an empty list, `mypy` cannot tell what will be stored in it.  

```
$ mypy empty_list2.py
empty_list2.py:1: error: Need type annotation for "names" (hint: "names: list[<type>] = ...")  [var-annotated]
Found 1 error in 1 file (checked 1 source file)
```

The fix is to write `names: list[str] = []`.  

## Annotating functions

Functions are where type hints help the most. Each parameter gets a hint, and  
the return type is written after an arrow, `->`, before the colon.  

```python
def greet(name: str, times: int = 1) -> str:
    return ' '.join([f'Hello {name}!'] * times)


print(greet('Jan'))
print(greet('Lucy', 2))
```

The function takes a string and an integer and returns a string.  

```python
def greet(name: str, times: int = 1) -> str:
```

When a parameter has a default value, the hint comes first and the default after  
it: `times: int = 1`. Notice the spaces around `=`; they are written differently  
than in a parameter without a hint (`times=1`).  

```
$ ./greet.py
Hello Jan!
Hello Lucy! Hello Lucy!
```

Now let us call the function in the wrong ways.  

```python
def greet(name: str, times: int = 1) -> str:
    return ' '.join([f'Hello {name}!'] * times)


greet(42)
greet('Jan', '2')
result: int = greet('Lucy')
```

We pass a number as the name, a string as the count, and store the returned  
string in an integer variable.  

```
$ mypy greet_errors.py
greet_errors.py:5: error: Argument 1 to "greet" has incompatible type "int"; expected "str"  [arg-type]
greet_errors.py:6: error: Argument 2 to "greet" has incompatible type "str"; expected "int"  [arg-type]
greet_errors.py:7: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]
Found 3 errors in 1 file (checked 1 source file)
```

`mypy` found all three mistakes. Note that the first one, `greet(42)`, would not  
even fail when the program runs; Python would happily return `'Hello 42!'`.  

## Functions that return nothing

A function without a `return` statement returns `None`. We say so with  
`-> None`.  

```python
def show_banner(title: str) -> None:
    print('*' * 20)
    print(title)
    print('*' * 20)


show_banner('Report')
```

The function only prints; it does not return a value.  

```
$ ./no_return.py
********************
Report
********************
```

The return hint also protects us from a common mistake: forgetting the `return`  
statement.  

```python
def area(width: int, height: int) -> int:
    width * height


print(area(4, 5))
```

We compute the area, but we do not return it.  

```
$ ./forgot_return.py
None
$ mypy forgot_return.py
forgot_return.py:1: error: Missing return statement  [return]
Found 1 error in 1 file (checked 1 source file)
```

Python prints `None` without any error. `mypy` knows that the function should  
return an integer and reports the missing `return`.  

## Collections

For collections, we also say what is inside them. The type of the elements is  
written in square brackets.  

```python
scores: list[int] = [72, 95, 61]
point: tuple[int, int] = (3, 5)
record: tuple[str, int, float] = ('Jan', 34, 1.82)
values: tuple[int, ...] = (1, 2, 3, 4)
ages: dict[str, int] = {'Jan': 34, 'Lucy': 28}
tags: set[str] = {'python', 'beginner'}


def average(nums: list[float]) -> float:
    return sum(nums) / len(nums)


print(average([1.5, 2.5, 3.0]))
```

Let us look at the hints one by one.  

```python
scores: list[int] = [72, 95, 61]
```

A list of integers. All elements of a list have the same type, so we write it  
only once.  

```python
point: tuple[int, int] = (3, 5)
record: tuple[str, int, float] = ('Jan', 34, 1.82)
```

Tuples are different. A tuple usually has a fixed number of elements, and each  
position can have its own type. So we list the type of every element.  

```python
values: tuple[int, ...] = (1, 2, 3, 4)
```

If a tuple has any number of elements of the same type, we write the type  
followed by three dots.  

```python
ages: dict[str, int] = {'Jan': 34, 'Lucy': 28}
```

A dictionary needs two types: first the type of the keys, then the type of the  
values.  

```
$ ./collections_ex.py
2.3333333333333335
```

`mypy` now also checks what we put into the collections.  

```python
scores: list[int] = [72, 95, 61]
scores.append('88')

ages: dict[str, int] = {'Jan': 34}
ages['Lucy'] = '28'
```

We add a string to a list of integers, and a string value to a dictionary of  
integers. Both are typical mistakes when data comes from a file or from user  
input, where everything is a string.  

```
$ mypy collections_wrong.py
collections_wrong.py:2: error: Argument 1 to "append" of "list" has incompatible type "str"; expected "int"  [arg-type]
collections_wrong.py:5: error: Incompatible types in assignment (expression has type "str", target has type "int")  [assignment]
Found 2 errors in 1 file (checked 1 source file)
```

> **Note:** the lowercase forms such as `list[int]` work since Python 3.9. In  
> older code and tutorials you will see `List[int]` and `Dict[str, int]`  
> imported from the `typing` module. They mean the same thing.  

## Optional values

Many functions return a value only sometimes. The `get` method of a dictionary,  
for example, returns `None` when the key is missing. We describe such a value  
with the `|` operator, which means "or".  

```python
users = {1: 'Jan', 2: 'Lucy'}


def find_user(user_id: int) -> str | None:
    return users.get(user_id)


name = find_user(3)
print(name.upper())
```

The function returns a string, or `None` if there is no such user. We read  
`str | None` as "a string or None".  

```
$ ./find_user.py
Traceback (most recent call last):
  ...
AttributeError: 'NoneType' object has no attribute 'upper'
```

There is no user with id 3, so `name` is `None`, and `None` has no `upper`  
method. This is one of the most frequent errors in Python programs. `mypy`  
catches it in advance.  

```
$ mypy find_user.py
find_user.py:9: error: Item "None" of "str | None" has no attribute "upper"  [union-attr]
Found 1 error in 1 file (checked 1 source file)
```

The message says: the value may be `None`, and `None` has no `upper`. The fix is  
to check for `None` first.  

```python
users = {1: 'Jan', 2: 'Lucy'}


def find_user(user_id: int) -> str | None:
    return users.get(user_id)


for user_id in [1, 3]:
    name = find_user(user_id)

    if name is None:
        print(f'user {user_id} not found')
    else:
        print(name.upper())
```

`mypy` understands the `if` statement. In the `else` branch, `name` cannot be  
`None` anymore, so it is treated as a string.  

```
$ ./find_user2.py
JAN
user 3 not found
$ mypy find_user2.py
Success: no issues found in 1 source file
```

> **Note:** in older code, you will see `Optional[str]` from the `typing`  
> module. It means the same as `str | None`, which works since Python 3.10.  

## Optional parameters

The `| None` hint is often used for a parameter whose default value is `None`.  

```python
def add_item(item: str, items: list[str] | None = None) -> list[str]:
    if items is None:
        items = []
    items.append(item)
    return items


print(add_item('pen'))
print(add_item('cup'))
print(add_item('lamp', ['book']))
```

The `items` parameter is either a list of strings or `None`. If no list is  
given, we create a new, empty one.  

```
$ ./default_none.py
['pen']
['cup']
['book', 'lamp']
```

Why not simply write `items: list[str] = []`? Because a default value is created  
only once, when the function is defined. All calls would share the same list,  
and `add_item('cup')` would return `['pen', 'cup']`. Using `None` as the default  
is the standard way to avoid this trap.  

## Several possible types

The `|` operator works with any types, not only with `None`.  

```python
def double(value: int | float) -> int | float:
    return value * 2


print(double(4))
print(double(2.5))
```

The function accepts an integer or a float.  

```
$ ./union.py
8
5.0
```

For numbers, there is a shortcut: wherever a `float` is expected, an `int` is  
accepted too.  

```python
def half(value: float) -> float:
    return value / 2


print(half(10))
```

We pass the integer `10` to a `float` parameter, and `mypy` has no objection.  

```
$ mypy float_int.py
Success: no issues found in 1 source file
```

So `float` is usually enough, and `int | float` is rarely needed.  

## Allowed values with Literal

Sometimes a parameter accepts only a few specific values. The `Literal` type  
lists them.  

```python
from typing import Literal


def convert(degrees: float, to: Literal['c', 'f']) -> float:
    if to == 'f':
        return degrees * 9 / 5 + 32
    return (degrees - 32) * 5 / 9


print(convert(100, 'f'))
print(convert(20, 'k'))
```

The `to` parameter must be the string `'c'` or `'f'`.  

```
$ ./literal_ex.py
212.0
-6.666666666666667
$ mypy literal_ex.py
literal_ex.py:11: error: Argument 2 to "convert" has incompatible type "Literal['k']"; expected "Literal['c', 'f']"  [arg-type]
Found 1 error in 1 file (checked 1 source file)
```

Python computes a nonsense result for `'k'`; `mypy` reports the invalid value.  

## Type aliases

Long hints can be given a name with the `type` statement. The name is then used  
like any other type.  

```python
type Point = tuple[float, float]


def distance(a: Point, b: Point) -> float:
    return ((a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2) ** 0.5


print(distance((0, 0), (3, 4)))
```

`Point` is shorter and says more than `tuple[float, float]`.  

```
$ ./alias.py
5.0
```

> **Note:** the `type` statement is new in Python 3.12. In older versions, write  
> a plain assignment: `Point = tuple[float, float]`.  

## Classes as types

Every class is also a type. The hints of dataclass fields are required; they are  
how a dataclass knows its fields.  

```python
from dataclasses import dataclass


@dataclass
class Product:
    name: str
    price: float
    qty: int = 0

    def total(self) -> float:
        return self.price * self.qty


def most_valuable(products: list[Product]) -> Product:
    return max(products, key=lambda p: p.total())


products = [
    Product('pen', 1.5, 100),
    Product('cup', 4.25, 20),
    Product('lamp', 25.0, 3),
]

best = most_valuable(products)
print(best)
print(best.total())
```

The `most_valuable` function takes a list of `Product` objects and returns one  
`Product`. In methods, the `self` parameter does not need a hint.  

```
$ ./classes.py
Product(name='pen', price=1.5, qty=100)
150.0
```

With the class as a type, `mypy` checks both the constructor and the attributes.  

```python
from dataclasses import dataclass


@dataclass
class Product:
    name: str
    price: float
    qty: int = 0


p = Product('pen', '1.5')
print(p.weight)
```

We pass the price as a string and use an attribute that does not exist.  

```
$ mypy classes_wrong.py
classes_wrong.py:11: error: Argument 2 to "Product" has incompatible type "str"; expected "float"  [arg-type]
classes_wrong.py:12: error: "Product" has no attribute "weight"  [attr-defined]
Found 2 errors in 1 file (checked 1 source file)
```

A typo in an attribute name is found before the program runs.  

## Functions as parameters

A function can be passed to another function. Its type is written with  
`Callable`: the parameter types in a list, then the return type.  

```python
from collections.abc import Callable


def apply(func: Callable[[int], int], values: list[int]) -> list[int]:
    return [func(v) for v in values]


def square(x: int) -> int:
    return x * x


print(apply(square, [1, 2, 3, 4]))
print(apply(lambda x: x + 10, [1, 2, 3]))
```

`Callable[[int], int]` means "a function which takes one integer and returns an  
integer".  

```
$ ./callable_ex.py
[1, 4, 9, 16]
[11, 12, 13]
```

## The Any type

The `Any` type means "any type at all". It switches off type checking for a  
value.  

```python
from typing import Any


def show(value: Any) -> None:
    print(value.upper())


show(42)
```

Integers have no `upper` method, but `mypy` does not complain.  

```
$ mypy any_ex.py
Success: no issues found in 1 source file
$ ./any_ex.py
Traceback (most recent call last):
  ...
AttributeError: 'int' object has no attribute 'upper'
```

`Any` is an escape hatch for values whose type we cannot describe. Use it  
rarely; every `Any` is a place where `mypy` cannot help.  

## Asking mypy about a type

When we are not sure what type `mypy` has inferred, we can ask it with  
`reveal_type`.  

```python
words = ['sky', 'forest', 'cloud']
lengths = {w: len(w) for w in words}
first = words[0]

reveal_type(words)
reveal_type(lengths)
reveal_type(first)
```

`mypy` prints the type of each expression as a note.  

```
$ mypy reveal.py
reveal.py:5: note: Revealed type is "list[str]"
reveal.py:6: note: Revealed type is "dict[str, int]"
reveal.py:7: note: Revealed type is "str"
Success: no issues found in 1 source file
```

`reveal_type` is meant for `mypy`; remove it before running the program, or  
import it with `from typing import reveal_type`.  

## Summary

| Task | Code |
|---|---|
| Annotate a variable | `age: int = 34` |
| Annotate parameters | `def f(name: str, times: int = 1):` |
| Annotate the return value | `def f() -> str:` |
| Function returns nothing | `def f() -> None:` |
| List, set | `list[int]`, `set[str]` |
| Tuple with fixed elements | `tuple[str, int]` |
| Tuple of any length | `tuple[int, ...]` |
| Dictionary | `dict[str, int]` |
| Value or None | `str \| None` |
| One of several types | `int \| str` |
| Only specific values | `Literal['c', 'f']` |
| Type alias | `type Point = tuple[float, float]` |
| A function | `Callable[[int], int]` |
| Any type | `Any` |
| Check the code | `mypy program.py` |
| Show the inferred type | `reveal_type(x)` |

In this article we have learned how to write type hints for variables,  
functions, collections, optional values, and classes, and how to check them with  
`mypy`. Remember that Python ignores type hints when it runs a program; they  
help only when we read the code, use a good editor, or run a type checker. Make  
running `mypy` a habit, and it will find many bugs before your users do.
