# Working with JSON in Python

In this lesson we learn how to read and write JSON data with Python. JSON is  
the most common format for exchanging data on the internet today. We go step  
by step. Each step has a small, complete program that you can run and change.

**What you will learn**

- what JSON is and what its rules are  
- how JSON data becomes Python data, and back  
- how to read a JSON file and work with nested data  
- how to change data and save it  
- how to handle Slovak characters and broken files  
- how to get data from web services with `requests`, and send data to them  
- how to use JSON to remember data between runs of your program

**What you should already know**

- lists and dictionaries, including a list of dictionaries  
- `for` loops and `if` statements  
- functions  
- `try` / `except`  
- reading files and the `with` statement

The `json` module comes with Python. For the internet part (Steps 10–15),  
we install the `requests` package.


## What is JSON?

**JSON** (JavaScript Object Notation) is a text format for storing and  
exchanging data. It was born in the JavaScript language, but today every  
programming language can read and write it.

Here is a small example:

```json
{
    "name": "Product 1",
    "price": 10.99,
    "quantity": 30,
    "available": true
}
```

If this looks familiar, you are right: it looks almost exactly like a Python  
dictionary. That is one reason JSON is so easy to use in Python.

JSON is everywhere:

- **web services (APIs)** send their answers as JSON: weather, exchange  
  rates, maps, social networks  
- many programs keep their **settings** in JSON files  
- **databases** like MongoDB store JSON-like documents  
- VS Code settings, Jupyter notebooks (`.ipynb`), and many other tools use JSON

Compared with XML from the previous lesson, JSON is shorter and simpler. XML  
needs an end tag for every value; JSON just writes the value.


## The building blocks of JSON

JSON has only six kinds of values.

| JSON | Example | Meaning |
|------|---------|---------|
| **object** | `{"name": "Anna", "age": 25}` | key-value pairs in curly braces |
| **array** | `[1, 2, 3]` | an ordered list of values in square brackets |
| **string** | `"hello"` | text, always in **double** quotes |
| **number** | `42`, `3.14`, `-7`, `1.5e3` | whole numbers and decimals |
| **boolean** | `true`, `false` | yes / no, written in **lowercase** |
| **null** | `null` | no value |

Objects and arrays can contain any values, including other objects and  
arrays. So data can be **nested** as deep as needed:

```json
{
    "city": "Bratislava",
    "population": 432000,
    "districts": ["Staré Mesto", "Ružinov", "Petržalka"],
    "mayor": {
        "name": "...",
        "since": 2022
    }
}
```

### Rules of correct JSON

JSON is strict. These things are **not allowed**, even though Python  
accepts some of them:

1. **Single quotes.** `'name'` is wrong; it must be `"name"`.  
2. **Keys that are not strings.** `{1: "one"}` is wrong; it must be `{"1": "one"}`.  
3. **A trailing comma** after the last item: `[1, 2, 3,]` is wrong.  
4. **Comments.** JSON has no comments at all.  
5. **Python spellings.** `True`, `False`, and `None` are wrong; JSON uses  
   `true`, `false`, and `null`.


## JSON and Python

When Python reads JSON, it turns each JSON value into a Python value.  
When it writes JSON, it does the opposite.

| JSON | Python |
|------|--------|
| object `{...}` | `dict` |
| array `[...]` | `list` |
| string `"..."` | `str` |
| whole number `42` | `int` |
| decimal number `3.14` | `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

Two more things to know when writing JSON from Python:

- a **tuple** is written as an array, so it comes back as a **list**  
- dictionary keys that are numbers are written as **strings**, so `{1: 'a'}`  
  comes back as `{'1': 'a'}`

The `json` module has four main functions. The ones ending with **s** work  
with **s**trings; the others work with files.

| Function | Does |
|----------|------|
| `json.load(file)` | reads JSON from a file → Python data |
| `json.loads(text)` | reads JSON from a string → Python data |
| `json.dump(data, file)` | writes Python data to a file as JSON |
| `json.dumps(data)` | turns Python data into a JSON string |


## Our data files

Save these two files into the `data` folder, and run all programs from the  
course folder.

**`data/products.json`** — the same products as in the XML lesson:

```json
[
    {"id": 1, "name": "Product 1", "price": 10.99, "quantity": 30},
    {"id": 2, "name": "Product 2", "price": 20.99, "quantity": 130},
    {"id": 4, "name": "Product 4", "price": 24.59, "quantity": 350},
    {"id": 5, "name": "Product 5", "price": 9.9, "quantity": 650},
    {"id": 6, "name": "Product 6", "price": 45, "quantity": 290}
]
```

The whole file is one array. Each item is an object for one product.

**`data/shop.json`** — a bookshop, with more deeply nested data:

```json
{
    "name": "Kníhkupectvo Pod Hradom",
    "founded": 2009,
    "open": true,
    "website": null,
    "address": {
        "street": "Panská 12",
        "city": "Bratislava",
        "zip": "811 01"
    },
    "opening_hours": {
        "mon-fri": "9:00-18:00",
        "sat": "9:00-12:00"
    },
    "books": [
        {
            "title": "Malý princ",
            "author": "Antoine de Saint-Exupéry",
            "price": 9.9,
            "tags": ["classic", "children"],
            "in_stock": true
        },
        {
            "title": "Python Crash Course",
            "author": "Eric Matthes",
            "price": 39.5,
            "tags": ["programming", "python"],
            "in_stock": true
        },
        {
            "title": "Rozprávky",
            "author": "Pavol Dobšinský",
            "price": 14.2,
            "tags": ["fairy tales", "classic", "slovak"],
            "in_stock": false
        }
    ]
}
```

> **Note:** Always save JSON files in the **UTF-8** encoding. Your editor  
> (VS Code, PyCharm) does this by default.


## Step 1: Read a JSON file

```python
import json

