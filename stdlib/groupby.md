# The itertools.groupby function

In this article we learn how to group data with the `groupby` function from the  
`itertools` module. We start with a simple string, learn the one rule that  
causes most beginner mistakes, and then group numbers, words, dictionaries, and  
objects in practical examples.  

## What is grouping

Grouping means putting together elements that have something in common. We do it  
all the time: a shopping list is grouped by department, a class register by  
grade, and a bank statement by month.  

The `groupby` function walks through a sequence and collects neighbouring  
elements that share the same *key*. The key is the property we group by: the  
element itself, its length, its first letter, a field of a record, and so on.  

The `itertools` module is part of the standard library; there is nothing to  
install. We import the function like this:  

```python
from itertools import groupby
```

## Our first groupby

Let us start with the simplest possible example: a string of letters.  

```python
from itertools import groupby

for key, group in groupby('aaabbc'):
    print(key, list(group))
```

The `groupby` function gives us pairs: a key and a group. We unpack them in the  
`for` statement into two variables, `key` and `group`.  

```
$ ./first.py
a ['a', 'a', 'a']
b ['b', 'b']
c ['c']
```

Without a key function, each element is its own key. The three `a` letters form  
the first group, the two `b` letters the second one, and the single `c` the  
third one.  

## What groupby returns

Why did we write `list(group)` and not just `group`? Let us print the raw  
values.  

```python
from itertools import groupby

result = groupby('aaabbc')
print(result)

for key, group in result:
    print(key, group)
```

We print the result of `groupby` and each pair without any conversion.  

```
$ ./raw.py
<itertools.groupby object at 0x7f114ce199c0>
a <itertools._grouper object at 0x7f114ce5c070>
b <itertools._grouper object at 0x7f114ce5c0a0>
c <itertools._grouper object at 0x7f114ce5c070>
```

Neither the result nor the groups are lists. They are *iterators*: objects that  
produce their elements one by one, only when we ask for them. This saves memory  
with large data, but it means we cannot see the elements directly. The `list`  
function asks the iterator for all its elements and puts them into a list.  

> **Note:** the numbers such as `0x7f114ce199c0` are memory addresses. They are  
> different on every run.  

## Only neighbours are grouped

This is the most important rule of `groupby`: it groups only elements that stand  
next to each other. Look at what happens with this string.  

```python
from itertools import groupby

for key, group in groupby('aabbaa'):
    print(key, list(group))
```

The string has `a` letters at the beginning and at the end.  

```
$ ./consecutive.py
a ['a', 'a']
b ['b', 'b']
a ['a', 'a']
```

We get the key `a` twice. When `groupby` reaches the first `b`, the group of `a`  
letters is closed. When it reaches the next `a`, a new group begins; the  
function does not remember that it has already seen this key.  

If we want all equal elements in one group, we must sort the data first. Sorting  
puts equal elements next to each other.  

```python
from itertools import groupby

text = 'aabbaa'

for key, group in groupby(sorted(text)):
    print(key, list(group))
```

The `sorted` function returns a sorted list of the letters:  
`['a', 'a', 'a', 'a', 'b', 'b']`.  

```
$ ./sorted_first.py
a ['a', 'a', 'a', 'a']
b ['b', 'b']
```

Now each letter forms exactly one group.  

So which behaviour is right? It depends on the task. When we want to know which  
categories exist and what belongs to each, we sort first. When the order of the  
data matters, for example a sequence of results over time, we use `groupby` on  
the unsorted data. We see examples of both in this article.  

## Counting the elements of a group

A group is an iterator, so it has no length; `len(group)` would fail. We convert  
it to a list first, and then count.  

```python
from itertools import groupby

data = 'aaabbcccca'

encoded = [(key, len(list(group))) for key, group in groupby(data)]
print(encoded)

short = ''.join(f'{key}{count}' for key, count in encoded)
print(short)
```

The program counts how many times each letter is repeated in a row. This simple  
form of data compression is called *run-length encoding*.  

```python
encoded = [(key, len(list(group))) for key, group in groupby(data)]
```

The list comprehension creates a tuple for each group: the letter and the length  
of the group.  

```
$ ./rle.py
[('a', 3), ('b', 2), ('c', 4), ('a', 1)]
a3b2c4a1
```

Here we did not sort the data. The order matters: the last `a` is a separate run  
and must stay at the end.  

## Finding the longest streak

The same idea helps us find the longest series of equal values. The string holds  
the results of a team: `W` for a win, `L` for a loss.  

```python
from itertools import groupby

results = 'WWLWWWWLLWWW'

longest = 0

for key, group in groupby(results):
    count = len(list(group))
    print(key, count)

    if key == 'W' and count > longest:
        longest = count

print('Longest winning streak:', longest)
```

