# Tabular data with tablib

A lot of data comes as **tables**: lists of employees, products, grades, or  
measurements. Tables are stored in many formats: CSV, Excel (XLSX), JSON,  
YAML, HTML. The **tablib** library gives us one simple object for a table, a  
`Dataset`, and can read and write all these formats with the same commands.  
We go step by step. Each step has a small, complete program that you can run  
and change.

**What you will learn**

- how to create a table and add rows and columns  
- how to get rows and columns, and sort them  
- how to export a table to CSV, Excel, JSON, HTML, and a text table  
- how to load a table from a file  
- how to read a CSV file, filter it, and display the result as a table  
- how to format columns, tag rows, and create Excel files with several sheets

**What you should already know**

- lists, tuples, and dictionaries; list comprehensions  
- functions and `lambda`  
- reading and writing files, with `encoding` and `with`  
- the JSON lesson


## tablib, csv, or pandas?

Python has several tools for tables. Which one to use?

| Tool | Good for |
|------|----------|
| the `csv` module | reading and writing CSV files only; part of Python |
| **tablib** | small and medium tables; **converting between formats** (CSV ↔ Excel ↔ JSON ↔ HTML) with very little code |
| **pandas** | data analysis: large tables, statistics, grouping, charts |

tablib is simple and great for everyday jobs like *"take this CSV file, pick  
some rows, and send it as an Excel file"*. For real data analysis, you will  
learn pandas in the data analysis course.


## Installing tablib

```
$ pip install "tablib[xlsx,yaml,cli,html]"
```

The part in square brackets installs **extras**: optional support for some  
formats. `xlsx` is for Excel, `yaml` for YAML, `cli` for text tables in the  
terminal, and `html` for HTML. Without the extras, tablib still works with  
CSV, JSON, and a few other formats. (The quotes are needed in some  
terminals, because of the square brackets.)

Check it:

```
$ python -c "import tablib; print(tablib.__version__)"
3.10.0
```


## Step 1: Your first Dataset

A `Dataset` is a table: a list of **rows**, all with the same **columns**,  
and an optional list of **headers** (column names).

```python
import tablib

ds = tablib.Dataset()

ds.headers = ['first_name', 'last_name', 'occupation']

ds.append(['John', 'Doe', 'gardener'])
ds.append(['Adam', 'Brown', 'programmer'])
ds.append(['Tom', 'Holland', 'teacher'])
ds.append(['Ken', 'Roberts', 'driver'])

print(ds)
print()
print(f'{ds.height} rows, {ds.width} columns')
```

```
$ python first.py
first_name|last_name|occupation
----------|---------|----------
John      |Doe      |gardener
Adam      |Brown    |programmer
Tom       |Holland  |teacher
Ken       |Roberts  |driver

4 rows, 3 columns
```

Let us go through it.

```python
ds = tablib.Dataset()
```

We create an empty dataset.

```python
ds.headers = ['first_name', 'last_name', 'occupation']
```

We set **three** column names. Headers are optional, but very useful: we  
can then refer to columns by name, and they become the first line of a CSV  
file or of an Excel sheet.

```python
ds.append(['John', 'Doe', 'gardener'])
```

`append` adds a row at the end. Each row must have **exactly as many  
values as there are columns**. A row with a different length raises the  
error `tablib.exceptions.InvalidDimensions`.

```python
print(ds)
print(f'{ds.height} rows, {ds.width} columns')
```

Printing a dataset shows it as a simple text table. `height` is the number  
of rows, `width` the number of columns. (`len(ds)` also gives the number of  
rows.)

### A shorter way

We can also give the rows and headers directly when creating the dataset:

```python
import tablib

rows = [
    ('John', 'Doe', 'gardener'),
    ('Adam', 'Brown', 'programmer'),
]

ds = tablib.Dataset(*rows, headers=['first_name', 'last_name', 'occupation'])
print(ds)
```

The `*` in `*rows` unpacks the list, so each row becomes a separate  
argument.

### Deleting everything

```python
ds.wipe()
print(ds.height)    # 0
```

`wipe` removes all rows **and** the headers.


## Step 2: Rows

In this step and the next ones, we use the same small table. Each program  
creates it at the start.

```python
import tablib

ds = tablib.Dataset(headers=['first_name', 'last_name', 'occupation'])
ds.append(['John', 'Doe', 'gardener'])
ds.append(['Adam', 'Brown', 'programmer'])
ds.append(['Tom', 'Holland', 'teacher'])
ds.append(['Ken', 'Roberts', 'driver'])

print(ds[0])
print(ds[-1])
print(ds.get(1))
print(ds[1:3])
print()

for first, last, occupation in ds:
    print(f'{first} {last} works as a {occupation}.')
print()

ds.insert(0, ['Anna', 'Smith', 'doctor'])
del ds[2]
removed = ds.lpop()

print('Removed:', removed)
print(ds)
```