with open('data/products.json', encoding='utf-8') as f:
    products = json.load(f)

print(type(products))
print(len(products))
print(products[0])
print(type(products[0]))
```

```
$ python load.py
<class 'list'>
5
{'id': 1, 'name': 'Product 1', 'price': 10.99, 'quantity': 30}
<class 'dict'>
```

Let us go through it.

```python
with open('data/products.json', encoding='utf-8') as f:
```

We open the file as usual. We always say `encoding='utf-8'`. Without it,  
Windows may use a different encoding, and Slovak letters like `č` or `ž`  
would be read wrongly.

```python
    products = json.load(f)
```

`json.load` reads the whole file and turns it into Python data. The file  
contains an array, so we get a **list**. Each item is an object, so each  
item is a **dictionary**.

That is it. From now on, there is nothing special about the data: it is a  
normal list of dictionaries, and we use everything we already know.


## Step 2: Work with the data

```python
import json

with open('data/products.json', encoding='utf-8') as f:
    products = json.load(f)

total = 0

for product in products:

    value = product['price'] * product['quantity']
    total += value

    print(f"{product['name']:<10} {product['price']:>7.2f} x {product['quantity']:>4} = {value:>9.2f}")

print(f'{"Total":<27} {total:>9.2f}')
```

```
$ python stock_value.py
Product 1    10.99 x   30 =    329.70
Product 2    20.99 x  130 =   2728.70
Product 4    24.59 x  350 =   8606.50
Product 5     9.90 x  650 =   6435.00
Product 6    45.00 x  290 =  13050.00
Total                        31149.90
```

This is the same report as in the XML lesson. But notice what is  
**missing**: there is no `float()` and no `int()`. In XML, every value was  
text. In JSON, numbers are numbers, so `product['price']` is already a  
`float` and we can compute with it right away.

Filtering and sorting also work exactly like with any list:

```python
cheap = [p['name'] for p in products if p['price'] < 20]
print(cheap)                                   # ['Product 1', 'Product 5']

biggest = max(products, key=lambda p: p['quantity'])
print(biggest['name'])                         # Product 5
```

**Try it:** Print the average price of all products, rounded to two  
decimal places.


## Step 3: Nested data

Real JSON data is usually nested: objects inside objects, arrays inside  
objects. Let us explore `shop.json`.

```python
import json

with open('data/shop.json', encoding='utf-8') as f:
    shop = json.load(f)

print(shop['name'])
print(shop['address']['city'])
print(shop['opening_hours']['sat'])

print(shop['books'][0]['title'])
print(shop['books'][0]['tags'][1])

print(shop['open'])
print(shop['website'])
```

```
$ python nested.py
Kníhkupectvo Pod Hradom
Bratislava
9:00-12:00
Malý princ
children
True
None
```

To get to a value deep inside, we go **step by step**, one key or index at  
a time. Let us read `shop['books'][0]['tags'][1]` slowly:

| Expression | Type | Value |
|------------|------|-------|
| `shop` | dict | the whole shop |
| `shop['books']` | list | all three books |
| `shop['books'][0]` | dict | the first book |
| `shop['books'][0]['tags']` | list | `['classic', 'children']` |
| `shop['books'][0]['tags'][1]` | str | `'children'` |

The rule is simple: for a **dict**, use a key in quotes; for a **list**,  
use a number.

Also look at the last two lines of the output: JSON `true` became Python  
`True`, and `null` became `None`.

### Loop over nested data

```python
for book in shop['books']:

    status = 'in stock' if book['in_stock'] else 'sold out'
    tags = ', '.join(book['tags'])

    print(f"{book['title']} by {book['author']}")
    print(f"    {book['price']:.2f} EUR, {status}")
    print(f"    tags: {tags}")
```

```
Malý princ by Antoine de Saint-Exupéry
    9.90 EUR, in stock
    tags: classic, children
Python Crash Course by Eric Matthes
    39.50 EUR, in stock
    tags: programming, python
Rozprávky by Pavol Dobšinský
    14.20 EUR, sold out
    tags: fairy tales, classic, slovak
```

**Try it:** Print the titles of all books with the tag `classic`.  
Hint: `if 'classic' in book['tags']:`


## Step 4: Missing keys

What if a key does not exist? With square brackets, the program crashes:

```python
print(shop['email'])
```

```
KeyError: 'email'
```

Data from the internet often has missing values, so this happens a lot.  
The dictionary method `get` is safer: it returns `None`, or a default value  
that we choose, instead of crashing.

```python
import json

with open('data/shop.json', encoding='utf-8') as f:
    shop = json.load(f)

print(shop.get('email'))
print(shop.get('email', 'no email'))
print(shop['opening_hours'].get('sun', 'closed'))
```

```
$ python missing.py
None
no email
closed
```

> **Note:** `None` can mean two different things: the key is missing, or the  
> key exists with the value `null` (like `website` in our file). If the  
> difference matters, check with `'website' in shop`.


## Step 5: From JSON text to Python and back

Sometimes JSON does not come from a file, but as a string, for example in  
an answer from a web service. Then we use `loads` and `dumps`  
(**s** for **s**tring).

```python
import json

