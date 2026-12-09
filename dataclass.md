# Python dataclasses

In this lesson, we learn how to create simple classes for storing data with the  
`dataclass` decorator.

Many classes we write exist mainly to hold some data: a person with a name and an age,  
a point with `x` and `y` coordinates, a product with a title and a price. For such classes,  
we keep writing the same code over and over again. The `dataclass` decorator writes  
this repetitive code for us.

## A regular class

Let's start with an ordinary class, the way we already know how to write it.

```python
# regular_class.py

class Person:

    def __init__(self, name, age):
        self.name = name
        self.age = age


p = Person('John Doe', 34)
print(p)
```

The class has a constructor (the `__init__` method), which stores the name and the  
age of a person.

```
$ python regular_class.py
<__main__.Person object at 0x7f919c4770e0>
```

The output is not very helpful. Python only tells us that this is a `Person` object  
and where it lives in memory. It does not show us the name or the age.

To get a nice output, we have to write the `__repr__` method ourselves. And if we want  
to compare two people with `==`, we also have to write the `__eq__` method.

```python
# regular_class2.py

class Person:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __repr__(self):
        return f'Person(name={self.name!r}, age={self.age})'

    def __eq__(self, other):
        return self.name == other.name and self.age == other.age


p = Person('John Doe', 34)
print(p)

p2 = Person('John Doe', 34)
print(p == p2)
```

```
$ python regular_class2.py
Person(name='John Doe', age=34)
True
```

Now it works, but look at how much code we needed for a class that only stores two  
values. Notice also that the names `name` and `age` are repeated many times. If we add  
a new attribute, we have to update all three methods.

## Our first dataclass

Here is the same class written as a dataclass.

```python
# simple_dataclass.py

from dataclasses import dataclass


@dataclass
class Person:
    name: str
    age: int


p = Person('John Doe', 34)
print(p)
print(p.name)
print(p.age)
```

Let's go through the example step by step.

```python
from dataclasses import dataclass
```

The `dataclass` decorator lives in the `dataclasses` module, so we import it first.

```python
@dataclass
class Person:
```

We put `@dataclass` on the line just above the class. This is called *decorating*  
the class.

```python
    name: str
    age: int
```

Inside the class, we list the data the class holds. Each line has a name, a colon,  
and a type. These are called *fields*. A field is a class variable with a type annotation.  
Here we have two fields: `name`, which is a string, and `age`, which is an integer.

```python
p = Person('John Doe', 34)
```

We create a `Person` object. We did not write any `__init__` method, yet we can pass  
the name and the age. The `dataclass` decorator created the `__init__` method for us.  
The values are assigned to the fields in the order in which the fields are written  
in the class.

```
$ python simple_dataclass.py
Person(name='John Doe', age=34)
John Doe
34
```

The object is printed in a readable form. The decorator also created the `__repr__`  
method for us.

## What we get for free

By default, the `dataclass` decorator generates three methods:

| Method     | What it does                                       |
|------------|----------------------------------------------------|
| `__init__` | creates the object and sets the fields             |
| `__repr__` | returns a readable text form of the object         |
| `__eq__`   | compares two objects field by field with `==`      |

We have already seen `__init__` and `__repr__`. Let's try the `__eq__` method.

```python
# equality.py

from dataclasses import dataclass


@dataclass
class Person:
    name: str
    age: int


p1 = Person('John Doe', 34)
p2 = Person('John Doe', 34)
p3 = Person('Jane Doe', 28)

print(p1 == p2)
print(p1 == p3)
```

Two dataclass objects are equal when all their fields are equal.

```
$ python equality.py
True
False
```

`p1` and `p2` have the same name and age, so they are equal. `p3` has different  
values, so it is not equal to `p1`.

> **Note:** If we write one of these methods in the class ourselves, the decorator  
> does not replace it. Our own version is kept.

## Types are not checked

The types we write next to the fields (`str`, `int`) are hints for people and for  
tools such as code editors. Python itself does not check them.

```python
# no_type_check.py

from dataclasses import dataclass


@dataclass
class Person:
    name: str
    age: int


p = Person('John Doe', 'thirty-four')
print(p)
```