```
$ python rows.py
('John', 'Doe', 'gardener')
('Ken', 'Roberts', 'driver')
('Adam', 'Brown', 'programmer')
[('Adam', 'Brown', 'programmer'), ('Tom', 'Holland', 'teacher')]

John Doe works as a gardener.
Adam Brown works as a programmer.
Tom Holland works as a teacher.
Ken Roberts works as a driver.

Removed: ('Anna', 'Smith', 'doctor')
first_name|last_name|occupation
----------|---------|----------
John      |Doe      |gardener
Tom       |Holland  |teacher
Ken       |Roberts  |driver
```

A dataset behaves much like a list of tuples:

| Code | Does |
|------|------|
| `ds[0]`, `ds[-1]` | the first, the last row, as a tuple |
| `ds.get(1)` | the same as `ds[1]` |
| `ds[1:3]` | a list of rows (a slice) |
| `for row in ds:` | loops over all rows |
| `ds.append(row)` | adds a row at the end |
| `ds.insert(i, row)` | inserts a row at position `i` |
| `del ds[i]` | deletes row `i` |
| `ds.lpop()`, `ds.rpop()` | removes and returns the first / last row |

In the loop, we unpack each row (a tuple of three values) into three  
variables, like in the lessons before.

Let us follow the changes at the end. After `insert`, Anna is the first row  
and Adam the third. `del ds[2]` deletes Adam. `lpop()` removes Anna, the  
first row, and returns her.


## Step 3: Columns

```python
import tablib

ds = tablib.Dataset(headers=['first_name', 'last_name', 'occupation'])
ds.append(['John', 'Doe', 'gardener'])
ds.append(['Adam', 'Brown', 'programmer'])
ds.append(['Tom', 'Holland', 'teacher'])
ds.append(['Ken', 'Roberts', 'driver'])

print(ds['last_name'])
print(ds.get_col(0))
print()

ds.append_col([980, 2310, 1450, 1100], header='salary')
ds.append_col(lambda row: row[3] * 12, header='yearly')
print(ds)
print()

print(ds.subset(cols=['last_name', 'yearly']))
print()

del ds['yearly']
print(ds.headers)
```

```
$ python columns.py
['Doe', 'Brown', 'Holland', 'Roberts']
['John', 'Adam', 'Tom', 'Ken']

first_name|last_name|occupation|salary|yearly
----------|---------|----------|------|------
John      |Doe      |gardener  |980   |11760
Adam      |Brown    |programmer|2310  |27720
Tom       |Holland  |teacher   |1450  |17400
Ken       |Roberts  |driver    |1100  |13200

last_name|yearly
---------|------
Doe      |11760
Brown    |27720
Holland  |17400
Roberts  |13200

['first_name', 'last_name', 'occupation', 'salary']
```

- `ds['last_name']` returns a column by its name, as a list.  
  `ds.get_col(0)` returns a column by its position.  
- `append_col(values, header='salary')` adds a column. There must be one  
  value for each row.  
- `append_col` can also take a **function**. tablib calls it for every row,  
  and the returned value becomes the new cell. Here, `row[3]` is the salary  
  (the fourth column), so the new column `yearly` is the salary times 12.  
  This is called a **dynamic column**.  
- `subset(cols=[...])` returns a new dataset with only some columns.  
- `del ds['yearly']` deletes a column.

**Try it:** Add a column `full_name` computed with a function from the first  
and last names.


## Step 4: Rows as dictionaries

Often it is easier to work with each row as a **dictionary**, with the  
headers as keys. The `dict` attribute does this conversion in both  
directions.

```python
import tablib

ds = tablib.Dataset(headers=['name', 'city', 'salary'])
ds.append(['Ján', 'Košice', 1200])
ds.append(['Eva', 'Žilina', 980])

print(ds.dict)
print()

people = [
    {'name': 'Peter', 'city': 'Nitra', 'salary': 1500},
    {'name': 'Zuzana', 'city': 'Prešov', 'salary': 1350},
]

ds2 = tablib.Dataset()
ds2.dict = people
print(ds2)
```

```
$ python dicts.py
[{'name': 'Ján', 'city': 'Košice', 'salary': 1200}, {'name': 'Eva', 'city': 'Žilina', 'salary': 980}]

name  |city  |salary
------|------|------
Peter |Nitra |1500
Zuzana|Prešov|1350
```

