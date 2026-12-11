# Sorting in Python

In this article we learn how to sort data in Python. We start with the simplest  
case, a list of numbers, and move step by step towards sorting dictionaries,  
dataclasses, and records by several criteria.  

## What is sorting

Sorting means arranging elements in a particular order. We do it all the time in  
everyday life: a phone book is sorted by name, a bank statement by date, and a  
league table by points.  

In computer science, many algorithms have been developed for sorting, including  
merge sort, quick sort, insertion sort, selection sort, and bubble sort. You do  
not need to know how they work to sort data in Python; the language does the  
work for you. It is enough to know *what* you want to sort and *in which order*.  

> **Note:** the word *sorting* has a second meaning: categorizing, that is,  
> putting similar elements into groups. In this article, sorting always means  
> ordering.  

The opposite of sorting, rearranging elements into a random order, is called  
*shuffling*.  

## Sort order

There are two basic directions:  

| Order      | Numbers     | Letters     | Dates                  |
|------------|-------------|-------------|------------------------|
| Ascending  | 0, 1, 2 … 9 | a, b, c … z | earlier before later   |
| Descending | 9, 8, 7 … 0 | z, y, x … a | later before earlier   |

Ascending order is the default everywhere in Python. For example, the date  
1/1/2020 comes before 1/1/2021 in ascending order.  

## Sort keys

The *sort key* is the property we sort by. When we sort a list of numbers, the  
key is the number itself. But when we sort people, we have to decide: do we sort  
them by name, by age, or by city?  

We can also sort by several keys. For instance, we could sort users by last name  
(the *primary* key), and users with the same last name by their first name (the  
*secondary* key). This is exactly how a phone book works.  

## Our first sort

Let us start with the simplest possible example.  

```python
nums = [5, 2, 9, 1, 7]

nums.sort()
print(nums)
```

We have a list of five numbers. We call its `sort` method and print the list.  

```
$ ./first_sort.py
[1, 2, 5, 7, 9]
```

The numbers are now in ascending order.  

## The sort and sorted functions

Python has two tools for sorting:  

- `list.sort` is a method of lists; it sorts the list *in place*, which means it  
  changes the original list.  
- `sorted` is a built-in function; it leaves the original data alone and returns  
  a *new* sorted list.  

Both accept the same two optional parameters:  

- `key` is a function that tells Python what to sort by.  
- `reverse` set to `True` sorts in descending order.  

Which one should you use? Use `sort` when you no longer need the original order.  
Use `sorted` when you need to keep the original, or when your data is not a list  
(a tuple, a string, a set, or a dictionary).  

## Sort a list in place

The `sort` method modifies the original list.  

```python
words = ['forest', 'wood', 'tool', 'arc', 'sky', 'poor', 'cloud', 'rock']
vals = [2, 1, 0, 3, 4, 6, 5, 7]

words.sort()
print(words)

vals.sort()
print(vals)
```

We sort a list of strings and a list of integers. Strings are sorted  
alphabetically, integers numerically.  

```
$ ./sort_inplace.py
['arc', 'cloud', 'forest', 'poor', 'rock', 'sky', 'tool', 'wood']
[0, 1, 2, 3, 4, 5, 6, 7]
```

## A common mistake: sort returns None

Beginners often write `nums = nums.sort()` and are surprised that their list is  
gone. The `sort` method changes the list and returns `None`.  

```python
nums = [3, 1, 2]

result = nums.sort()

print('result:', result)
print('nums:  ', nums)
```

The sorted data lives in `nums`, not in `result`.  

```
$ ./sort_none.py
result: None
nums:   [1, 2, 3]
```

If you want the sorted list as a return value, use `sorted` instead.  

## The sorted function

The `sorted` function does not touch the original list; it creates a new sorted  
list.  

```python
words = ['forest', 'wood', 'brisk', 'tree', 'sky', 'cloud', 'rock', 'falcon']

sorted_words = sorted(words)

print('Original:', words)
print('Sorted:  ', sorted_words)
```

After the call, we have two lists: the original one, which is intact, and the  
new sorted one.  

```
$ ./sorted_fun.py
Original: ['forest', 'wood', 'brisk', 'tree', 'sky', 'cloud', 'rock', 'falcon']
Sorted:   ['brisk', 'cloud', 'falcon', 'forest', 'rock', 'sky', 'tree', 'wood']
```

## Sorting other iterables

Only lists have the `sort` method. Tuples, strings, sets, and dictionaries do  
not. The `sorted` function, however, accepts any iterable and always returns a  
list.  