The `age` field should be an integer, but we pass a string.

```
$ python no_type_check.py
Person(name='John Doe', age='thirty-four')
```

The program runs without any error. It is our responsibility to pass values of the  
correct type.

## Default values

A field can have a default value. We write it after the type with the `=` operator.

```python
# default_values.py

from dataclasses import dataclass


@dataclass
class Person:
    name: str = 'unknown'
    age: int = 0


p1 = Person('John Doe', 34)
print(p1)

p2 = Person('Jane Doe')
print(p2)

p3 = Person()
print(p3)
```

When we do not pass a value for a field, the default value is used.

```
$ python default_values.py
Person(name='John Doe', age=34)
Person(name='Jane Doe', age=0)
Person(name='unknown', age=0)
```

`p1` gets both values from us. `p2` gets only the name; the age is the default `0`.  
`p3` uses both default values.

### Fields with defaults go last

Fields without a default value must come before fields with a default value.  
The following class does not work:

```python
# default_order.py

from dataclasses import dataclass


@dataclass
class Person:
    name: str = 'unknown'
    age: int
```

```
$ python default_order.py
...
TypeError: non-default argument 'age' follows default argument 'name'
```

The rule is the same as for function parameters: required parameters first,  
optional ones after them. To fix the class, put `age: int` above `name`, or give  
`age` a default value too.

## Lists as default values

What if a field should start as an empty list? We might try this:

```python
# mutable_bad.py

from dataclasses import dataclass


@dataclass
class Student:
    name: str
    grades: list = []
```

```
$ python mutable_bad.py
...
ValueError: mutable default <class 'list'> for field grades is not allowed: use default_factory
```

Python refuses. If this were allowed, all students would share one and the same list,  
and a grade added to one student would appear for every student. The error message  
already tells us the solution: `default_factory`.

```python
# default_factory.py

from dataclasses import dataclass, field


@dataclass
class Student:
    name: str
    grades: list = field(default_factory=list)


s1 = Student('John')
s2 = Student('Jane')

s1.grades.append(1)
s1.grades.append(2)

print(s1)
print(s2)
```

We import the `field` function and use `field(default_factory=list)`. Each time a new  
`Student` is created, Python calls `list()` and so each student gets their own  
new, empty list.

```
$ python default_factory.py
Student(name='John', grades=[1, 2])
Student(name='Jane', grades=[])
```

The grades were added only to John. Jane's list stays empty.

The same applies to dictionaries and sets: use `field(default_factory=dict)` and  
`field(default_factory=set)`.

## More options with the field function

The `field` function can do more. With it, we can tell the decorator how to treat  
a single field.

```python
# fields.py

from dataclasses import dataclass, field


@dataclass
class Person:
    name: str
    age: int
    occupation: str = field(init=False, repr=False, default='unemployed')


p = Person('John Doe', 34)
print(p)
print(p.occupation)

p.occupation = 'gardener'
print(f'{p.name} is a {p.occupation}')
```

The `occupation` field uses three options:

- `init=False`: the field is not a parameter of `__init__`; we cannot pass it  
  when creating the object
- `repr=False`: the field is not shown when we print the object
- `default='unemployed'`: the starting value of the field

```
$ python fields.py
Person(name='John Doe', age=34)
unemployed
John Doe is a gardener
```

The printed object does not show the occupation, but the field exists and we can read  
it and change it like any other attribute.

## Decorator parameters

So far, we have used `@dataclass` without any parameters. We can pass parameters to  
the decorator to change its behaviour. The following three declarations are the same:

```python
@dataclass
class Person:
    ...

@dataclass()
class Person:
    ...

@dataclass(init=True, repr=True, eq=True, order=False, unsafe_hash=False, frozen=False)
class Person:
    ...
```

The third line shows the default values of the most common parameters.