- **Reading** `ds.dict` gives a list of dictionaries, one for each row.  
- **Setting** `ds.dict = [...]` fills the dataset from a list of  
  dictionaries. The keys of the first dictionary become the headers.

A list of dictionaries is exactly what we got from JSON in the JSON lesson,  
so this is an easy bridge between the two.


## Step 5: Sorting

```python
import tablib

ds = tablib.Dataset(headers=['first_name', 'last_name', 'salary'])
ds.append(['John', 'Doe', 980])
ds.append(['Adam', 'Brown', 2310])
ds.append(['Tom', 'Holland', 1450])
ds.append(['Ken', 'Roberts', 1100])

by_name = ds.sort('last_name')
print(by_name)
print()

by_salary = ds.sort('salary', reverse=True)
print(by_salary)
print()

print(ds.sort(0)['first_name'])
```

```
$ python sort.py
first_name|last_name|salary
----------|---------|------
Adam      |Brown    |2310
John      |Doe      |980
Tom       |Holland  |1450
Ken       |Roberts  |1100

first_name|last_name|salary
----------|---------|------
Adam      |Brown    |2310
Tom       |Holland  |1450
Ken       |Roberts  |1100
John      |Doe      |980

['Adam', 'John', 'Ken', 'Tom']
```

- `sort('last_name')` sorts by a column name; `sort(0)` by a column  
  position.  
- `reverse=True` sorts from the largest to the smallest.  
- `sort` returns a **new** dataset. The original `ds` is not changed.

> **Watch out:** Numbers stored as **text** are sorted as text: character by  
> character. Then `'980'` comes **after** `'2310'`, because `'9'` > `'2'`.  
> This happens with data loaded from CSV files (Step 7). Convert such columns  
> to numbers before sorting; Step 8 shows how.


## Step 6: Exporting

The main strength of tablib: one table, many formats. `export(format)`  
returns the table as text (or as bytes, for binary formats like Excel).

```python
import tablib

ds = tablib.Dataset(headers=['name', 'city', 'salary'])
ds.append(['Ján', 'Košice', 1200])
ds.append(['Eva', 'Žilina', 980])

print(ds.export('csv'))
print(ds.export('json'))
print()
print(ds.export('yaml'))
print(ds.export('html'))
print()
print(ds.export('cli', tablefmt='grid'))
```

```
$ python export.py
name,city,salary
Ján,Košice,1200
Eva,Žilina,980

[{"name": "Ján", "city": "Košice", "salary": 1200}, {"name": "Eva", "city": "Žilina", "salary": 980}]

- {name: Ján, city: Košice, salary: 1200}
- {name: Eva, city: Žilina, salary: 980}

<table><thead><tr><th>name</th><th>city</th><th>salary</th></tr></thead><tbody><tr><td>Ján</td><td>Košice</td><td>1200</td></tr><tr><td>Eva</td><td>Žilina</td><td>980</td></tr></tbody></table>

+--------+--------+----------+
| name   | city   |   salary |
+========+========+==========+
| Ján    | Košice |     1200 |
+--------+--------+----------+
| Eva    | Žilina |      980 |
+--------+--------+----------+
```

The most useful formats:

| Format | Name in `export` | Notes |
|--------|------------------|-------|
| CSV | `'csv'` | also `'tsv'` for tab-separated values |
| Excel | `'xlsx'` | returns **bytes**; needs the `xlsx` extra |
| JSON | `'json'` | a list of objects |
| YAML | `'yaml'` | needs the `yaml` extra |
| HTML | `'html'` | an HTML `<table>`; needs the `html` extra |
| text table | `'cli'` | for the terminal; needs the `cli` extra |
| LibreOffice | `'ods'` | returns **bytes** |
| pandas | `'df'` | a pandas DataFrame; needs pandas |

### Text tables in the terminal

`export('cli')` creates a text table for the terminal. The `tablefmt`  
option chooses its style:

| `tablefmt` | Looks like |
|------------|------------|
| `'simple'` (default) | columns separated by spaces, a line under the headers |
| `'grid'` | a full grid of `+`, `-`, and `\|` |
| `'github'` | a Markdown table, for README files |
| `'rounded_outline'` | a frame with rounded corners |

Numbers are aligned to the right, text to the left.

### Saving to files