```python
nums_tuple = (4, 1, 3, 2)
letters = 'python'
colours = {'red', 'green', 'blue'}
prices = {'banana': 0.25, 'apple': 0.5, 'cherry': 3.0}

print(sorted(nums_tuple))
print(sorted(letters))
print(sorted(colours))
print(sorted(prices))

print(''.join(sorted(letters)))
```

We sort a tuple, a string, a set, and a dictionary.  

```python
print(sorted(prices))
```

When we sort a dictionary, we get its keys. We show how to sort dictionaries by  
their values later in this article.  

```python
print(''.join(sorted(letters)))
```

Sorting a string gives a list of characters. To turn it back into a string, we  
join the characters.  

```
$ ./sorted_iterables.py
[1, 2, 3, 4]
['h', 'n', 'o', 'p', 't', 'y']
['blue', 'green', 'red']
['apple', 'banana', 'cherry']
hnopty
```

## Ascending and descending order

The direction is controlled with the `reverse` parameter.  

```python
words = ['forest', 'wood', 'tool', 'arc', 'sky', 'poor', 'cloud', 'rock']

words.sort()
print(words)

words.sort(reverse=True)
print(words)

nums = [5, 2, 9, 1, 7]
print(sorted(nums, reverse=True))
```

We sort the words in ascending and then in descending order. The `reverse`  
parameter works the same way with `sorted`.  

```
$ ./sort_reverse.py
['arc', 'cloud', 'forest', 'poor', 'rock', 'sky', 'tool', 'wood']
['wood', 'tool', 'sky', 'rock', 'poor', 'forest', 'cloud', 'arc']
[9, 7, 5, 2, 1]
```

## Understanding the key parameter

The `key` parameter is the most important sorting tool in Python, so let us take  
a closer look at it before we use it.  

The `key` is a function. Python calls it once for every element, and then sorts  
the elements by the values the function returned. The elements themselves are  
not changed.  

To see this in action, we write a key function which prints what it does.  

```python
def show_len(word):
    print(f'key called for {word!r} -> {len(word)}')
    return len(word)

words = ['banana', 'fig', 'apple', 'kiwi']

result = sorted(words, key=show_len)
print(result)
```

The `show_len` function returns the length of a word. Note that we pass the  
function itself, `key=show_len`, and not the result of calling it,  
`key=show_len()`.  

```
$ ./key_explained.py
key called for 'banana' -> 6
key called for 'fig' -> 3
key called for 'apple' -> 5
key called for 'kiwi' -> 4
['fig', 'kiwi', 'apple', 'banana']
```

The key function was called exactly once per word. Python then sorted the words  
by the numbers 6, 3, 5, and 4. The result contains the original words, not the  
numbers.  

There are three common ways to give a key:  

- a built-in function, such as `len`, `str.lower`, `int`, or `sum`  
- our own function defined with `def`  
- an anonymous function written with `lambda`  

A `lambda` is a short, one-expression function without a name. The following two  
definitions are equivalent:  

```python
def last_char(word):
    return word[-1]

last_char = lambda word: word[-1]
```

## Sort by string length

Since `len` is a function that takes one value, we can pass it directly as the  
key.  

```python
words = ['forest', 'wood', 'tool', 'sky', 'poor', 'cloud', 'rock', 'if']

words.sort(key=len)
print(words)

words.sort(key=len, reverse=True)
print(words)
```

We sort the words from the shortest to the longest, and then the other way  
round.  

```
$ ./sort_by_len.py
['if', 'sky', 'wood', 'tool', 'poor', 'rock', 'cloud', 'forest']
['forest', 'cloud', 'wood', 'tool', 'poor', 'rock', 'sky', 'if']
```

Notice the four-letter words `wood`, `tool`, `poor`, and `rock`. They have the  
same length, so Python keeps them in their original order. This is called a  
*stable* sort; we return to it later.  

## Sort strings regardless of case

By default, all words starting with an uppercase letter come before all words  
starting with a lowercase letter. The reason is that Python compares strings by  
the numeric codes of their characters, and uppercase letters have smaller codes.  

```python
for c in 'AZaz':
    print(c, ord(c))
```

The `ord` function returns the code of a character.  

```
$ ./ord_values.py
A 65
Z 90
a 97
z 122
```

Even `Z` (90) is smaller than `a` (97). To sort words the way a human would, we  
compare their lowercase versions.  

```python
text = 'Today is a beautiful day. Andy went fishing.'
words = text.replace('.', '').split()

print('Case sensitive:  ', sorted(words))
print('Case insensitive:', sorted(words, key=str.lower))
```