| Parameter     | Default | Meaning when set to `True`                                     |
|---------------|---------|----------------------------------------------------------------|
| `init`        | `True`  | generate `__init__`                                            |
| `repr`        | `True`  | generate `__repr__`                                            |
| `eq`          | `True`  | generate `__eq__`                                              |
| `order`       | `False` | generate `<`, `<=`, `>`, `>=` comparisons                      |
| `frozen`      | `False` | make the fields read-only after the object is created         |
| `unsafe_hash` | `False` | force generating `__hash__` (rarely needed; leave it alone)    |

In the next two sections, we look at `frozen` and `order`.

## Frozen dataclasses

Sometimes we want an object that cannot change after it is created. For this, we set  
the `frozen` parameter to `True`.

```python
# frozen.py

from dataclasses import dataclass


@dataclass(frozen=True)
class Person:
    name: str
    age: int


p = Person('John Doe', 34)
print(p)

p.age = 35
```

We create a person and then try to change their age.

```
$ python frozen.py
Person(name='John Doe', age=34)
Traceback (most recent call last):
  ...
dataclasses.FrozenInstanceError: cannot assign to field 'age'
```

The object is printed, but the assignment fails. A frozen object is read-only.  
This protects data that should never change by mistake.

## Comparing and sorting

By default, dataclass objects can be compared only with `==` and `!=`. If we try  
`p1 < p2`, we get a `TypeError`. When we set `order=True`, the decorator also  
generates the `<`, `<=`, `>`, and `>=` operators.

```python
# sorting.py

from dataclasses import dataclass


@dataclass(order=True)
class User:
    fname: str
    lname: str
    occupation: str


u1 = User('John', 'Doe', 'gardener')
u2 = User('Adam', 'Roe', 'student')

print(u1 < u2)
print(u1 > u2)

users = [User('John', 'Doe', 'gardener'), User('Adam', 'Roe', 'student'),
         User('Jane', 'Doe', 'teacher'), User('Roger', 'Roe', 'driver'),
         User('John', 'Adams', 'dentist'), User('Sam', 'Brown', 'actor')]

for user in sorted(users):
    print(user)
```

How does Python decide which user is "smaller"? It compares the fields one by one,  
in the order they are written in the class. First it compares `fname`. Only if the first  
names are equal does it look at `lname`, and then at `occupation`.

```
$ python sorting.py
False
True
User(fname='Adam', lname='Roe', occupation='student')
User(fname='Jane', lname='Doe', occupation='teacher')
User(fname='John', lname='Adams', occupation='dentist')
User(fname='John', lname='Doe', occupation='gardener')
User(fname='Roger', lname='Roe', occupation='driver')
User(fname='Sam', lname='Brown', occupation='actor')
```

`'John'` comes after `'Adam'` in alphabetical order, so `u1 < u2` is `False`.  
The users are sorted by first name. The two Johns are then sorted by last name:  
Adams before Doe.

### Sorting by another field

What if we want to sort by last name instead? We do not need `order=True` for that.  
We tell the `sorted` function what to sort by with the `key` parameter.

```python
# sort_key.py

from dataclasses import dataclass


@dataclass
class User:
    fname: str
    lname: str
    occupation: str


users = [User('John', 'Doe', 'gardener'), User('Adam', 'Roe', 'student'),
         User('Jane', 'Doe', 'teacher'), User('Roger', 'Roe', 'driver'),
         User('John', 'Adams', 'dentist'), User('Sam', 'Brown', 'actor')]

by_lname = sorted(users, key=lambda u: (u.lname, u.fname))

for user in by_lname:
    print(user)
```

The `lambda` function returns a tuple `(last name, first name)` for each user.  
The users are sorted by last name, and people with the same last name are sorted  
by first name.

```
$ python sort_key.py
User(fname='John', lname='Adams', occupation='dentist')
User(fname='Sam', lname='Brown', occupation='actor')
User(fname='Jane', lname='Doe', occupation='teacher')
User(fname='John', lname='Doe', occupation='gardener')
User(fname='Adam', lname='Roe', occupation='student')
User(fname='Roger', lname='Roe', occupation='driver')
```

## Converting to a dictionary

The `asdict` function turns a dataclass object into a dictionary. The field names  
become the keys. This is useful, for example, when we want to save the data to a  
JSON file.