text = '{"city": "Košice", "population": 229000, "capital": false, "districts": null}'

data = json.loads(text)

print(type(data))
print(data)
print(data['city'])
print()

back = json.dumps(data)

print(type(back))
print(back)
```

```
$ python strings.py
<class 'dict'>
{'city': 'Košice', 'population': 229000, 'capital': False, 'districts': None}
Košice

<class 'str'>
{"city": "Košice", "population": 229000, "capital": false, "districts": null}
```

Look carefully at the two printed lines. They look similar but are very  
different things:

- `print(data)` prints a **Python dictionary**: single quotes, `False`,  
  `None`.  
- `print(back)` prints a **JSON string**: double quotes, `false`, `null`.

And what is `Košice`? By default, `dumps` replaces every non-English  
letter with a code. `š` is the code for `š`. It is still correct JSON,  
and reading it back gives `Košice` again. But it is not nice to read. We fix  
that in the next step.

> **Watch out:** `print(data)` does **not** give you valid JSON. Do not  
> copy a printed dictionary into a `.json` file. Use `json.dumps` or  
> `json.dump`.


## Step 6: Write a JSON file

```python
import json

students = [
    {'name': 'Ján Novák', 'age': 21, 'grades': [1, 2, 1], 'active': True},
    {'name': 'Zuzana Kováčová', 'age': 22, 'grades': [2, 1, 3], 'active': True},
    {'name': 'Peter Šťastný', 'age': 20, 'grades': [], 'active': False},
]

with open('students.json', 'w', encoding='utf-8') as f:
    json.dump(students, f, indent=4, ensure_ascii=False)

print('Saved students.json')
```

```python
with open('students.json', 'w', encoding='utf-8') as f:
```

We open the file for **w**riting, again with `encoding='utf-8'`.

```python
    json.dump(students, f, indent=4, ensure_ascii=False)