We pass the `str.lower` method as the key. Python lowercases each word for the  
comparison only; the words in the result keep their original case.  

```
$ ./sort_case.py
Case sensitive:   ['Andy', 'Today', 'a', 'beautiful', 'day', 'fishing', 'is', 'went']
Case insensitive: ['a', 'Andy', 'beautiful', 'day', 'fishing', 'is', 'Today', 'went']
```

## Sort numbers stored as strings

Data read from files, forms, or the command line often arrives as strings.  
Strings are compared character by character, which gives surprising results for  
numbers.  

```python
vals = ['10', '9', '100', '2', '33']

print(sorted(vals))
print(sorted(vals, key=int))
```

In the first sort, `'100'` comes before `'2'` because the character `1` comes  
before `2`. Passing `int` as the key converts each value to an integer for the  
comparison.  

```
$ ./sort_num_strings.py
['10', '100', '2', '33', '9']
['2', '9', '10', '33', '100']
```

The same problem appears with file names that contain numbers.  

```python
files = ['img12.png', 'img10.png', 'img2.png', 'img1.png']

print(sorted(files))
print(sorted(files, key=lambda name: int(name[3:-4])))
```

The lambda cuts off the `img` prefix and the `.png` suffix and turns the rest  
into an integer.  

```
$ ./sort_files.py
['img1.png', 'img10.png', 'img12.png', 'img2.png']
['img1.png', 'img2.png', 'img10.png', 'img12.png']
```

## Sort a list of dates

Dates stored as strings have the same problem: they are sorted as text, not as  
dates.  

```python
from datetime import datetime

values = ['8-Nov-19', '21-Jun-16', '1-Nov-18', '7-Apr-19']

print(sorted(values))

values.sort(key=lambda d: datetime.strptime(d, '%d-%b-%y'))
print(values)
```

The `strptime` function parses a string into a `datetime` object according to  
the given format. `%d` is the day, `%b` the abbreviated month name, and `%y` the  
two-digit year. The list is then effectively sorted by real dates.  

```
$ ./sort_dates.py
['1-Nov-18', '21-Jun-16', '7-Apr-19', '8-Nov-19']
['21-Jun-16', '1-Nov-18', '7-Apr-19', '8-Nov-19']
```

The first, text-based sort is clearly wrong; the second one is in calendar  
order.  

> **Tip:** if you control the format, store dates as `YYYY-MM-DD`, for example  
> `2019-11-08`. In this format, alphabetical order and date order are the same.  

## How tuples are compared

Before sorting nested data, we need to know how Python compares tuples (and  
lists). It compares the first elements; only if they are equal does it look at  
the second elements, and so on. It is the same way we compare words letter by  
letter.  

```python
print((1, 5) < (2, 0))
print((1, 5) < (1, 9))
print(('Doe', 'Jane') < ('Doe', 'John'))
```

In the first comparison, 1 is less than 2 and the second elements are not looked  
at. In the second one, the first elements are equal, so 5 and 9 decide.  

```
$ ./tuple_compare.py
True
True
True
```

## Sort a list by element index

When a list contains tuples, the default sort uses the first element of each  
tuple. With a key, we can choose a different element.  

```python
vals = [(4, 0), (0, -2), (3, 5), (1, 1), (-1, 3)]

vals.sort()
print(vals)

vals.sort(key=lambda e: e[1])
print(vals)
```

First we sort by the first elements. Then the lambda returns the second element  
of each tuple, `e[1]`, and the tuples are sorted by it.  

```
$ ./sort_tuples.py
[(-1, 3), (0, -2), (1, 1), (3, 5), (4, 0)]
[(0, -2), (4, 0), (1, 1), (-1, 3), (3, 5)]
```

## Sort a list by the sum of nested lists

Suppose each inner list contains several scores, and the final ranking is the  
sum of the scores. The built-in `sum` function is a perfect key.  

```python
data = [[10, 11, 12, 13], [9, 10, 11, 12], [8, 9, 10, 11], [10, 9, 8, 7],
        [6, 7, 8, 9], [5, 5, 5, 1], [5, 5, 5, 5], [3, 4, 5, 6], [10, 1, 1, 2]]

data.sort(key=sum)

for row in data:
    print(row, sum(row))
```

We print each row together with its sum so that we can check the order.  

```
$ ./sort_sum.py
[10, 1, 1, 2] 14
[5, 5, 5, 1] 16
[3, 4, 5, 6] 18
[5, 5, 5, 5] 20
[6, 7, 8, 9] 30
[10, 9, 8, 7] 34
[8, 9, 10, 11] 38
[9, 10, 11, 12] 42
[10, 11, 12, 13] 46
```