```python
# as_dict_fun.py

from dataclasses import dataclass, asdict


@dataclass
class Person:
    name: str
    occupation: str
    age: int


p = Person('John Doe', 'gardener', 34)
print(p)

data = asdict(p)
print(data)
print(data['occupation'])
```

We import `asdict` together with `dataclass`.

```
$ python as_dict_fun.py
Person(name='John Doe', occupation='gardener', age=34)
{'name': 'John Doe', 'occupation': 'gardener', 'age': 34}
gardener
```

The first line is the object printed with `__repr__`. The second line is the  
dictionary. In the third line, we read one value from the dictionary by its key.

## Pattern matching

> This section requires Python 3.10 or newer, which introduced the `match` statement.

Dataclasses work well with the `match` statement. We can check what values the fields  
of an object have and react accordingly.

```python
# points.py

from dataclasses import dataclass


@dataclass
class Point:
    x: int
    y: int


def check(p):
    match p:
        case Point(x=0, y=0):
            print(f'{p}: origin')
        case Point(x=_, y=0):
            print(f'{p}: on x axis')
        case Point(x=0, y=_):
            print(f'{p}: on y axis')
        case Point(x, y) if x > 0 and y > 0:
            print(f'{p}: quadrant I')
        case Point(x, y) if x < 0 and y > 0:
            print(f'{p}: quadrant II')
        case Point(x, y) if x < 0 and y < 0:
            print(f'{p}: quadrant III')
        case Point(x, y) if x > 0 and y < 0:
            print(f'{p}: quadrant IV')
        case _:
            print('not a point')


points = [Point(3, 0), Point(0, 0), Point(-4, -5), Point(0, 5),
          Point(4, 8), Point(-5, 3), Point(6, -4)]

for p in points:
    check(p)

check('hello')
```

The `check` function tells us where a point lies: at the origin, on one of the axes,  
or in one of the four quadrants. Python tries the `case` arms from top to bottom and  
runs the first one that matches.

```python
case Point(x=0, y=0):
    print(f'{p}: origin')
```

This arm matches a `Point` whose `x` is `0` and whose `y` is `0`.

```python
case Point(x=_, y=0):
    print(f'{p}: on x axis')
```

The underscore `_` means "any value". This arm matches any point whose `y` is `0`.  
The origin was already handled by the arm above, so it never gets here.

```python
case Point(x, y) if x > 0 and y > 0:
    print(f'{p}: quadrant I')
```

Here, the values of the fields are stored in the variables `x` and `y`. The part  
after `if` is called a *guard*. The arm matches only if the condition is true; here,  
if both coordinates are positive.

We can write `Point(x, y)` without the field names because the dataclass decorator  
remembers the order of the fields.

```python
case _:
    print('not a point')
```

The last arm matches anything else. We test it by passing a string.

```
$ python points.py
Point(x=3, y=0): on x axis
Point(x=0, y=0): origin
Point(x=-4, y=-5): quadrant III
Point(x=0, y=5): on y axis
Point(x=4, y=8): quadrant I
Point(x=-5, y=3): quadrant II
Point(x=6, y=-4): quadrant IV
not a point
```

## Summary

- The `@dataclass` decorator, imported from the `dataclasses` module, writes common  
  methods for us.
- Fields are written as `name: type`, optionally with a default value.
- By default we get `__init__`, `__repr__`, and `__eq__`.
- Type hints are not checked by Python.
- Fields with default values must come after fields without them.
- For lists, dictionaries, and sets, use `field(default_factory=...)`.
- `frozen=True` makes objects read-only; `order=True` makes them sortable.
- `asdict` turns an object into a dictionary.

## Exercises

1. Create a `Book` dataclass with the fields `title`, `author`, and `year`. Create  
   two books and print them.
2. Add a `pages` field with the default value `0`. Create a book without passing  
   the number of pages.
3. Create a list of five books and sort it by year.
4. Make the `Book` class frozen and try to change the title of a book. What happens?
5. Create a `Library` dataclass with a `name` field and a `books` field that starts  
   as an empty list. Add a few books to it and print the library.