```python
import tablib

ds = tablib.Dataset(headers=['name', 'city', 'salary'])
ds.append(['Ján', 'Košice', 1200])
ds.append(['Eva', 'Žilina', 980])

with open('people.csv', 'w', encoding='utf-8', newline='') as f:
    f.write(ds.export('csv'))

with open('people.json', 'w', encoding='utf-8') as f:
    f.write(ds.export('json'))

with open('people.html', 'w', encoding='utf-8') as f:
    f.write(ds.export('html'))

with open('people.xlsx', 'wb') as f:
    f.write(ds.export('xlsx'))

print('Saved 4 files')
```

- Text formats are written with `'w'` and `encoding='utf-8'`, so Slovak  
  letters are saved correctly.  
- For CSV, we add `newline=''`. The CSV text already contains its own line  
  endings; without this option, Windows would add one more, and the file  
  would have an empty line after every row.  
- tablib's JSON keeps Slovak letters as they are. It writes everything on one  
  line; for an indented file, use the `json` module from the JSON lesson:  
  `json.dump(ds.dict, f, indent=4, ensure_ascii=False)`.  
- **Excel** is a binary format: `export('xlsx')` returns **bytes**, so we  
  open the file with `'wb'` (**w**rite **b**inary).

Open `people.xlsx` in Excel or LibreOffice Calc: the headers are in bold, and  
the numbers are real numbers, not text.

> **Note:** Excel in Slovak (and many other European) settings expects CSV  
> files with **semicolons**, because the comma is the decimal separator.  
> `ds.export('csv', delimiter=';')` creates such a file. If Excel still shows  
> broken letters, the XLSX format is the safer choice.


## Step 7: Loading data

`load` reads data into a dataset. We need two files for the rest of the  
lesson. Put them into the `data` folder.

**`data/employees.csv`:**

```
first_name,last_name,occupation,city,salary,start_date
Ján,Novák,programmer,Bratislava,2450,2019-03-01
Zuzana,Kováčová,teacher,Košice,1380,2015-09-01
Peter,Horváth,driver,Žilina,1250,2021-06-15
Eva,Tóthová,programmer,Bratislava,2780,2017-01-10
Martin,Bielik,programmer,Košice,2150,2022-02-01
Lucia,Szabó,accountant,Nitra,1650,2018-11-05
Tomáš,Varga,teacher,Bratislava,1420,2012-09-01
Katarína,Molnárová,accountant,Bratislava,1890,2016-04-20
Michal,Baláž,driver,Prešov,980,2023-08-01
Jana,Lukáčová,programmer,Žilina,2320,2020-05-11
Róbert,Kollár,gardener,Nitra,1100,2014-03-17
Veronika,Šimková,teacher,Prešov,1350,2019-09-02
```

**`data/products.json`** from the JSON lesson.

```python
import tablib

with open('data/employees.csv', encoding='utf-8', newline='') as f:
    employees = tablib.Dataset().load(f, format='csv')

print(employees.headers)
print(employees.height, 'rows')
print(employees[0])
print()

with open('data/products.json', encoding='utf-8') as f:
    products = tablib.Dataset().load(f, format='json')

print(products.headers)
print(products[0])
```

```
$ python load.py
['first_name', 'last_name', 'occupation', 'city', 'salary', 'start_date']
12 rows
('Ján', 'Novák', 'programmer', 'Bratislava', '2450', '2019-03-01')

['id', 'name', 'price', 'quantity']
(1, 'Product 1', 10.99, 30)
```

- `load(file, format='csv')` reads the file. The first line becomes the  
  headers.  
- We always give the `format`. tablib can sometimes guess it, but guessing  
  can fail.

Look closely at the first employee: the salary is `'2450'`, in quotes. **In  
a CSV file, everything is text.** tablib cannot know that `2450` is meant to  
be a number, so all values are strings. In JSON, numbers are numbers, so the  
products keep their types: `10.99` and `30`. We deal with this in Step 8.

### Other formats

```python
# a CSV file with semicolons, like the ones saved by Slovak Excel
with open('data.csv', encoding='utf-8', newline='') as f:
    ds = tablib.Dataset().load(f, format='csv', delimiter=';')

# an Excel file; binary, so 'rb'
with open('people.xlsx', 'rb') as f:
    ds = tablib.Dataset().load(f, format='xlsx')
```

From Excel files, numbers are loaded as numbers.


## Step 8: Read a CSV file, filter it, and display a table

Now we put it all together in a typical task: read the employees from the  
CSV file, choose some of them, and display them as a nice table.

**File: `employees.py`**