Without the key, the lists would be sorted by their first elements, then by  
their second elements, and so on.  

## Sort a list of dictionaries

Dictionaries cannot be compared with each other, so a list of dictionaries  
cannot be sorted without a key. The key picks the value we want to sort by.  

```python
users = [
    {'first_name': 'John', 'last_name': 'Doe', 'born': 1987},
    {'first_name': 'Jane', 'last_name': 'Doe', 'born': 1996},
    {'first_name': 'Robert', 'last_name': 'Brown', 'born': 1977},
    {'first_name': 'Lucia', 'last_name': 'Smith', 'born': 2002},
    {'first_name': 'Patrick', 'last_name': 'Dempsey', 'born': 1994}
]

users.sort(key=lambda u: u['born'], reverse=True)

for user in users:
    print(user['first_name'], user['last_name'], user['born'])
```

Each user is a dictionary. The lambda returns the value of the `born` key, and  
`reverse=True` puts the youngest users first.  

```
$ ./sort_dicts.py
Lucia Smith 2002
Jane Doe 1996
Patrick Dempsey 1994
John Doe 1987
Robert Brown 1977
```

## Sort a dictionary by its keys or values

A dictionary itself has no `sort` method, but we can sort its items and build a  
new dictionary from them. Since Python 3.7, dictionaries remember the order in  
which their items were inserted.  

```python
stock = {'pears': 12, 'apples': 30, 'plums': 5, 'figs': 18}

by_name = dict(sorted(stock.items()))
print(by_name)

by_count = dict(sorted(stock.items(), key=lambda item: item[1]))
print(by_count)

top = sorted(stock, key=stock.get, reverse=True)
print(top)
```

The `items` method returns `(key, value)` pairs.  

```python
by_name = dict(sorted(stock.items()))
```

Pairs are tuples, so they are sorted by their first element, the key.  

```python
by_count = dict(sorted(stock.items(), key=lambda item: item[1]))
```

Here the lambda returns the second element of the pair, the value.  

```python
top = sorted(stock, key=stock.get, reverse=True)
```

If we only need the keys, we can sort the dictionary directly and use its `get`  
method as the key; it returns the value for each key.  

```
$ ./sort_dict_items.py
{'apples': 30, 'figs': 18, 'pears': 12, 'plums': 5}
{'plums': 5, 'pears': 12, 'figs': 18, 'apples': 30}
['apples', 'figs', 'pears', 'plums']
```

## Sort by a custom order

Sometimes the natural order of the values is not the one we want. School grades  
such as A+, A, or A- are a good example.  

```python
order = 'A+ A A- B+ B B- C+ C C- D+ D'
grades = {grade: idx for idx, grade in enumerate(order.split())}

students = [('Anna', 'A+'), ('Jozef', 'B'), ('Rebecca', 'B-'), ('Michael', 'D+'),
            ('Zoltan', 'A-'), ('Jan', 'A'), ('Michelle', 'C-'), ('Sofia', 'C+')]

print(grades)

print(sorted(students, key=lambda s: s[1]))

students.sort(key=lambda s: grades[s[1]])
print(students)
```

We write the grades in the order we want, from best to worst, and build a  
dictionary which maps each grade to its position.  

```python
grades = {grade: idx for idx, grade in enumerate(order.split())}
```

The `enumerate` function gives us the position of each grade: A+ gets 0, A gets  
1, and so on.  

```python
print(sorted(students, key=lambda s: s[1]))
```

First, to see the problem, we sort by the grade text. The `+` character has a  
smaller code than `-`, but a string that ends earlier comes first, so `A` ends  
up ahead of `A+`.  

```python
students.sort(key=lambda s: grades[s[1]])
```

The key looks up the position of each student's grade in the dictionary.  

```
$ ./sort_grades.py
{'A+': 0, 'A': 1, 'A-': 2, 'B+': 3, 'B': 4, 'B-': 5, 'C+': 6, 'C': 7, 'C-': 8, 'D+': 9, 'D': 10}
[('Jan', 'A'), ('Anna', 'A+'), ('Zoltan', 'A-'), ('Jozef', 'B'), ('Rebecca', 'B-'), ('Sofia', 'C+'), ('Michelle', 'C-'), ('Michael', 'D+')]
[('Anna', 'A+'), ('Jan', 'A'), ('Zoltan', 'A-'), ('Jozef', 'B'), ('Rebecca', 'B-'), ('Sofia', 'C+'), ('Michelle', 'C-'), ('Michael', 'D+')]
```