Each group is one streak of wins or losses. We remember the length of the  
longest streak of wins.  

```
$ ./streak.py
W 2
L 1
W 4
L 2
W 3
Longest winning streak: 4
```

The team won four games in a row in its best period.  

## The key function

So far, each element was its own key. With the `key` parameter, we tell  
`groupby` what to group by. The key is a function; `groupby` calls it for every  
element and groups the elements for which it returns the same value.  

```python
from itertools import groupby

numbers = [2, 4, 6, 1, 3, 8, 10, 5]

for key, group in groupby(numbers, key=lambda n: n % 2 == 0):
    print(key, list(group))
```

The lambda returns `True` for even numbers and `False` for odd ones.  

```
$ ./even_odd.py
True [2, 4, 6]
False [1, 3]
True [8, 10]
False [5]
```

The keys are the values the function returned, `True` and `False`. Because we  
did not sort the list, we get runs of even and odd numbers in their original  
order.  

To get just two groups, we sort the list by the same key first.  

```python
from itertools import groupby


def is_even(n):
    return n % 2 == 0


numbers = [2, 4, 6, 1, 3, 8, 10, 5]
numbers.sort(key=is_even)
print(numbers)

for key, group in groupby(numbers, key=is_even):
    label = 'even' if key else 'odd'
    print(label, list(group))
```

This time we define the key as a regular function, `is_even`, and use it twice:  
for sorting and for grouping.  

```
$ ./even_odd_sorted.py
[1, 3, 5, 2, 4, 6, 8, 10]
odd [1, 3, 5]
even [2, 4, 6, 8, 10]
```

`False` is smaller than `True`, so the odd numbers come first.  

> **Tip:** always sort by the *same* key you group by. If you sort by one key  
> and group by another, the groups will be split again.  

## Grouping words

Built-in functions work as keys too. With `len`, we group words by their length.  

```python
from itertools import groupby

words = ['sky', 'forest', 'cup', 'wood', 'cloud', 'tea', 'rock', 'river']

words.sort(key=len)

for length, group in groupby(words, key=len):
    print(length, list(group))
```

We sort the words by length, then group them by length.  

```
$ ./by_length.py
3 ['sky', 'cup', 'tea']
4 ['wood', 'rock']
5 ['cloud', 'river']
6 ['forest']
```

The next program builds a simple index of words by their first letter, like the  
index at the end of a book.  

```python
from itertools import groupby

words = ['banana', 'apple', 'cherry', 'avocado', 'blueberry', 'apricot']

words.sort()

for letter, group in groupby(words, key=lambda w: w[0]):
    print(letter.upper(), ', '.join(group))
```

The key is the first character of a word, `w[0]`. Here an ordinary alphabetical  
sort is enough: words with the same first letter end up next to each other.  

```python
print(letter.upper(), ', '.join(group))
```

The `join` method accepts any iterable, so we can pass the group to it directly,  
without converting it to a list.  

```
$ ./first_letter.py
A apple, apricot, avocado
B banana, blueberry
C cherry
```

## Grouping tuples

Data often comes as a list of tuples. Each tuple in our shopping list contains a  
category and an item.  

```python
from itertools import groupby

shopping_list = [
    ('fruits', 'apple'),
    ('dairy', 'milk'),
    ('vegetables', 'carrot'),
    ('fruits', 'banana'),
    ('dairy', 'cheese'),
    ('vegetables', 'spinach'),
    ('fruits', 'orange'),
]

shopping_list.sort()

for category, items in groupby(shopping_list, key=lambda item: item[0]):
    print(category)

    for _, name in items:
        print('  -', name)
```

We group the items by category, the first element of each tuple.  

```python
shopping_list.sort()
```

Tuples are sorted by their first element, then by the second one. So the list is  
sorted by category, and within each category by the item name.  

```python
for _, name in items:
    print('  -', name)
```

Each group contains whole tuples. In the inner loop we unpack them; the category  
is already printed, so we ignore it with the `_` variable.  

```
$ ./shopping.py
dairy
  - cheese
  - milk
fruits
  - apple
  - banana
  - orange
vegetables
  - carrot
  - spinach
```

## Grouping dictionaries

Records are often stored as dictionaries. The key function picks the value we  
group by.  

```python
from itertools import groupby

users = [
    {'name': 'John Doe', 'occupation': 'gardener'},
    {'name': 'Roger Roe', 'occupation': 'driver'},
    {'name': 'Adam Novak', 'occupation': 'teacher'},
    {'name': 'Paul Novak', 'occupation': 'programmer'},
    {'name': 'Roman Meszaros', 'occupation': 'programmer'},
    {'name': 'Tomas Bruzik', 'occupation': 'driver'},
]

users.sort(key=lambda u: u['occupation'])

for occupation, group in groupby(users, key=lambda u: u['occupation']):
    names = [u['name'] for u in group]
    print(f'{occupation}: {names}')
```