```python
from pathlib import Path

import tablib

DATA = Path(__file__).parent / 'data' / 'employees.csv'


def load_employees(path):

    with open(path, encoding='utf-8', newline='') as f:
        raw = tablib.Dataset().load(f, format='csv')

    rows = raw.dict

    for row in rows:
        row['salary'] = int(row['salary'])

    employees = tablib.Dataset()
    employees.dict = rows
    return employees


def filter_employees(employees, occupation=None, city=None, min_salary=0):

    result = tablib.Dataset(headers=employees.headers)

    for row in employees.dict:

        if occupation and row['occupation'] != occupation:
            continue
        if city and row['city'] != city:
            continue
        if row['salary'] < min_salary:
            continue

        result.append(list(row.values()))

    return result


def show(title, ds):

    print(title)

    if ds.height == 0:
        print('No employees match.\n')
        return

    print(ds.export('cli', tablefmt='grid'))

    salaries = ds['salary']
    average = sum(salaries) / len(salaries)
    print(f'{ds.height} employees, average salary {average:.2f} €\n')


employees = load_employees(DATA)

show('All employees, by salary:', employees.sort('salary', reverse=True))

programmers = filter_employees(employees, occupation='programmer')
show('Programmers:', programmers.subset(cols=['first_name', 'last_name', 'city', 'salary']))

high = filter_employees(employees, city='Bratislava', min_salary=1500)
show('In Bratislava, salary at least 1500 €:', high.sort('last_name'))

show('Gardeners in Prešov:', filter_employees(employees, occupation='gardener', city='Prešov'))
```

```
$ python employees.py
All employees, by salary:
+--------------+-------------+--------------+------------+----------+--------------+
| first_name   | last_name   | occupation   | city       |   salary | start_date   |
+==============+=============+==============+============+==========+==============+
| Eva          | Tóthová     | programmer   | Bratislava |     2780 | 2017-01-10   |
+--------------+-------------+--------------+------------+----------+--------------+
| Ján          | Novák       | programmer   | Bratislava |     2450 | 2019-03-01   |
+--------------+-------------+--------------+------------+----------+--------------+
...
+--------------+-------------+--------------+------------+----------+--------------+
| Michal       | Baláž       | driver       | Prešov     |      980 | 2023-08-01   |
+--------------+-------------+--------------+------------+----------+--------------+
12 employees, average salary 1726.67 €

Programmers:
+--------------+-------------+------------+----------+
| first_name   | last_name   | city       |   salary |
+==============+=============+============+==========+
| Ján          | Novák       | Bratislava |     2450 |
+--------------+-------------+------------+----------+
| Eva          | Tóthová     | Bratislava |     2780 |
+--------------+-------------+------------+----------+
| Martin       | Bielik      | Košice     |     2150 |
+--------------+-------------+------------+----------+
| Jana         | Lukáčová    | Žilina     |     2320 |
+--------------+-------------+------------+----------+
4 employees, average salary 2425.00 €

In Bratislava, salary at least 1500 €:
+--------------+-------------+--------------+------------+----------+--------------+
| first_name   | last_name   | occupation   | city       |   salary | start_date   |
+==============+=============+==============+============+==========+==============+
| Katarína     | Molnárová   | accountant   | Bratislava |     1890 | 2016-04-20   |
+--------------+-------------+--------------+------------+----------+--------------+
| Ján          | Novák       | programmer   | Bratislava |     2450 | 2019-03-01   |
+--------------+-------------+--------------+------------+----------+--------------+
| Eva          | Tóthová     | programmer   | Bratislava |     2780 | 2017-01-10   |
+--------------+-------------+--------------+------------+----------+--------------+
3 employees, average salary 2373.33 €

Gardeners in Prešov:
No employees match.
```

The program has three functions. Let us look at each one.

### Loading, with numbers

```python
def load_employees(path):

    with open(path, encoding='utf-8', newline='') as f:
        raw = tablib.Dataset().load(f, format='csv')

    rows = raw.dict

    for row in rows:
        row['salary'] = int(row['salary'])

    employees = tablib.Dataset()
    employees.dict = rows
    return employees
```

As we saw in Step 7, the salaries are loaded as text. To compare and sort  
them as numbers, we convert them right after loading:

1. `raw.dict` gives the rows as a list of dictionaries.  
2. In each dictionary, we replace the salary text with a number.  
3. We build a new dataset from the changed dictionaries.

Try sorting `raw` by salary instead, and look where Michal's `980` ends up.

### Filtering

```python
def filter_employees(employees, occupation=None, city=None, min_salary=0):

    result = tablib.Dataset(headers=employees.headers)

    for row in employees.dict:

        if occupation and row['occupation'] != occupation:
            continue
        ...
        result.append(list(row.values()))

    return result
```