This technique works for any custom order: days of the week, T-shirt sizes (S,  
M, L, XL), priorities (low, medium, high), and so on.  

## Stable sort

A sort is *stable* if elements with equal keys keep their original order.  
Python's sorting is always stable. This is a small detail with big consequences,  
as we will see in the next sections.  

```python
orders = [('Peter', 3), ('Anna', 1), ('Tom', 3), ('Eva', 2), ('Mark', 1)]

orders.sort(key=lambda o: o[1])

for name, priority in orders:
    print(priority, name)
```

We have orders with priorities. Anna and Mark both have priority 1; Peter and  
Tom both have priority 3.  

```
$ ./stable.py
1 Anna
1 Mark
2 Eva
3 Peter
3 Tom
```

Anna came before Mark in the original list, and she still comes before him. The  
same holds for Peter and Tom. An unstable sort could swap them.  

Python uses an algorithm called *timsort*, created by Tim Peters in 2002 for  
Python. It is a hybrid of merge sort and insertion sort, and it is stable. Some  
other well-known algorithms, such as quick sort and heap sort, are not stable.  

## Sort a list by last name

Stability allows a neat trick: sorting by two keys using two sorts. We sort  
names by last name, and people with the same last name by first name.  

```python
names = ['John Doe', 'Jane Doe', 'Robert Brown', 'Robert Novak',
         'Lucia Smith', 'Patrick Dempsey', 'George Marshall', 'Alan Brooke',
         'Harold Andras', 'Albert Doe']

names.sort()
names.sort(key=lambda name: name.split()[-1])

for name in names:
    print(name)
```

The order of the two sorts matters: we sort by the *secondary* key first.  

```python
names.sort()
```

The first sort orders the names by the whole string, which starts with the first  
name.  

```python
names.sort(key=lambda name: name.split()[-1])
```

The second sort orders the names by the last word, the last name. The index -1  
means the last element of the list. Because the sort is stable, the three Does  
keep the order from the first sort.  

```
$ ./sort_by_lastname.py
Harold Andras
Alan Brooke
Robert Brown
Patrick Dempsey
Albert Doe
Jane Doe
John Doe
George Marshall
Robert Novak
Lucia Smith
```

The same result can be achieved with a single sort and a tuple key, which is  
often easier to read:  

```python
names.sort(key=lambda name: (name.split()[-1], name.split()[0]))
```

Tuples are compared element by element, so the last name decides first and the  
first name breaks the ties.  

## Sort by multiple criteria

The tuple key works with any number of criteria. In the following example, we  
sort students by grade, and students with the same grade by age.  

```python
from dataclasses import dataclass


@dataclass
class Student:
    id: int
    name: str
    grade: str
    age: int


students = [
    Student(1, 'Patrick', 'A', 21),
    Student(2, 'Lucia', 'B', 19),
    Student(3, 'Robert', 'C', 19),
    Student(4, 'Monika', 'A', 22),
    Student(5, 'Thomas', 'D', 20),
    Student(6, 'Petra', 'B', 18),
    Student(7, 'Sofia', 'A', 18),
    Student(8, 'Harold', 'E', 22),
    Student(9, 'Arnold', 'B', 23),
]

students.sort(key=lambda s: (s.grade, s.age))

for student in students:
    print(student)
```

The lambda returns a tuple of two attributes: grade first, age second. Both are  
sorted in ascending order.  

```
$ ./multiple_sort.py
Student(id=7, name='Sofia', grade='A', age=18)
Student(id=1, name='Patrick', grade='A', age=21)
Student(id=4, name='Monika', grade='A', age=22)
Student(id=6, name='Petra', grade='B', age=18)
Student(id=2, name='Lucia', grade='B', age=19)
Student(id=9, name='Arnold', grade='B', age=23)
Student(id=3, name='Robert', grade='C', age=19)
Student(id=5, name='Thomas', grade='D', age=20)
Student(id=8, name='Harold', grade='E', age=22)
```

### Mixing ascending and descending order

What if we want grades in ascending order but ages in descending order? The  
`reverse` parameter applies to the whole sort, so it cannot help here.  

For numbers, there is a simple trick: negate the value.  

```python
students.sort(key=lambda s: (s.grade, -s.age))
```

Sorting `-22, -21, -18` in ascending order gives the ages 22, 21, 18, which is  
descending order.  