Dictionaries cannot be compared with each other, so a list of dictionaries  
cannot be sorted without a key. We sort and group by the `occupation` value.  

```
$ ./users.py
driver: ['Roger Roe', 'Tomas Bruzik']
gardener: ['John Doe']
programmer: ['Paul Novak', 'Roman Meszaros']
teacher: ['Adam Novak']
```

Writing the same lambda twice is a little clumsy. The `itemgetter` function from  
the `operator` module creates such a key function for us, and we can store it in  
a variable.  

```python
from itertools import groupby
from operator import itemgetter

users = [
    {'name': 'John Doe', 'occupation': 'gardener'},
    {'name': 'Roger Roe', 'occupation': 'driver'},
    {'name': 'Adam Novak', 'occupation': 'teacher'},
    {'name': 'Paul Novak', 'occupation': 'programmer'},
    {'name': 'Roman Meszaros', 'occupation': 'programmer'},
    {'name': 'Tomas Bruzik', 'occupation': 'driver'},
]

by_occupation = itemgetter('occupation')

users.sort(key=by_occupation)

for occupation, group in groupby(users, key=by_occupation):
    print(occupation, len(list(group)))
```

`itemgetter('occupation')` works like `lambda u: u['occupation']`. This time we  
count the users in each occupation.  

```
$ ./users_itemgetter.py
driver 2
gardener 1
programmer 2
teacher 1
```

## Grouping objects

Objects are grouped the same way; the key function returns an attribute. In the  
following example, we group products and compute a summary for each category.  

```python
from dataclasses import dataclass
from itertools import groupby


@dataclass
class Product:
    name: str
    category: str
    price: float


products = [
    Product('pen', 'office', 1.5),
    Product('apple', 'food', 0.5),
    Product('stapler', 'office', 7.9),
    Product('bread', 'food', 2.2),
    Product('lamp', 'home', 25.0),
    Product('cheese', 'food', 4.3),
    Product('pillow', 'home', 12.5),
]

products.sort(key=lambda p: p.category)

for category, group in groupby(products, key=lambda p: p.category):
    items = list(group)
    total = sum(p.price for p in items)
    names = ', '.join(p.name for p in items)

    print(f'{category:7} {len(items)} items  {total:6.2f}  ({names})')
```

For each category, we print the number of products, their total price, and their  
names.  

```python
items = list(group)
```

We need the products of a group three times: to count them, to sum their prices,  
and to list their names. A group can be read only once, so we store it in a list  
first. The next section explains why.  

```
$ ./products.py
food    3 items    7.00  (apple, bread, cheese)
home    2 items   37.50  (lamp, pillow)
office  2 items    9.40  (pen, stapler)
```

## A group can be read only once

Like every iterator, a group can be read only once. After that, it is empty.  

```python
from itertools import groupby

for key, group in groupby('aaabb'):
    print(key, list(group))
    print(key, list(group))
```

We try to print each group twice.  

```
$ ./consumed.py
a ['a', 'a', 'a']
a []
b ['b', 'b']
b []
```

The second `list(group)` returns an empty list; the first one took all the  
elements.  

There is a second, more surprising trap. When `groupby` moves to the next group,  
the previous group becomes empty too, even if we never read it.  

```python
from itertools import groupby

groups = []

for key, group in groupby('aaabb'):
    groups.append(group)

for group in groups:
    print(list(group))
```

We save the groups in a list and try to read them after the loop.  

```
$ ./consumed2.py
[]
[]
```

Both groups are empty. The groups share the data with the `groupby` iterator;  
when it moves on, the old group can no longer be read.  

The solution for both problems is the same: convert each group to a list right  
away, inside the loop, and work with the list.  

```python
from itertools import groupby

for key, group in groupby('aaabb'):
    items = list(group)
    print(key, items, len(items))
```

A list can be read as many times as we need.  

```
$ ./consumed3.py
a ['a', 'a', 'a'] 3
b ['b', 'b'] 2
```

## Storing the groups in a dictionary

Often we want to keep the groups for later use. A dictionary comprehension  
stores them under their keys.  

```python
from itertools import groupby

words = ['sky', 'forest', 'cup', 'wood', 'cloud', 'tea', 'rock', 'river']
words.sort(key=len)

by_length = {length: list(group) for length, group in groupby(words, key=len)}

print(by_length)
print(by_length[4])
```