- We create an empty dataset `result` with the same headers.  
- We go through all rows as dictionaries. If a row does not match a  
  condition, `continue` skips to the next row.  
- Rows that pass all conditions are added to `result`. `row.values()` are  
  the values of the dictionary, in the order of the headers.  
- The parameters have default values. `None` means *"do not filter by this"*,  
  so `filter_employees(employees, occupation='programmer')` ignores the city  
  and the salary. With `if occupation and ...`, the condition is checked only  
  when an occupation was given.  
- The function returns a **new** dataset, so we can sort, display, or export  
  the result.

### Displaying

```python
    print(ds.export('cli', tablefmt='grid'))
```

The table in the terminal comes from `export('cli')`, as in Step 6.

```python
    salaries = ds['salary']
    average = sum(salaries) / len(salaries)
```

Because the salaries are now numbers, we can compute with the column  
directly.

```python
    if ds.height == 0:
        print('No employees match.\n')
        return
```

An empty result is checked first. This also prevents a division by zero  
when computing the average.

### Combining

```python
programmers = filter_employees(employees, occupation='programmer')
show('Programmers:', programmers.subset(cols=['first_name', 'last_name', 'city', 'salary']))
```

Since every function takes and returns a dataset, we can combine them:  
filter, then choose columns with `subset`, then display. Or filter, then  
sort, then display.

**Try it:** Add a parameter `started_after` to `filter_employees` that keeps  
only employees who started after a given date. The dates are in ISO format,  
so you can compare them as strings, or convert them with  
`date.fromisoformat()` (see the date and time lesson).


## Step 9: Let the user choose

Let us turn the program into a small tool: the user chooses the filters, and  
the result is displayed and saved to Excel. We reuse the functions from  
Step 8 by importing them.

To do this, change the end of `employees.py`: put the code that is not inside  
a function under `if __name__ == '__main__':`. Then the code runs when you  
start `employees.py` itself, but not when another file imports it.

```python
if __name__ == '__main__':

    employees = load_employees(DATA)

    show('All employees, by salary:', employees.sort('salary', reverse=True))
    ...
```

**File: `search.py`**

```python
from employees import DATA, filter_employees, load_employees, show

employees = load_employees(DATA)

occupations = sorted(set(employees['occupation']))
cities = sorted(set(employees['city']))

print('Occupations:', ', '.join(occupations))
print('Cities:     ', ', '.join(cities))
print('(Press Enter to skip a filter.)\n')

occupation = input('Occupation: ').strip() or None
city = input('City: ').strip() or None
min_salary = input('Minimum salary: ').strip()
min_salary = int(min_salary) if min_salary.isdigit() else 0

result = filter_employees(employees, occupation, city, min_salary)
result = result.sort('salary', reverse=True)

print()
show('Result:', result)

if result.height > 0:
    with open('result.xlsx', 'wb') as f:
        f.write(result.export('xlsx'))
    print('Saved to result.xlsx')
```

```
$ python search.py
Occupations: accountant, driver, gardener, programmer, teacher
Cities:      Bratislava, Košice, Nitra, Prešov, Žilina
(Press Enter to skip a filter.)

Occupation: teacher
City:
Minimum salary: 1360

Result:
+--------------+-------------+--------------+------------+----------+--------------+
| first_name   | last_name   | occupation   | city       |   salary | start_date   |
+==============+=============+==============+============+==========+==============+
| Tomáš        | Varga       | teacher      | Bratislava |     1420 | 2012-09-01   |
+--------------+-------------+--------------+------------+----------+--------------+
| Zuzana       | Kováčová    | teacher      | Košice     |     1380 | 2015-09-01   |
+--------------+-------------+--------------+------------+----------+--------------+
2 employees, average salary 1400.00 €

Saved to result.xlsx
```

- `set(employees['occupation'])` removes duplicates from the column, and  
  `sorted` sorts the result. This shows the user which values exist.  
- `input(...).strip() or None`: if the user just presses Enter, the input  
  is an empty string, which counts as false, so `or` gives `None`, which  
  means *"no filter"*.  
- `min_salary.isdigit()` checks that the user typed a number before  
  `int()` converts it.  
- The result is saved to Excel with the same `export('xlsx')` as in Step 6.

**Try it:** Ask the user for the output format too (`xlsx`, `csv`, `json`,  
or `html`), and save the file with the matching extension.


## Step 10: Formatting columns

A **formatter** is a function that changes how the values of a column look  
when the table is exported. The data itself does not change.