```
$ ./multi_sort_neg.py
Student(id=4, name='Monika', grade='A', age=22)
Student(id=1, name='Patrick', grade='A', age=21)
Student(id=7, name='Sofia', grade='A', age=18)
Student(id=9, name='Arnold', grade='B', age=23)
Student(id=2, name='Lucia', grade='B', age=19)
Student(id=6, name='Petra', grade='B', age=18)
Student(id=3, name='Robert', grade='C', age=19)
Student(id=5, name='Thomas', grade='D', age=20)
Student(id=8, name='Harold', grade='E', age=22)
```

Strings cannot be negated. For them, we use the stable-sort trick from the  
previous section: we sort several times, starting with the least important  
criterion.  

```python
from dataclasses import dataclass
from operator import attrgetter


@dataclass
class Student:
    id: int
    name: str
    grade: str
    age: int


def multi_sort(data, specs):
    for attr, reverse in reversed(specs):
        data.sort(key=attrgetter(attr), reverse=reverse)
    return data


students = [
    Student(1, 'Patrick', 'A', 21),
    Student(2, 'Lucia', 'B', 19),
    Student(3, 'Robert', 'C', 19),
    Student(4, 'Monika', 'A', 22),
    Student(5, 'Thomas', 'D', 20),
    Student(6, 'Petra', 'B', 18),
    Student(7, 'Sofia', 'A', 18),
    Student(8, 'Harold', 'E', 22),
    Student(9, 'Arnold', 'B', 23),
]

multi_sort(students, [('grade', True), ('name', False)])

for student in students:
    print(student)
```

We sort the students by grade in descending order, and students with the same  
grade by name in ascending order.  

```python
def multi_sort(data, specs):
    for attr, reverse in reversed(specs):
        data.sort(key=attrgetter(attr), reverse=reverse)
    return data
```

Each spec is a pair: the attribute name and the direction. We list the specs  
from the most important to the least important, and the function walks through  
them backwards, so that the most important sort is done last. The `attrgetter`  
function is explained in a later section; `attrgetter('name')` works like  
`lambda s: s.name`.  

```
$ ./multi_sort_twice.py
Student(id=8, name='Harold', grade='E', age=22)
Student(id=5, name='Thomas', grade='D', age=20)
Student(id=3, name='Robert', grade='C', age=19)
Student(id=9, name='Arnold', grade='B', age=23)
Student(id=2, name='Lucia', grade='B', age=19)
Student(id=6, name='Petra', grade='B', age=18)
Student(id=4, name='Monika', grade='A', age=22)
Student(id=1, name='Patrick', grade='A', age=21)
Student(id=7, name='Sofia', grade='A', age=18)
```

## Sort a list of dataclasses

Objects of our own classes are sorted the same way: the key picks an attribute.  

```python
from dataclasses import dataclass


@dataclass
class City:
    id: int
    name: str
    population: int


cities = [
    City(1, 'Bratislava', 432000),
    City(2, 'Budapest', 1759000),
    City(3, 'Prague', 1280000),
    City(4, 'Warsaw', 1748000),
    City(5, 'Los Angeles', 3971000),
    City(6, 'Edinburgh', 464000),
    City(7, 'Berlin', 3671000),
]

cities.sort(key=lambda c: c.population)

for city in cities:
    print(city)
```

We sort the cities from the smallest to the largest population.  

```
$ ./sort_dataclasses.py
City(id=1, name='Bratislava', population=432000)
City(id=6, name='Edinburgh', population=464000)
City(id=3, name='Prague', population=1280000)
City(id=4, name='Warsaw', population=1748000)
City(id=2, name='Budapest', population=1759000)
City(id=7, name='Berlin', population=3671000)
City(id=5, name='Los Angeles', population=3971000)
```

## The itemgetter and attrgetter functions

Lambdas like `lambda e: e[1]` and `lambda c: c.name` are so common that the  
`operator` module provides ready-made replacements:  

| Lambda               | Equivalent              |
|----------------------|-------------------------|
| `lambda e: e[2]`     | `itemgetter(2)`         |
| `lambda e: e['age']` | `itemgetter('age')`     |
| `lambda c: c.name`   | `attrgetter('name')`    |

They are slightly faster and, once you get used to them, easy to read. In the  
next example, we use them with namedtuples, which support both attribute access  
and indexing.  

```python
from typing import NamedTuple
from operator import itemgetter, attrgetter


class City(NamedTuple):
    id: int
    name: str
    population: int


cities = [
    City(1, 'Bratislava', 432000),
    City(2, 'Budapest', 1759000),
    City(3, 'Prague', 1280000),
    City(4, 'Warsaw', 1748000),
    City(5, 'Los Angeles', 3971000),
    City(6, 'Edinburgh', 464000),
    City(7, 'Berlin', 3671000),
]

for city in sorted(cities, key=attrgetter('name')):
    print(city)

print('---------------------')

for city in sorted(cities, key=itemgetter(2), reverse=True):
    print(city)
```