```

`json.dump` writes the data to the file. Two options make the result much  
nicer:

- `indent=4` puts each item on its own line, indented by 4 spaces. Without  
  it, everything is written on one long line. That is fine for computers,  
  but hard for people to read.  
- `ensure_ascii=False` keeps Slovak letters as they are: `Šťastný` instead  
  of `Šťastný`.

The file `students.json` looks like this:

```json
[
    {
        "name": "Ján Novák",
        "age": 21,
        "grades": [
            1,
            2,
            1
        ],
        "active": true
    },
    ...
```

> **Watch out:** If you use `ensure_ascii=False`, you **must** open the file  
> with `encoding='utf-8'`. Otherwise you may get a `UnicodeEncodeError`  
> on Windows.

There is one more useful option, `sort_keys=True`, which writes the keys of  
every object in alphabetical order.

**Try it:** Remove `indent=4` and look at the file. Then remove  
`ensure_ascii=False` and look again.


## Step 7: Change data and save it

The workflow for changing a JSON file is always the same:

1. **load** the file into Python data  
2. **change** the Python data  
3. **save** it back

```python
import json

with open('data/products.json', encoding='utf-8') as f:
    products = json.load(f)

# raise all prices by 10 %
for product in products:
    product['price'] = round(product['price'] * 1.10, 2)

# add a new product
products.append({'id': 7, 'name': 'Product 7', 'price': 15.0, 'quantity': 80})

# remove products with fewer than 100 pieces
products = [p for p in products if p['quantity'] >= 100]

# add a new key to every product
for product in products:
    product['value'] = round(product['price'] * product['quantity'], 2)

with open('products_new.json', 'w', encoding='utf-8') as f:
    json.dump(products, f, indent=4)

print(f'Saved {len(products)} products')
```

```
$ python update.py
Saved 4 products
```

There is nothing JSON-specific in the middle part. We change a list of  
dictionaries, which we have done many times. JSON is only involved at the  
start (`load`) and at the end (`dump`).

- `round(..., 2)` keeps two decimal places. Without it, you would get  
  numbers like `12.089000000000002`, because computers cannot store most  
  decimal numbers exactly.  
- Product 7 has only 80 pieces, so it is removed again in the next step,  
  together with Product 1.

> **Watch out:** While testing, write to a **new** file. If there is a bug,  
> your original data is still safe.


## Step 8: Handle broken JSON

If a file is not valid JSON, `json.load` raises a `json.JSONDecodeError`.  
The message tells us exactly where the problem is.

```python
import json

texts = [
    '{"name": "Anna", "age": 25}',
    "{'name': 'Anna', 'age': 25}",
    '{"name": "Anna", "age": 25,}',
    '{"name": "Anna", "active": True}',
    '{"name": "Anna" "age": 25}',
]

for text in texts:
    try:
        data = json.loads(text)
        print(f'OK:    {data}')
    except json.JSONDecodeError as e:
        print(f'ERROR: {e}')
```

```
$ python errors.py
OK:    {'name': 'Anna', 'age': 25}
ERROR: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
ERROR: Illegal trailing comma before end of object: line 1 column 27 (char 26)
ERROR: Expecting value: line 1 column 28 (char 27)
ERROR: Expecting ',' delimiter: line 1 column 17 (char 16)
```

Each wrong text breaks one rule from the beginning of the lesson:

1. correct  
2. single quotes  
3. a trailing comma after the last item  
4. `True` instead of `true`  
5. a missing comma between two items

The error messages give the line and column of the problem. In a big file,  
this is very helpful.

When we read a file that might be broken, or might not exist, we catch both  
errors:

```python
try:
    with open('data/settings.json', encoding='utf-8') as f:
        settings = json.load(f)
except FileNotFoundError:
    print('The file does not exist')
except json.JSONDecodeError as e:
    print(f'The file is not valid JSON: {e}')
```

> **Tip:** You can check any JSON file from the command line:  
>  
> ```  
> $ python -m json.tool data/shop.json  
> ```  
>  
> If the file is valid, it is printed nicely formatted. If not, you see the  
> error and its position.


## Step 9: Values that JSON cannot store

JSON knows only the six kinds of values from the table at the beginning.  
Python has many more types. If we try to save one of them, we get an error.

```python
import json
from datetime import date

data = {'name': 'Anna', 'born': date(2003, 5, 17)}

print(json.dumps(data))
```

```
TypeError: Object of type date is not JSON serializable
```

*Serializable* means *can be turned into text*. The same error happens for  
a `set`, for example.

The simplest solution is to convert such values ourselves, before saving:

```python
import json
from datetime import date

data = {
    'name': 'Anna',
    'born': date(2003, 5, 17).isoformat(),
    'skills': sorted({'python', 'sql', 'git'}),
}

text = json.dumps(data)
print(text)

loaded = json.loads(text)
born = date.fromisoformat(loaded['born'])
print(born.year)
```

```
$ python dates.py
{"name": "Anna", "born": "2003-05-17", "skills": ["git", "python", "sql"]}
2003
```

- `isoformat()` turns a date into the text `'2003-05-17'`. This is the  
  standard way to write dates in JSON.  
- After loading, `date.fromisoformat()` turns the text back into a date.  
- A set becomes a sorted list.

A quick shortcut is `json.dumps(data, default=str)`: everything JSON does  
not know is converted with `str()`. It is handy, but you have to convert  
the values back yourself when you load them.


## Step 10: Get JSON from the internet

Most web services (**APIs**) answer in JSON. To talk to them, we use the  
`requests` package. It is not part of Python, so we install it first:

```
$ pip install requests
```

`requests` is one of the most popular Python packages of all. It makes  
downloading data from the web very simple.

Let us ask a free weather service, [Open-Meteo](https://open-meteo.com),  
for the current weather in Bratislava. It needs no registration.

```python
import requests

url = 'https://api.open-meteo.com/v1/forecast'

params = {
    'latitude': 48.15,
    'longitude': 17.11,
    'current': 'temperature_2m,wind_speed_10m',
}

response = requests.get(url, params=params, timeout=10)

print(response.status_code)
print(response.url)

data = response.json()

current = data['current']
units = data['current_units']

print('Weather in Bratislava')
print(f"Time:        {current['time']}")
print(f"Temperature: {current['temperature_2m']} {units['temperature_2m']}")
print(f"Wind:        {current['wind_speed_10m']} {units['wind_speed_10m']}")
```

```
$ python weather.py
200
https://api.open-meteo.com/v1/forecast?latitude=48.15&longitude=17.11&current=temperature_2m%2Cwind_speed_10m
Weather in Bratislava
Time:        2026-12-09T20:15
Temperature: 3.2 °C
Wind:        11.4 km/h
```

Your numbers will be different, of course. Let us go through the program.

```python
params = {
    'latitude': 48.15,
    'longitude': 17.11,
    'current': 'temperature_2m,wind_speed_10m',
}
```

Most APIs take **parameters**: what we want to know. We write them as a  
normal dictionary. Here: the position of Bratislava (latitude and  
longitude) and the values we are interested in.

```python
response = requests.get(url, params=params, timeout=10)
```

`requests.get` sends a request to the server and waits for the answer.

- `params=params` adds the parameters to the address. Look at the printed  
  `response.url`: `requests` built the full address for us, after the `?`.  
- `timeout=10` means: if the server does not answer in 10 seconds, give up.  
  Without a timeout, a program could wait forever. **Always use a timeout.**

```python
print(response.status_code)
```

Every answer has a **status code**, a number that says how it went:

| Code | Meaning |
|------|---------|
| `200` | OK, everything is fine |
| `201` | Created: the server saved what we sent |
| `400` | Bad request: something is wrong with our request |
| `404` | Not found: the address does not exist |
| `429` | Too many requests: we are asking too often, slow down |
| `500` | Server error: the problem is on the server |

Codes starting with **2** mean success, **4** means our mistake,  
**5** means the server's mistake.

```python
data = response.json()
```

`response.json()` reads the answer as JSON and gives us Python data. It  
does the same job as `json.loads(response.text)`. From here on, `data` is  
an ordinary dictionary, and we work with it exactly like with the files in  
the earlier steps.

### Explore the answer first

When you work with a new API, you do not know the structure of its answers  
yet. Print the whole answer nicely formatted, and look at it first:

```python
import json

print(json.dumps(data, indent=4, ensure_ascii=False))
```

```json
{
    "latitude": 48.14,
    "longitude": 17.12,
    "current_units": {
        "time": "iso8601",
        "temperature_2m": "°C",
        "wind_speed_10m": "km/h"
    },
    "current": {
        "time": "2026-12-09T20:15",
        "temperature_2m": 3.2,
        "wind_speed_10m": 11.4
    },
    ...
}
```

Now it is clear why we wrote `data['current']['temperature_2m']`.

**Try it:** Change the coordinates to your home town. (You can find them on  
any map website.) Add `relative_humidity_2m` to the list of values and  
print it too.


## Step 11: A weather forecast

The same service also gives a forecast for the next days. This time the  
answer contains **lists**: one list of dates, and one list for each value.

```python
import requests

url = 'https://api.open-meteo.com/v1/forecast'

params = {
    'latitude': 48.15,
    'longitude': 17.11,
    'daily': 'temperature_2m_min,temperature_2m_max,precipitation_sum',
    'timezone': 'Europe/Bratislava',
    'forecast_days': 7,
}

response = requests.get(url, params=params, timeout=10)
response.raise_for_status()

daily = response.json()['daily']

print('7-day forecast for Bratislava\n')

for day, t_min, t_max, rain in zip(daily['time'],
                                   daily['temperature_2m_min'],
                                   daily['temperature_2m_max'],
                                   daily['precipitation_sum']):

    umbrella = 'take an umbrella' if rain >= 1 else ''
    print(f'{day}   {t_min:5.1f} to {t_max:5.1f} °C   {rain:4.1f} mm   {umbrella}')
```

```
$ python forecast.py
7-day forecast for Bratislava

2026-12-09     1.2 to   5.8 °C    0.0 mm
2026-12-10     2.4 to   6.1 °C    3.2 mm   take an umbrella
2026-12-11    -0.5 to   4.0 °C    0.4 mm
...
```

Your numbers will be different.

The `daily` part of the answer looks like this:

```json
"daily": {
    "time": ["2026-12-09", "2026-12-10", "2026-12-11", ...],
    "temperature_2m_min": [1.2, 2.4, -0.5, ...],
    "temperature_2m_max": [5.8, 6.1, 4.0, ...],
    "precipitation_sum": [0.0, 3.2, 0.4, ...]
}
```

The first item of every list belongs to the first day, the second item to  
the second day, and so on.

```python
response.raise_for_status()
```

This line checks the status code. If it is an error (4xx or 5xx), it  
raises an exception right away, so the program does not continue with a  
bad answer. We look at errors more closely in Step 14.

```python
for day, t_min, t_max, rain in zip(daily['time'], ...):
```

`zip` walks through several lists **at the same time**. In each round of  
the loop, it gives us one item from each list: the first date with the  
first minimum, the first maximum, and the first rainfall; then the second  
ones; and so on. It is like a zipper that joins the two sides tooth by tooth.

Here is `zip` on its own:

```python
names = ['Anna', 'Peter', 'Eva']
ages = [25, 31, 19]

for name, age in zip(names, ages):
    print(name, age)
```

```
Anna 25
Peter 31
Eva 19
```

**Try it:** Find the warmest day of the week and print it at the end.


## Step 12: Exchange rates and a currency converter

[Frankfurter](https://frankfurter.dev) is a free service with current  
exchange rates, based on data from central banks like the European Central  
Bank. Again, no registration is needed.

```python
import requests

url = 'https://api.frankfurter.dev/v2/rates'

params = {
    'base': 'EUR',
    'quotes': 'USD,CZK,HUF,PLN,GBP',
}

response = requests.get(url, params=params, timeout=10)
response.raise_for_status()

rows = response.json()

rates = {row['quote']: row['rate'] for row in rows}

print('1 EUR =')
for currency, rate in rates.items():
    print(f'    {rate:>10.4f} {currency}')

amount = float(input('\nAmount in EUR: '))
currency = input('Convert to: ').strip().upper()

if currency in rates:
    result = amount * rates[currency]
    print(f'{amount:.2f} EUR = {result:.2f} {currency}')
else:
    print(f'Unknown currency: {currency}')
```

```
$ python converter.py
1 EUR =
        1.1643 USD
       24.3270 CZK
      385.4500 HUF
        4.2215 PLN
        0.8752 GBP

Amount in EUR: 50
Convert to: czk
50.00 EUR = 1216.35 CZK
```

The numbers change every working day.

- `base` is the currency we start from, `quotes` are the currencies we want.  
- The service answers with a **list**: one object for each currency. Each  
  object has, among other things, a `quote` (the currency code) and a  
  `rate`.  
- A list is not handy for looking up one currency, so we turn it into a  
  dictionary:

```python
rates = {row['quote']: row['rate'] for row in rows}
```

This is a **dictionary comprehension**. It works like a list comprehension,  
but builds a dictionary: for every `row`, the key is `row['quote']` and the  
value is `row['rate']`. The result looks like  
`{'USD': 1.1643, 'CZK': 24.327, ...}`.

- `.strip().upper()` cleans up what the user typed, so `czk`, `CZK`, and  
  ` Czk ` all work.

For just one pair of currencies, there is a shorter address. Its answer is  
a single object with the keys `date`, `base`, `quote`, and `rate`:

```python
response = requests.get('https://api.frankfurter.dev/v2/rate/EUR/CZK', timeout=10)
data = response.json()
print(f"{data['date']}: 1 {data['base']} = {data['rate']} {data['quote']}")
```

**Try it:** Change the program so that the user also chooses the starting  
currency, not only the target one.


## Step 13: Explore GitHub

GitHub has a large public API. Without logging in, we can read public  
information about users and their projects (repositories). Let us look at  
the repositories of a user.

```python
import requests

username = 'janbodnar'

url = f'https://api.github.com/users/{username}/repos'
params = {'per_page': 100, 'sort': 'updated'}

response = requests.get(url, params=params, timeout=10)
response.raise_for_status()

repos = response.json()

print(f'{username}: {len(repos)} public repositories (at most 100 are shown)\n')

top = sorted(repos, key=lambda r: r['stargazers_count'], reverse=True)[:10]

print('Most popular:')
for repo in top:
    language = repo['language'] or '-'
    print(f"{repo['stargazers_count']:>6} stars   {repo['name']:<35} {language}")

languages = {}
for repo in repos:
    language = repo['language'] or 'unknown'
    languages[language] = languages.get(language, 0) + 1

print('\nLanguages:')
for language, count in sorted(languages.items(), key=lambda item: item[1], reverse=True):
    print(f'    {language:<15} {count}')
```

The program prints how many public repositories the user has, the ten most  
popular ones with their number of stars and language, and how many  
repositories use each language. The numbers are real and current, so they  
change over time.

The answer is a list of objects, one for each repository. Each object has  
dozens of keys. We use only a few:

| Key | Meaning |
|-----|---------|
| `name` | the name of the repository |
| `stargazers_count` | how many people gave it a star |
| `language` | the main programming language, or `null` |
| `description` | a short description, or `null` |
| `html_url` | the address of the repository on the web |

Some new ideas:

- `f'https://api.github.com/users/{username}/repos'` — some APIs put  
  information right into the address, not into the parameters.  
- `per_page=100` asks for up to 100 repositories at once. That is the  
  maximum; a user with more repositories needs several requests (pages).  
- `repo['language'] or '-'` — when the language is `null` (`None` in  
  Python), `or` gives us `'-'` instead.  
- Counting with a dictionary: `languages.get(language, 0) + 1` takes the  
  current count (or 0, the first time) and adds one.

> **Note:** Without logging in, GitHub allows only 60 requests per hour from  
> one computer. If you run the program many times in a row, you may get the  
> status code `403` or `429`. Just wait a while.

**Try it:** Change `username` to your own GitHub account, or to the account  
of a project you like. Then print the description and web address of the  
most popular repository.


## Step 14: When something goes wrong

On the internet, many things can go wrong: you are offline, the server is  
down, the address is wrong, or the server answers with an error. A good  
program handles these cases instead of crashing with a long error message.

```python
import requests


def get_json(url, params=None):

    try:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()
        return response.json()

    except requests.exceptions.HTTPError as e:
        print(f'The server answered with an error: {e}')

    except requests.exceptions.ConnectionError:
        print('Cannot connect to the server. Are you online?')

    except requests.exceptions.Timeout:
        print('The server did not answer in time.')

    except requests.exceptions.JSONDecodeError:
        print('The answer is not valid JSON.')

    return None


data = get_json('https://api.github.com/users/this-user-surely-does-not-exist-123456')
print(data)

data = get_json('https://no-such-server.example/data.json')
print(data)

data = get_json('https://api.github.com/users/janbodnar')
if data is not None:
    print(data['login'], data['public_repos'])
```

```
$ python errors_web.py
The server answered with an error: 404 Client Error: Not Found for url: https://api.github.com/users/this-user-surely-does-not-exist-123456
None
Cannot connect to the server. Are you online?
None
janbodnar ...
```

- `raise_for_status()` turns an error status code (like `404`) into an  
  exception, `HTTPError`.  
- `ConnectionError` happens when the server cannot be reached at all:  
  you are offline, or the address does not exist.  
- `Timeout` happens when the server is too slow.  
- `requests.exceptions.JSONDecodeError` happens when the answer is not JSON,  
  for example an HTML error page.

The function returns the data when everything is fine, and `None` when  
something went wrong. The caller checks for `None` before using the data.

This little `get_json` function is worth keeping. You can copy it into  
every program that downloads JSON.


## Step 15: Send JSON to a server

So far, we have only **downloaded** data. Many APIs also let us **send**  
data: create a new account, post a message, save an order. For this, we use  
`requests.post`.

To practise safely, we use [JSONPlaceholder](https://jsonplaceholder.typicode.com),  
a free fake API made for learning. It behaves like a real service, but  
nothing is really saved.

First, let us read a post and its comments:

```python
import requests

API = 'https://jsonplaceholder.typicode.com'

post = requests.get(f'{API}/posts/1', timeout=10).json()

print(post['title'])
print()

comments = requests.get(f'{API}/comments', params={'postId': 1}, timeout=10).json()

print(f'{len(comments)} comments:')
for comment in comments:
    print(f"    {comment['email']}: {comment['name']}")
```

Now let us send a new post:

```python
import requests

new_post = {
    'title': 'Learning JSON',
    'body': 'Today I learned how to send JSON with Python.',
    'userId': 1,
}

response = requests.post('https://jsonplaceholder.typicode.com/posts',
                         json=new_post, timeout=10)

print(response.status_code)
print(response.json())
```

```
$ python send.py
201
{'title': 'Learning JSON', 'body': 'Today I learned how to send JSON with Python.', 'userId': 1, 'id': 101}
```

- `requests.post` sends data to the server. The data goes in the **body**  
  of the request, not in the address.  
- `json=new_post` does two things for us: it turns the dictionary into a  
  JSON string (like `json.dumps`), and it tells the server that we are  
  sending JSON.  
- The status code `201` means *Created*.  
- The server sends back what it saved, plus a new `id` that it gave to our  
  post. This is typical: the server decides the id, not us.

> **Watch out:** Do not confuse `json=` and `params=`. `params=` puts data  
> into the address (for reading); `json=` puts JSON into the body (for  
> sending).

**Try it:** Send a new post with your own title and text. Then use  
`requests.delete(f'{API}/posts/1', timeout=10)` and print the status code.


## Step 16: Remember data between runs — a to-do list

Variables disappear when a program ends. With JSON, our program can save  
its data to a file and load it again next time. Let us write a small to-do  
list that remembers its tasks.

```python
import json
from pathlib import Path

FILE = Path('todo.json')


def load_tasks():

    if not FILE.exists():
        return []

    with open(FILE, encoding='utf-8') as f:
        return json.load(f)


def save_tasks(tasks):

    with open(FILE, 'w', encoding='utf-8') as f:
        json.dump(tasks, f, indent=4, ensure_ascii=False)


def show(tasks):

    if not tasks:
        print('No tasks.')

    for i, task in enumerate(tasks, start=1):
        mark = 'x' if task['done'] else ' '
        print(f"{i}. [{mark}] {task['title']}")


tasks = load_tasks()

while True:

    print()
    show(tasks)
    command = input('\n(a)dd, (d)one, (r)emove, (q)uit: ').strip().lower()

    if command == 'a':
        title = input('Task: ').strip()
        if title:
            tasks.append({'title': title, 'done': False})

    elif command in ('d', 'r'):
        number = input('Task number: ')

        if number.isdigit() and 1 <= int(number) <= len(tasks):
            index = int(number) - 1
            if command == 'd':
                tasks[index]['done'] = True
            else:
                tasks.pop(index)
        else:
            print('Invalid number')

    elif command == 'q':
        break

    save_tasks(tasks)

print('Bye!')
```

```
$ python todo.py

No tasks.

(a)dd, (d)one, (r)emove, (q)uit: a
Task: Buy milk

1. [ ] Buy milk

(a)dd, (d)one, (r)emove, (q)uit: a
Task: Learn JSON

1. [ ] Buy milk
2. [ ] Learn JSON

(a)dd, (d)one, (r)emove, (q)uit: d
Task number: 2

1. [ ] Buy milk
2. [x] Learn JSON

(a)dd, (d)one, (r)emove, (q)uit: q
Bye!
```

Run the program again: your tasks are still there.

How does it work?

- Each task is a dictionary: `{'title': 'Buy milk', 'done': False}`. All  
  tasks together are a list. This is exactly the kind of data JSON can store.  
- At the start, `load_tasks` reads the file. The first time, the file does  
  not exist yet, so we start with an empty list.  
- After every change, `save_tasks` writes the whole list to the file. So  
  nothing is lost, even if the program is closed suddenly.  
- `number.isdigit()` checks that the user really typed a number, so  
  `int(number)` cannot crash.

Open `todo.json` in your editor while the program runs, and watch it change.

This pattern (load at start, save after every change) is used for game high  
scores, program settings, saved games, and much more.

**Try it:** Add a command `(c)lear` that removes all tasks that are done.


## Step 17: JSON Lines

Sometimes data is stored as **JSON Lines** (files ending with `.jsonl`):  
one complete JSON object on **each line**. It is common for logs and big  
datasets, because new records can be added to the end of the file without  
reading the whole file first.

```
{"time": "2026-12-09T10:00:00", "level": "INFO", "message": "Program started"}
{"time": "2026-12-09T10:00:05", "level": "ERROR", "message": "File not found"}
```

A whole `.jsonl` file is **not** valid JSON, so we cannot use `json.load`.  
Instead, we read it line by line and use `json.loads` on each line:

```python
import json
from datetime import datetime


def log(level, message):

    record = {
        'time': datetime.now().isoformat(timespec='seconds'),
        'level': level,
        'message': message,
    }

    with open('log.jsonl', 'a', encoding='utf-8') as f:
        f.write(json.dumps(record, ensure_ascii=False) + '\n')


log('INFO', 'Program started')
log('WARNING', 'Disk almost full')
log('ERROR', 'File not found')
log('INFO', 'Program finished')

errors = 0

with open('log.jsonl', encoding='utf-8') as f:
    for line in f:
        record = json.loads(line)
        if record['level'] != 'INFO':
            print(f"{record['time']}  {record['level']:<8} {record['message']}")
        if record['level'] == 'ERROR':
            errors += 1

print(f'Errors: {errors}')
```

- The file is opened with `'a'` (**a**ppend): new lines are added to the  
  end, and the old ones stay.  
- Each record is turned into one line with `json.dumps` and a newline  
  character `'\n'`.


## Step 18: Convert between JSON and CSV

CSV files open in Excel and are used everywhere in data analysis. Converting  
between JSON and CSV is a very common task. Python's `csv` module helps.

**JSON → CSV**

```python
import csv
import json

with open('data/products.json', encoding='utf-8') as f:
    products = json.load(f)

with open('products.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.DictWriter(f, fieldnames=['id', 'name', 'price', 'quantity'])
    writer.writeheader()
    writer.writerows(products)

print('Saved products.csv')
```

**CSV → JSON**

```python
import csv
import json

with open('products.csv', newline='', encoding='utf-8') as f:
    rows = list(csv.DictReader(f))

for row in rows:
    row['id'] = int(row['id'])
    row['price'] = float(row['price'])
    row['quantity'] = int(row['quantity'])

with open('products_from_csv.json', 'w', encoding='utf-8') as f:
    json.dump(rows, f, indent=4)

print(rows[0])
```

```
{'id': 1, 'name': 'Product 1', 'price': 10.99, 'quantity': 30}
```

CSV has no types: everything in a CSV file is text, just like in XML. So  
after reading a CSV file, we must convert the numbers ourselves before  
saving them as JSON. Otherwise, the JSON would contain `"price": "10.99"`  
(a string) instead of `"price": 10.99` (a number).


## A note on safety

Never read JSON (or any data) with `eval()`. Because JSON looks like Python,  
it may seem to work, but `eval` runs **any** Python code. If the data comes  
from someone else, they could make your program do anything. `json.loads`  
only reads data and never runs code, so it is safe.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `JSONDecodeError: Expecting property name enclosed in double quotes` | Single quotes | Use `"double quotes"` |
| `JSONDecodeError: Illegal trailing comma` | A comma after the last item | Remove the last comma (older Python versions show the *double quotes* message here) |
| `JSONDecodeError: Expecting value: line 1 column 1` | The file or string is empty, or not JSON at all | Check the file; print the text before parsing |
| `JSONDecodeError: Extra data` | More than one JSON value, for example a JSON Lines file | Read it line by line with `json.loads` |
| `TypeError: the JSON object must be str, bytes or bytearray, not TextIOWrapper` | `json.loads(f)` with a file | Use `json.load(f)` for files |
| `AttributeError: 'str' object has no attribute 'read'` | `json.load(text)` with a string | Use `json.loads(text)` for strings |
| `TypeError: Object of type ... is not JSON serializable` | A `date`, `set`, or other type JSON does not know | Convert it first, or use `default=str` |
| `Košice` instead of `Košice` in the file | The default `ensure_ascii=True` | Use `ensure_ascii=False` and `encoding='utf-8'` |
| `KeyError` | The key is missing in the data | Use `data.get('key', default)` |
| `TypeError: list indices must be integers or slices, not str` | Using a key on a list, e.g. `shop['books']['title']` | Use an index first: `shop['books'][0]['title']` |
| Keys `1, 2` came back as `'1', '2'` | JSON keys are always strings | Convert with `int()` after loading |
| `ModuleNotFoundError: No module named 'requests'` | `requests` is not installed | `pip install requests` |
| The program hangs and never ends | A request without a timeout, and the server does not answer | Always pass `timeout=10` |
| `KeyError` right after `response.json()` | The server sent an error message instead of the data | Call `response.raise_for_status()` first, and print the answer to see it |
| `requests.exceptions.JSONDecodeError` | The answer is not JSON (often an HTML error page) | Check `response.status_code` and `response.text` |


## Summary

- JSON stores data as **objects**, **arrays**, strings, numbers, `true` /  
  `false`, and `null`. Strings and keys need **double quotes**.  
- JSON objects become Python **dicts**, arrays become **lists**, `null`  
  becomes `None`.  
- `json.load` / `json.dump` work with **files**; `json.loads` /  
  `json.dumps` work with **strings**.  
- Unlike XML and CSV, JSON numbers stay numbers: no conversion needed.  
- Reach nested values step by step: `shop['books'][0]['title']`.  
- Use `get` for keys that may be missing.  
- For nice files, write with `indent=4`, `ensure_ascii=False`, and open  
  the file with `encoding='utf-8'`.  
- Catch `json.JSONDecodeError` when the data may be broken.  
- The pattern **load → change Python data → save** works for every task.  
- `requests.get(url, params=..., timeout=10)` downloads data from an API;  
  `response.json()` turns the answer into Python data.  
- Check the result with `response.raise_for_status()`, and catch the  
  `requests` exceptions for network problems.  
- `requests.post(url, json=data)` sends JSON to a server.


## Exercises

1. **Bookshop report.** From `shop.json`, print the address of the shop on  
   one line, the number of books in stock, and the total price of all books  
   in stock.  
2. **All tags.** Print every tag used in `shop.json`, each only once, in  
   alphabetical order. Hint: use a set.  
3. **New book.** Write a program that asks the user for a title, an author,  
   and a price, adds the book to `shop.json`, and saves it to a new file.  
   Keep the Slovak letters readable in the file.  
4. **XML to JSON.** Read `products2.xml` from the XML lesson and save the  
   products as JSON. Remember to convert the numbers.  
5. **SQLite to JSON.** Read all cities from `cities.db` from the SQLite  
   lesson and save them to `cities.json` as a list of objects with the keys  
   `id`, `name`, and `population`.  
6. **High scores.** Write a number guessing game: the computer picks a  
   number from 1 to 100 and the player guesses. Save the best results  
   (name and number of guesses) to `scores.json`, and show the top 5 at the  
   start of every game.  
7. **Settings.** Write a function `load_settings()` that reads  
   `settings.json`. If the file does not exist, or a key is missing, use  
   default values: `{'language': 'sk', 'font_size': 12, 'dark_mode': False}`.  
8. **Weather in several cities.** Make a dictionary of a few Slovak cities  
   and their coordinates. Get the current temperature for each one, and  
   print the cities sorted from the warmest to the coldest.  
9. **Save the forecast.** Download the 7-day forecast from Step 11 and save  
   it to `forecast.json` as a list of objects, one per day:  
   `{"date": "...", "min": ..., "max": ..., "rain": ...}`.  
10. **Currency table.** Using the Frankfurter API, print a table of how much  
    1, 10, 100, and 1000 EUR is in USD, CZK, and HUF.