```python
import datetime

import tablib

ds = tablib.Dataset(headers=['name', 'height', 'salary', 'born'])
ds.append(['John Doe', 174.3, 1200, datetime.date(1990, 1, 1)])
ds.append(['Roger Roe', 182.7, 980, datetime.date(1995, 5, 15)])

ds.add_formatter('height', lambda v: f'{v:.0f} cm')
ds.add_formatter('salary', lambda v: f'{v:,} €'.replace(',', ' '))
ds.add_formatter('born', lambda v: f'{v.day}. {v.month}. {v.year}')

print(ds.export('csv'))
print(ds[0])
```

```
$ python formatters.py
name,height,salary,born
John Doe,174 cm,1 200 €,1. 1. 1990
Roger Roe,183 cm,980 €,15. 5. 1995

('John Doe', 174.3, 1200, datetime.date(1990, 1, 1))
```

- `add_formatter(column, function)` registers a function for a column. When  
  exporting, every value of the column goes through the function.  
- The data stays unchanged: `ds[0]` still contains the original numbers and  
  the date.  
- The salary formatter uses the thousands separator `,` and replaces it with  
  a space, as is usual in Slovakia.

> **Watch out:** Formatters are applied when exporting to CSV, JSON, YAML,  
> and XLSX, and also in `ds.dict` and when **sorting**. But they are **not**  
> applied in `print(ds)`, in `export('cli')`, or in `export('html')`. And  
> because sorting uses the formatted values, a formatted number column like  
> `'980 €'` is sorted as text. So: **add formatters only at the very end,  
> just before you export**, and never sort after adding them.


## Step 11: Tags

You can attach **tags** (labels) to rows when you add them, and later select  
rows by tag with `filter`.

```python
import tablib

ds = tablib.Dataset(headers=['task', 'person'])

ds.append(['Write the report', 'Anna'], tags=['urgent', 'office'])
ds.append(['Fix the printer', 'Peter'], tags=['office'])
ds.append(['Call the client', 'Anna'], tags=['urgent'])
ds.append(['Water the plants', 'Eva'])

print(ds.filter('urgent'))
print()
print(ds.filter(['urgent', 'office'])['task'])
```

```
$ python tags.py
task            |person
----------------|------
Write the report|Anna
Call the client |Anna

['Write the report', 'Fix the printer', 'Call the client']
```

- `tags=[...]` attaches one or more tags to a row.  
- `filter('urgent')` returns a new dataset with the rows that have this tag.  
- With a list of tags, `filter` returns rows that have **any** of them.

Tags are handy when you know the groups already when you create the rows.  
For conditions on the values, like a minimum salary, use a function as in  
Step 8.


## Step 12: Several sheets: Databook

An Excel file can have several **sheets**. In tablib, a collection of  
datasets is a **Databook**. Each dataset becomes one sheet, named by its  
`title`.

```python
from employees import DATA, filter_employees, load_employees

import tablib

employees = load_employees(DATA)

sheets = []

for city in sorted(set(employees['city'])):
    sheet = filter_employees(employees, city=city).sort('last_name')
    sheet.title = city
    sheets.append(sheet)

book = tablib.Databook(sheets)

with open('employees_by_city.xlsx', 'wb') as f:
    f.write(book.export('xlsx'))

print(f'Saved {len(sheets)} sheets:', ', '.join(s.title for s in sheets))
```

```
$ python databook.py
Saved 5 sheets: Bratislava, Košice, Nitra, Prešov, Žilina
```

Open the file: it has one sheet for each city, with the employees of that  
city sorted by last name.

- `sheet.title` becomes the name of the sheet.  
- `tablib.Databook(list_of_datasets)` collects the sheets.  
- `book.export('xlsx')` creates the Excel file with all sheets.


## Step 13: A format converter

As a last example, here is a small, useful tool: a program that converts a  
table file from one format to another, based on the file extensions.

**File: `convert.py`**

```python
import sys
from pathlib import Path

import tablib

BINARY = {'xlsx', 'ods'}


def read_table(path):

    fmt = path.suffix[1:].lower()

    if fmt in BINARY:
        with open(path, 'rb') as f:
            return tablib.Dataset().load(f, format=fmt)

    with open(path, encoding='utf-8', newline='') as f:
        return tablib.Dataset().load(f, format=fmt)


def write_table(ds, path):

    fmt = path.suffix[1:].lower()
    data = ds.export(fmt)

    if fmt in BINARY:
        with open(path, 'wb') as f:
            f.write(data)
    else:
        with open(path, 'w', encoding='utf-8', newline='') as f:
            f.write(data)


if len(sys.argv) != 3:
    print('Usage: python convert.py INPUT OUTPUT')
    print('Example: python convert.py data/employees.csv employees.xlsx')
    sys.exit(1)

source = Path(sys.argv[1])
target = Path(sys.argv[2])

ds = read_table(source)
write_table(ds, target)

print(f'Converted {ds.height} rows: {source} -> {target}')
```