First we sort the cities by name. Then we sort them by the element at index 2,  
the population, in descending order.  

```
$ ./getters.py
City(id=7, name='Berlin', population=3671000)
City(id=1, name='Bratislava', population=432000)
City(id=2, name='Budapest', population=1759000)
City(id=6, name='Edinburgh', population=464000)
City(id=5, name='Los Angeles', population=3971000)
City(id=3, name='Prague', population=1280000)
City(id=4, name='Warsaw', population=1748000)
---------------------
City(id=5, name='Los Angeles', population=3971000)
City(id=7, name='Berlin', population=3671000)
City(id=2, name='Budapest', population=1759000)
City(id=4, name='Warsaw', population=1748000)
City(id=3, name='Prague', population=1280000)
City(id=6, name='Edinburgh', population=464000)
City(id=1, name='Bratislava', population=432000)
```

Both getters also accept several arguments: `attrgetter('grade', 'age')` returns  
a tuple, so it can replace `lambda s: (s.grade, s.age)`.  

## Sorting mixed types

Python refuses to compare values that have no natural order, such as a number  
and a string.  

```python
vals = [3, 'apple', 1]

try:
    vals.sort()
except TypeError as e:
    print('Error:', e)

print(sorted(vals, key=str))
```

The sort raises a `TypeError`. If we really need to sort such a list, we can  
convert all values to strings for the comparison.  

```
$ ./mixed_types.py
Error: '<' not supported between instances of 'str' and 'int'
[1, 3, 'apple']
```

## Sorting with missing values

A related problem is `None`, which often stands for a missing value. It cannot  
be compared with numbers either.  

```python
scores = [72, None, 95, 61, None, 88]

result = sorted(scores, key=lambda x: (x is None, x))
print(result)
```

The key returns a tuple. For numbers, `x is None` is `False`; for `None`, it is  
`True`. Since `False` is less than `True`, all the numbers come first, sorted  
among themselves, and all the `None` values go to the end. The second element of  
the tuple is never compared between a number and `None`, because the first  
elements already differ.  

```
$ ./sort_with_none.py
[61, 72, 88, 95, None, None]
```

## Smallest, largest, and top N

We do not always need the whole sorted list. For the smallest or largest value  
there are `min` and `max`; for the top few values there is the `heapq` module.  

```python
import heapq

scores = [72, 95, 61, 88, 79, 99, 54, 83]

print(sorted(scores, reverse=True)[:3])
print(heapq.nlargest(3, scores))
print(heapq.nsmallest(3, scores))

print(min(scores), max(scores))

words = ['forest', 'wood', 'sky', 'cloud', 'if']
print(max(words, key=len))
```

Slicing a sorted list is fine for small data. `nlargest` and `nsmallest` give  
the same result without sorting the whole list, which matters for large data.  
The `min` and `max` functions accept a `key` too.  

```
$ ./top_n.py
[99, 95, 88]
[99, 95, 88]
[54, 61, 72]
54 99
forest
```

## Sort localized strings

Every language has its own alphabet and its own rules. In Slovak, for instance,  
*č* comes right after *c*, and *ch* is a single letter which comes after *h*.  
Python's default sort knows nothing about this; it compares character codes,  
which puts all accented letters at the end.  

For language-aware sorting, we use `locale.strxfrm` as the key.  

```python
import locale

sk_words = ['zem', 'čučoriedka', 'drevo', 'hrozno', 'hora', 'džem', 'element',
            'štebot', 'cesta', 'černice', 'ďateľ', 'rum', 'železo', 'prameň', 'sob',
            'chobot', 'chmel', 'cmar', 'džús', 'dzekať']

print(sorted(sk_words))

locale.setlocale(locale.LC_COLLATE, ('sk_SK', 'UTF-8'))
print(sorted(sk_words, key=locale.strxfrm))
```

The `setlocale` function switches the collation (sorting) rules to Slovak. The  
`strxfrm` function transforms each string into a form that sorts correctly under  
these rules.  