Each group is converted to a list immediately, so the dictionary holds real  
data, not empty iterators.  

```
$ ./to_dict.py
{3: ['sky', 'cup', 'tea'], 4: ['wood', 'rock'], 5: ['cloud', 'river'], 6: ['forest']}
['wood', 'rock']
```

Now we can look up any group by its key.  

## Practical examples

In this section, we apply `groupby` to a few everyday tasks.  

### Scores by grade

The key function can be any function we write. Here it converts a score to a  
grade.  

```python
from itertools import groupby

scores = [55, 92, 78, 61, 85, 99, 70, 43, 88, 67, 74, 95]


def grade(score):
    if score >= 90:
        return 'A'
    elif score >= 80:
        return 'B'
    elif score >= 70:
        return 'C'
    elif score >= 60:
        return 'D'
    return 'F'


scores.sort(reverse=True)

for letter, group in groupby(scores, key=grade):
    print(letter, list(group))
```

We do not have to sort by `grade` here. Sorting the scores from the highest to  
the lowest already puts equal grades next to each other.  

```
$ ./grades.py
A [99, 95, 92]
B [88, 85]
C [78, 74, 70]
D [67, 61]
F [55, 43]
```

### Sales by month

Data from files and databases often arrives already sorted, for example by date.  
Then we can group it right away.  

```python
from itertools import groupby

sales = [
    ('2026-01-05', 120),
    ('2026-01-19', 80),
    ('2026-01-28', 45),
    ('2026-02-02', 200),
    ('2026-02-14', 35),
    ('2026-03-01', 90),
    ('2026-03-11', 60),
    ('2026-03-30', 150),
]


def month(sale):
    return sale[0][:7]


for key, group in groupby(sales, key=month):
    total = sum(amount for _, amount in group)
    print(key, total)
```

Each sale has a date and an amount. The `month` function takes the first seven  
characters of the date, for instance `'2026-01'`.  

```
$ ./sales.py
2026-01 245
2026-02 235
2026-03 300
```

The sales are sorted by date, so all sales of one month are neighbours.  

### Frosty days in a row

The temperatures are measured at noon on twelve consecutive days. We want to  
find the periods of frost, when the temperature stayed below zero.  

```python
from itertools import groupby

temps = [3, 1, -2, -5, -1, 2, 4, -3, -4, -2, -1, 5]

for frosty, group in groupby(temps, key=lambda t: t < 0):
    days = list(group)

    if frosty:
        print(f'{len(days)} frosty days in a row: {days}')
```

The key is `True` for frosty days. Sorting would destroy the order of the days,  
so this is a task for unsorted data.  

```
$ ./temps.py
3 frosty days in a row: [-2, -5, -1]
4 frosty days in a row: [-3, -4, -2, -1]
```

## groupby or a dictionary

When the data is not sorted and we only want to collect the elements by key, a  
plain dictionary is often simpler. The `defaultdict` from the `collections`  
module creates an empty list for each new key automatically.  

```python
from collections import defaultdict

shopping_list = [
    ('fruits', 'apple'),
    ('dairy', 'milk'),
    ('vegetables', 'carrot'),
    ('fruits', 'banana'),
    ('dairy', 'cheese'),
]

groups = defaultdict(list)

for category, name in shopping_list:
    groups[category].append(name)

print(dict(groups))
```

The dictionary remembers every key it has seen, so the data does not have to be  
sorted.  

```
$ ./dict_alt.py
{'fruits': ['apple', 'banana'], 'dairy': ['milk', 'cheese'], 'vegetables': ['carrot']}
```

A simple rule helps us choose:  

- use `groupby` for runs of neighbouring elements, such as streaks, or when the  
  data is already sorted  
- use a dictionary when the data is unsorted and we just want to collect the  
  elements by key  

## Summary

| Task | Code |
|---|---|
| Group equal neighbours | `groupby(data)` |
| Group by a key | `groupby(data, key=func)` |
| All equal elements in one group | `groupby(sorted(data))` |
| Sort and group by the same key | `data.sort(key=f)`, then `groupby(data, key=f)` |
| See the elements of a group | `list(group)` |
| Count the elements of a group | `len(list(group))` |
| Group dictionaries by a field | `key=itemgetter('field')` |
| Group objects by an attribute | `key=lambda o: o.attr` |
| Keep the groups for later | `{k: list(g) for k, g in groupby(data)}` |
| Group unsorted data | `defaultdict(list)` |

In this article we have grouped strings, numbers, words, tuples, dictionaries,  
and objects with `itertools.groupby`. Remember the two rules: `groupby` joins  
only neighbouring elements, so sort the data first when you want one group per  
key; and each group can be read only once, so convert it to a list when you need  
it more than once.