```
$ python convert.py data/employees.csv employees.xlsx
Converted 12 rows: data/employees.csv -> employees.xlsx

$ python convert.py data/products.json products.html
Converted 5 rows: data/products.json -> products.html
```

- `sys.argv` is the list of command-line arguments: `sys.argv[0]` is the name  
  of the script, and the next items are what the user typed after it.  
- `path.suffix` is the extension, like `'.csv'`; `[1:]` removes the dot, so  
  it becomes the format name for tablib.  
- Binary formats are read and written with `'rb'` and `'wb'`, text formats  
  with `encoding='utf-8'`.

With about 40 lines, we have a converter between CSV, TSV, JSON, YAML,  
Excel, ODS, and (for output) HTML. This is where tablib shines.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `tablib.exceptions.InvalidDimensions` | A row or column has the wrong number of values | One value for each column (or each row) |
| `tablib.exceptions.UnsupportedFormat` | The format's extra is not installed, or the name is wrong | `pip install "tablib[xlsx]"` etc.; check the format name |
| `KeyError` for a column name | A typo in the header, or no headers set | Check `ds.headers` |
| `TypeError: '<' not supported between 'str' and 'int'` | Comparing CSV text with a number | Convert with `int()` / `float()` after loading |
| `'980'` sorted after `'2310'` | Numbers loaded from CSV are text | Convert the column to numbers before sorting |
| An empty line after each row in the CSV file | Missing `newline=''` on Windows | `open(..., 'w', newline='')` |
| Broken Slovak letters in the file | Missing `encoding='utf-8'` | Always give the encoding |
| `TypeError: write() argument must be str, not bytes` | Writing XLSX to a file opened with `'w'` | Use `'wb'` for `xlsx` and `ods` |
| Excel shows the whole CSV line in one column | Excel expects `;` in Slovak settings | `export('csv', delimiter=';')`, or export XLSX |
| A formatter has no effect | `print(ds)`, `cli`, and `html` ignore formatters | Check the exported CSV, JSON, or XLSX |
| Sorting gives a strange order after `add_formatter` | Sorting uses the formatted text | Sort first, add formatters last |
| `ds.wipe()` also removed the headers | `wipe` clears everything | Set the headers again |


## Summary

- A `Dataset` is a table: rows, columns, and headers.  
- Add rows with `append` and `insert`; get them with `ds[i]`, slices, or a  
  `for` loop.  
- Get a column with `ds['name']`; add one with `append_col`, also computed  
  from a function; choose columns with `subset`.  
- `ds.dict` converts the table to and from a list of dictionaries.  
- `sort` returns a new, sorted dataset.  
- `export(format)` turns the table into CSV, JSON, YAML, HTML, a terminal  
  table (`'cli'`), or Excel bytes; `load(file, format=...)` reads it back.  
- Values from CSV are always text: convert numbers after loading.  
- Filter rows with a loop over `ds.dict` and a new dataset; display the  
  result with `export('cli', tablefmt='grid')`.  
- Formatters change only the exported look; add them last.  
- A `Databook` holds several datasets, for an Excel file with several sheets.


## Exercises

1. **Statistics.** For each occupation in `employees.csv`, print the number  
   of employees and the average, minimum, and maximum salary as a `grid`  
   table.  
2. **Raise.** Give all teachers a 5 % raise, round the salaries, and save the  
   whole table as `employees_2027.xlsx`.  
3. **Seniority.** Add a dynamic column `years` with the number of full years  
   each employee has worked (use `date.fromisoformat` and the age function  
   from the date and time lesson). Display the employees who have worked for  
   at least 10 years.  
4. **Products report.** Load `products.json`, add a column `value` (price ×  
   quantity), sort by value, and export the table as an HTML file. Open it in  
   your browser.  
5. **From SQLite.** Read all cities from `cities.db` (the SQLite lesson) into  
   a Dataset, and save them as CSV, JSON, and XLSX.  
6. **To SQLite.** Read `employees.csv` and insert all employees into a new  
   SQLite table with `executemany` (the SQLite lesson).  
7. **Web table.** Write a Flask route (the Flask lesson) that shows the  
   employees from `employees.csv` as an HTML table, with an optional query  
   parameter `?city=...` that filters them.  
8. **Merge files.** Write a program that reads several CSV files with the  
   same headers and saves all their rows into one Excel file.