```
$ ./locale_sort.py
['cesta', 'chmel', 'chobot', 'cmar', 'drevo', 'dzekať', 'džem', 'džús', 'element', 'hora', 'hrozno', 'prameň', 'rum', 'sob', 'zem', 'černice', 'čučoriedka', 'ďateľ', 'štebot', 'železo']
['cesta', 'cmar', 'černice', 'čučoriedka', 'ďateľ', 'drevo', 'dzekať', 'džem', 'džús', 'element', 'hora', 'hrozno', 'chmel', 'chobot', 'prameň', 'rum', 'sob', 'štebot', 'zem', 'železo']
```

In the first list, *černice* and *železo* are at the end. In the second one,  
they are in their proper places, and *chmel* and *chobot* follow *hrozno*.  

> **Note:** the locale must be installed on your system, otherwise `setlocale`  
> raises `locale.Error: unsupported locale setting`. On Debian or Ubuntu, you  
> can add it with `sudo locale-gen sk_SK.UTF-8`. The same approach works for  
> other languages, for example `ru_RU` for Russian.  

## Sorting poker cards

Finally, let us put several techniques together. We create a deck of cards,  
shuffle it, and sort it by suit and rank.  

```python
import random
from itertools import groupby

RANKS = ['2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K', 'A']
SUITS = ['♠', '♥', '♦', '♣']


def create_deck():
    return [rank + suit for suit in SUITS for rank in RANKS]


def by_rank(card):
    return RANKS.index(card[:-1])


def by_suit(card):
    return SUITS.index(card[-1])


deck = create_deck()
random.shuffle(deck)
print(deck[:8])

deck.sort(key=by_rank)
deck.sort(key=by_suit)

for suit, cards in groupby(deck, key=lambda c: c[-1]):
    print(suit, ' '.join(cards))
```

Card ranks have a custom order (J, Q, K, A come after 10), so we use the  
technique from the grades example: the position in the `RANKS` list is the key.  

```python
def by_rank(card):
    return RANKS.index(card[:-1])
```

A card is a string such as `'10♥'`. The last character is the suit and the rest  
is the rank, so `card[:-1]` gives us the rank.  

```python
deck.sort(key=by_rank)
deck.sort(key=by_suit)
```

We sort twice, the less important key first. Thanks to stability, the cards of  
each suit stay ordered by rank.  

```python
for suit, cards in groupby(deck, key=lambda c: c[-1]):
    print(suit, ' '.join(cards))
```

The `groupby` function from the `itertools` module groups consecutive cards with  
the same suit, so we can print each suit on its own line. Note that `groupby`  
only groups neighbouring elements; that is why the data must be sorted first.  

```
$ ./poker.py
['9♥', '2♣', '2♥', '7♦', '5♠', '6♣', 'Q♦', '8♥']
♠ 2♠ 3♠ 4♠ 5♠ 6♠ 7♠ 8♠ 9♠ 10♠ J♠ Q♠ K♠ A♠
♥ 2♥ 3♥ 4♥ 5♥ 6♥ 7♥ 8♥ 9♥ 10♥ J♥ Q♥ K♥ A♥
♦ 2♦ 3♦ 4♦ 5♦ 6♦ 7♦ 8♦ 9♦ 10♦ J♦ Q♦ K♦ A♦
♣ 2♣ 3♣ 4♣ 5♣ 6♣ 7♣ 8♣ 9♣ 10♣ J♣ Q♣ K♣ A♣
```

The first line differs on each run because the deck is shuffled.  

## Summary

| Task                               | Code                                          |
|------------------------------------|-----------------------------------------------|
| Sort a list in place               | `data.sort()`                                 |
| Get a new sorted list              | `sorted(data)`                                |
| Descending order                   | `sorted(data, reverse=True)`                  |
| Case-insensitive                   | `sorted(words, key=str.lower)`                |
| By length                          | `sorted(words, key=len)`                      |
| Numbers stored as strings          | `sorted(vals, key=int)`                       |
| By tuple element                   | `sorted(data, key=itemgetter(1))`             |
| By dictionary value                | `sorted(users, key=itemgetter('age'))`        |
| By object attribute                | `sorted(objs, key=attrgetter('name'))`        |
| By several keys                    | `sorted(data, key=lambda e: (e.a, e.b))`      |
| Dictionary by values               | `dict(sorted(d.items(), key=itemgetter(1)))`  |
| Custom order                       | `sorted(data, key=order.index)`               |
| Top N values                       | `heapq.nlargest(n, data)`                     |
| Language-aware                     | `sorted(words, key=locale.strxfrm)`           |

In this article we have sorted lists, tuples, strings, dictionaries, and objects  
in Python. We have learned how the `key` parameter works, why stable sorting  
matters, and how to deal with tricky data such as numbers in strings, dates,  
mixed types, and missing values.
