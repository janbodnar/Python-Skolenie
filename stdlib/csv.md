# The csv module

In this article we learn how to read and write CSV files in Python with the  
built-in `csv` module. We start with a tiny file of numbers and gradually work  
our way to real data sets, dictionaries, quoting, dialects, and generating  
test data.  

## What is CSV

CSV (Comma Separated Values) is a simple text format for tabular data. It is  
one of the most common formats for exchanging data between spreadsheets,  
databases, and programs. Here is a small CSV file:  

```
name,city,age
John,Bratislava,34
Jane,Prague,28
```

Each line is a *record* (a row of a table). Each record consists of *fields*  
(columns), separated by commas. The first line often contains the names of the  
columns; it is called the *header*.  

Because CSV is plain text, we can open it in any text editor. And because it  
is so simple, it comes in many variants: some files use semicolons or tabs  
instead of commas, some put every value in quotes, and line endings differ  
between operating systems.  

## Why not just split the lines

It is tempting to read a CSV file line by line and split each line at the  
commas. This works for simple files, but it breaks as soon as a value contains  
a comma itself. Let us look at the `customers.csv` file:  

```
$ cat customers.csv
name,city,note
John Doe,"Bratislava, Slovakia",regular customer
Jane Smith,Prague,"said ""hello"""
```

The city `Bratislava, Slovakia` contains a comma, so it is wrapped in double  
quotes. The note `said "hello"` contains quotes, so the quotes are doubled and  
the whole value is quoted. These are the standard CSV rules.  

```python
import csv

with open('customers.csv', encoding='utf-8') as f:
    for line in f:
        print(line.strip().split(','))

print('-----')

with open('customers.csv', newline='', encoding='utf-8') as f:
    for row in csv.reader(f):
        print(row)
```

We read the file twice: first with `split`, then with the `csv` module.  

```
$ ./split_problem.py
['name', 'city', 'note']
['John Doe', '"Bratislava', ' Slovakia"', 'regular customer']
['Jane Smith', 'Prague', '"said ""hello"""']
-----
['name', 'city', 'note']
['John Doe', 'Bratislava, Slovakia', 'regular customer']
['Jane Smith', 'Prague', 'said "hello"']
```

The `split` method cut the city into two fields and left the quotes in place.  
The `csv` module understands the quoting rules and gives us the correct  
values. This is the reason to always use the `csv` module for CSV data.  

## Overview of the csv module

The following table lists the most important parts of the module.  

| Name | Description |
|---|---|
| `csv.reader` | returns a reader object that iterates over the rows of a CSV file |
| `csv.writer` | returns a writer object that writes rows into a CSV file |
| `csv.DictReader` | a reader that returns each row as a dictionary |
| `csv.DictWriter` | a writer that writes dictionaries as rows |
| `csv.Sniffer` | guesses the format of a CSV file |
| `csv.register_dialect` | registers a named set of formatting options |
| `csv.unregister_dialect` | removes a registered dialect |
| `csv.get_dialect` | returns the dialect with the given name |
| `csv.list_dialects` | returns the names of all registered dialects |
| `csv.field_size_limit` | returns or sets the maximum field size the parser allows |

The `csv` module is part of the standard library; there is nothing to install.  

## The data files

The examples in this article use these files. The small ones are listed in  
full in the text; the larger ones (`products.csv`, `users.csv`, and  
`titanic.csv`) are in the `data` directory of the repository. Run the examples  
in the directory where the files are located.  

| File | Content |
|---|---|
| `numbers.csv` | three rows of numbers |
| `items.csv` | words separated with `\|` |
| `values.csv` | a header and two rows, with spaces after commas |
| `customers.csv` | values with commas and quotes |
| `fruits.csv` | semicolon-separated, decimal commas |
| `products.csv` | 77 products with categories, prices, and stock |
| `users.csv` | 1000 users with salaries |
| `titanic.csv` | 891 passengers of the Titanic |

## Opening CSV files

In all examples, we open the files with the `newline=''` option:  

```python
with open('numbers.csv', newline='') as f:
```

CSV has its own rules for line endings, and a value inside quotes may even  
contain a newline. With `newline=''`, Python passes the line endings to the  
`csv` module untouched and lets it do the work. Without this option, written  
files can end up with empty lines between rows on Windows.  

For files with non-English characters, we also specify the encoding, for  
example `encoding='utf-8'`.  

## Reading a CSV file

The `csv.reader` function returns a reader object. When we loop over it, we  
get the rows of the file one by one.  

```
$ cat numbers.csv
16,6,4,12,81
11,12,11,13,12
4,3,2,1,5
```

The `numbers.csv` file contains three rows of numbers.  

```python
import csv

with open('numbers.csv', newline='') as f:

    reader = csv.reader(f)

    for row in reader:
        print(row)
```

We open the file, create a reader, and print each row.  

```
$ ./read_numbers.py
['16', '6', '4', '12', '81']
['11', '12', '11', '13', '12']
['4', '3', '2', '1', '5']
```

Each row is a Python list. Notice the quotes around the numbers: the values  
are strings, not integers. The `csv` module never guesses data types; a CSV  
file is just text.  

A row is an ordinary list, so we can loop over its fields with a second, inner  
loop.  

```python
import csv

with open('numbers.csv', newline='') as f:

    reader = csv.reader(f)

    for row in reader:
        for e in row:
            print(e, end=' ')
        print()
```

The outer loop goes over the rows, the inner loop over the fields of one row.  
The `end=' '` option prints a space instead of a newline after each value; the  
empty `print` ends the line after each row.  

```
$ ./read_numbers2.py
16 6 4 12 81
11 12 11 13 12
4 3 2 1 5
```

## Converting values

Since all values are strings, we must convert them before doing any  
arithmetic.  

```python
import csv

with open('numbers.csv', newline='') as f:

    for row in csv.reader(f):

        vals = [int(e) for e in row]
        print(vals, 'sum:', sum(vals))
```

The list comprehension converts each field to an integer. Now we can sum the  
values in each row.  

```
$ ./sum_numbers.py
[16, 6, 4, 12, 81] sum: 119
[11, 12, 11, 13, 12] sum: 59
[4, 3, 2, 1, 5] sum: 15
```

Without the conversion, `sum` would fail, because strings cannot be added to  
numbers.  

## Skipping the header

Most CSV files start with a header. The reader treats it as an ordinary row,  
so we must skip it ourselves. Let us look at the beginning of the  
`products.csv` file.  

```
$ head -4 products.csv
id,product_name,category,unit_price,units_in_stock
1,Chai,Beverages,18.0,39
2,Chang,Beverages,19.0,17
3,Aniseed Syrup,Condiments,10.0,13
```

The following program prints the products that are out of stock.  

```python
import csv

with open('products.csv', newline='', encoding='utf-8') as f:

    reader = csv.reader(f)
    header = next(reader)

    print(header)

    for row in reader:
        if int(row[4]) == 0:
            print(row[1])
```

The built-in `next` function takes the next row from the reader. We call it  
once, before the loop, so the loop starts with the second line.  

```python
if int(row[4]) == 0:
    print(row[1])
```

The stock is in the fifth column (index 4) and the product name in the second  
one (index 1).  

```
$ ./read_header.py
['id', 'product_name', 'category', 'unit_price', 'units_in_stock']
Chef Anton's Gumbo Mix
Alice Mutton
Thüringer Rostbratwurst
Gorgonzola Telino
Perth Pasties
```

Using numeric indexes such as `row[4]` makes the code hard to read. Later we  
see how `DictReader` lets us use column names instead.  

## Using a different delimiter

Not all CSV files use commas. The character that separates the fields is  
called the *delimiter*, and we set it with the `delimiter` option.  

```
$ cat items.csv
pen|cup|bottle
chair|book|tablet
```

The `items.csv` file uses the `|` character.  

```python
import csv

with open('items.csv', newline='') as f:

    reader = csv.reader(f, delimiter='|')

    for row in reader:
        print(row)
```

We pass `delimiter='|'` to the reader.  

```
$ ./read_delimiter.py
['pen', 'cup', 'bottle']
['chair', 'book', 'tablet']
```

In Slovakia, Czechia, Germany, and many other countries, the comma is used as  
the decimal point. Spreadsheets in these countries therefore export CSV files  
with semicolons.  

```
$ cat fruits.csv
name;price;qty
Apple;0,5;10
Pear;0,75;4
Plum;1,2;7
```

The prices use decimal commas.  

```python
import csv

with open('fruits.csv', newline='') as f:

    reader = csv.reader(f, delimiter=';')
    next(reader)

    total = 0

    for name, price, qty in reader:

        price = float(price.replace(',', '.'))
        qty = int(qty)
        total += price * qty

        print(f'{name:6} {price:5.2f} x {qty}')

print('Total:', total)
```

We compute the total price of all fruits.  

```python
for name, price, qty in reader:
```

Each row has exactly three values, so we can unpack them into three variables  
directly in the `for` statement. This is much more readable than `row[0]`,  
`row[1]`, and `row[2]`.  

```python
price = float(price.replace(',', '.'))
```

The `float` function does not understand decimal commas, so we replace the  
comma with a dot first.  

```
$ ./read_fruits.py
Apple   0.50 x 10
Pear    0.75 x 4
Plum    1.20 x 7
Total: 16.4
```

## Quoted fields in real data

Real data sets often contain commas inside values. The `titanic.csv` file  
lists the passengers of the Titanic, and the passenger names have the form  
`Surname, Title. First names`:  

```
$ head -3 titanic.csv
PassengerId,Survived,Pclass,Name,Sex,Age,SibSp,Parch,Ticket,Fare,Cabin,Embarked
1,0,3,"Braund, Mr. Owen Harris",male,22,1,0,A/5 21171,7.25,,S
2,1,1,"Cumings, Mrs. John Bradley (Florence Briggs Thayer)",female,38,1,0,PC 17599,71.2833,C85,C
```

The names are quoted, so the `csv` module reads them correctly as one field.  

```python
import csv

with open('titanic.csv', newline='') as f:

    reader = csv.reader(f)
    next(reader)

    for row in list(reader)[:5]:
        print(row[3])
```

We print the names of the first five passengers. The `list` function reads all  
rows into a list, and the slice `[:5]` takes the first five of them.  

```
$ ./titanic.py
Braund, Mr. Owen Harris
Cumings, Mrs. John Bradley (Florence Briggs Thayer)
Heikkinen, Miss. Laina
Futrelle, Mrs. Jacques Heath (Lily May Peel)
Allen, Mr. William Henry
```

Notice also the two commas in a row (`,,`) in the first data line. They denote  
an empty field; this passenger has no cabin number. The reader returns an  
empty string for it.  

## Reading rows as dictionaries

The `csv.DictReader` class works like a regular reader, but it returns each  
row as a dictionary. The keys are taken from the header, so we do not have to  
skip it, and we can access the values by column name.  

```
$ cat values.csv
min, avg, max
1, 5.5, 10
2, 3.5, 5
```

The `values.csv` file has a header. Notice that there is a space after each  
comma.  

```python
import csv

with open('values.csv', newline='') as f:

    reader = csv.DictReader(f)

    for row in reader:
        print(row)
```

We print each row as a dictionary.  

```
$ ./read_dict.py
{'min': '1', ' avg': ' 5.5', ' max': ' 10'}
{'min': '2', ' avg': ' 3.5', ' max': ' 5'}
```

The spaces have become part of the keys and values: the key is `' avg'`, not  
`'avg'`. An attempt to read `row['avg']` would raise a `KeyError`. CSV treats  
every character between the delimiters as data, spaces included.  

The `skipinitialspace=True` option tells the reader to ignore spaces that  
follow a delimiter.  

```python
import csv

with open('values.csv', newline='') as f:

    reader = csv.DictReader(f, skipinitialspace=True)

    for row in reader:
        print(row)
        print(row['min'], row['avg'], row['max'])
```

Now the keys are clean and we can access the values by name.  

```
$ ./read_dict2.py
{'min': '1', 'avg': '5.5', 'max': '10'}
1 5.5 10
{'min': '2', 'avg': '3.5', 'max': '5'}
2 3.5 5
```

If a file has no header, we can give the column names ourselves with the  
`fieldnames` option, for example  
`csv.DictReader(f, fieldnames=['a', 'b', 'c'])`.  

## Analyzing data with DictReader

With column names, data analysis becomes readable. The following program  
computes the survival rate of men and women on the Titanic.  

```python
import csv

total = {'male': 0, 'female': 0}
survived = {'male': 0, 'female': 0}

with open('titanic.csv', newline='') as f:

    for row in csv.DictReader(f):

        sex = row['Sex']
        total[sex] += 1

        if row['Survived'] == '1':
            survived[sex] += 1

for sex in total:
    rate = survived[sex] / total[sex]
    print(f'{sex:6} {survived[sex]:3} of {total[sex]:3} survived ({rate:.0%})')
```

We use two dictionaries as counters: one for all passengers and one for the  
survivors.  

```python
if row['Survived'] == '1':
```

The value is the string `'1'`, not the number 1. Comparing it with the number  
would always be `False`, which is a common beginner mistake.  

```python
print(f'{sex:6} {survived[sex]:3} of {total[sex]:3} survived ({rate:.0%})')
```

The `.0%` format multiplies the number by 100 and adds a percent sign.  

```
$ ./titanic_stats.py
male   109 of 577 survived (19%)
female 233 of 314 survived (74%)
```

The data confirms the "women and children first" rule of the evacuation.  

In the next example, we compute the total value of goods in stock for each  
product category.  

```python
import csv
from collections import defaultdict

stock_value = defaultdict(float)

with open('products.csv', newline='', encoding='utf-8') as f:

    for row in csv.DictReader(f):

        value = float(row['unit_price']) * int(row['units_in_stock'])
        stock_value[row['category']] += value

for category, value in sorted(stock_value.items(), key=lambda e: e[1],
                              reverse=True):
    print(f'{category:15} {value:10.2f}')
```

The value of a product in stock is its unit price times the number of units.  

```python
stock_value = defaultdict(float)
```

A `defaultdict` is a dictionary which creates missing keys automatically. When  
we add to a category we have not seen yet, it starts at `0.0`.  

```python
for category, value in sorted(stock_value.items(), key=lambda e: e[1],
                              reverse=True):
```

We sort the categories by value, from the highest to the lowest.  

```
$ ./products_stats.py
Seafood           13010.35
Beverages         12480.25
Condiments        12023.55
Dairy Products    11271.20
Confections       10392.20
Meat/Poultry       5729.45
Grains/Cereals     5594.50
Produce            3549.35
```

For smaller files, it is often convenient to load all rows into a list first.  

```python
import csv

with open('users.csv', newline='') as f:
    users = list(csv.DictReader(f))

print('Users:', len(users))

users.sort(key=lambda u: int(u['salary']), reverse=True)

for user in users[:3]:
    print(user['first_name'], user['last_name'], user['salary'])
```

We read all users into a list of dictionaries, sort them by salary, and print  
the three best-paid ones.  

```python
users.sort(key=lambda u: int(u['salary']), reverse=True)
```

We must convert the salary to an integer for sorting. As strings, `'9000'`  
would be greater than `'10000'`, because the character `9` comes after `1`.  

```
$ ./users_top.py
Users: 1000
Anthony Fletcher 99945
Timothy Rios 99934
Benjamin Harmon 99933
```

## Writing CSV files

The `csv.writer` function returns a writer object, which converts our data  
into CSV lines and writes them to a file.  

```python
import csv

nums = [[1, 2, 3, 4, 5, 6], [7, 8, 9, 10, 11, 12]]

with open('numbers2.csv', 'w', newline='') as f:

    writer = csv.writer(f)

    for row in nums:
        writer.writerow(row)
```

We open the file for writing with the `'w'` mode. The `writerow` method writes  
one row, given as a list or a tuple.  

```
$ cat numbers2.csv
1,2,3,4,5,6
7,8,9,10,11,12
```

Unlike the reader, the writer accepts numbers and converts them to strings  
automatically.  

Instead of writing the rows one by one, we can write all of them at once with  
the `writerows` method.  

```python
import csv

nums = [[1, 2, 3], [7, 8, 9], [10, 11, 12]]

with open('numbers3.csv', 'w', newline='') as f:

    writer = csv.writer(f)
    writer.writerows(nums)
```

The `writerows` method takes a list of rows.  

```
$ cat numbers3.csv
1,2,3
7,8,9
10,11,12
```

> **Note:** by default, the writer ends lines with `\r\n`, the Windows line  
> ending, on every system. This is what the CSV standard prescribes, and all  
> programs can read it. If you need Unix line endings, pass  
> `lineterminator='\n'` to the writer.  

## Automatic quoting

When we write a value that contains the delimiter or a quote, the writer adds  
the quotes for us.  

```python
import csv

rows = [
    ['name', 'city', 'note'],
    ['John Doe', 'Bratislava, Slovakia', 'regular customer'],
    ['Jane Smith', 'Prague', 'said "hello"'],
]

with open('customers2.csv', 'w', newline='', encoding='utf-8') as f:

    writer = csv.writer(f)
    writer.writerows(rows)
```

We write the same data as in the `customers.csv` file.  

```
$ cat customers2.csv
name,city,note
John Doe,"Bratislava, Slovakia",regular customer
Jane Smith,Prague,"said ""hello"""
```

The output is identical to the file we read at the beginning. Reading and  
writing are symmetric: whatever the writer writes, the reader reads back  
correctly.  

The `quoting` option controls when values are quoted. To see the differences  
quickly, we write to the standard output instead of a file; `sys.stdout`  
behaves like a file opened for writing.  

```python
import csv
import sys

rows = [['pen', 3, 1.5], ['cup', 10, 4.25]]

print('QUOTE_MINIMAL')
csv.writer(sys.stdout).writerows(rows)

print('QUOTE_ALL')
csv.writer(sys.stdout, quoting=csv.QUOTE_ALL).writerows(rows)

print('QUOTE_NONNUMERIC')
csv.writer(sys.stdout, quoting=csv.QUOTE_NONNUMERIC).writerows(rows)
```

`QUOTE_MINIMAL` is the default; it quotes only where necessary. `QUOTE_ALL`  
quotes everything. `QUOTE_NONNUMERIC` quotes everything except numbers.  

```
$ ./write_quote_all.py
QUOTE_MINIMAL
pen,3,1.5
cup,10,4.25
QUOTE_ALL
"pen","3","1.5"
"cup","10","4.25"
QUOTE_NONNUMERIC
"pen",3,1.5
"cup",10,4.25
```

`QUOTE_NONNUMERIC` has a useful counterpart in the reader: it converts all  
unquoted values to floats.  

```python
import csv

with open('stock.csv', 'w', newline='') as f:
    writer = csv.writer(f, quoting=csv.QUOTE_NONNUMERIC)
    writer.writerows([['pen', 3, 1.5], ['cup', 10, 4.25]])

with open('stock.csv', newline='') as f:
    for row in csv.reader(f, quoting=csv.QUOTE_NONNUMERIC):
        print(row)
```

We write the data with `QUOTE_NONNUMERIC` and read it back with the same  
option.  

```
$ ./read_nonnumeric.py
['pen', 3.0, 1.5]
['cup', 10.0, 4.25]
```

The numbers come back as numbers, without manual conversion. Note that they  
are all floats; the integer 3 has become `3.0`.  

## Writing dictionaries

The `csv.DictWriter` class writes dictionaries as rows. The `fieldnames`  
option is a list of keys; it determines which values are written and in which  
order.  

```python
import csv

users = [
    {'first_name': 'John', 'last_name': 'Smith'},
    {'first_name': 'Robert', 'last_name': 'Brown'},
    {'first_name': 'Julia', 'last_name': 'Griffin'},
]

with open('names.csv', 'w', newline='') as f:

    fieldnames = ['first_name', 'last_name']
    writer = csv.DictWriter(f, fieldnames=fieldnames)

    writer.writeheader()
    writer.writerows(users)
```

We have a list of users; each user is a dictionary.  

```python
writer = csv.DictWriter(f, fieldnames=fieldnames)
```

A new `DictWriter` is created. The column names are passed to the `fieldnames`  
parameter.  

```python
writer.writeheader()
```

The `writeheader` method writes the header line with the column names. The  
`DictWriter` does not write it automatically.  

```python
writer.writerows(users)
```

The `writerows` method writes all dictionaries; `writerow` would write a  
single one.  

```
$ cat names.csv
first_name,last_name
John,Smith
Robert,Brown
Julia,Griffin
```

If a dictionary contains a key that is not in `fieldnames`, the writer raises  
a `ValueError`. A missing key is written as an empty field.  

## Dialects

A *dialect* is a named group of formatting options: delimiter, quote  
character, line ending, and so on. Instead of repeating the same options in  
every reader and writer, we register them once under a name.  

```python
import csv

csv.register_dialect('hashes', delimiter='#')

print(csv.list_dialects())

with open('items3.csv', 'w', newline='') as f:

    writer = csv.writer(f, dialect='hashes')
    writer.writerow(('pens', 4))
    writer.writerow(('plates', 2))
    writer.writerow(('bottles', 4))
    writer.writerow(('cups', 1))

with open('items3.csv', newline='') as f:

    for row in csv.reader(f, dialect='hashes'):
        print(row)
```

We register a dialect called `hashes`, which uses the `#` character as the  
delimiter. Then we use it to write a file and to read it back.  

```python
print(csv.list_dialects())
```

The `list_dialects` function returns the names of all known dialects.  

```
$ ./dialect.py
['excel', 'excel-tab', 'unix', 'hashes']
['pens', '4']
['plates', '2']
['bottles', '4']
['cups', '1']
```

Python has three built-in dialects. `excel` is the default: commas, minimal  
quoting, and `\r\n` line endings. `excel-tab` uses tabs as delimiters. `unix`  
uses `\n` line endings and quotes all values.  

```
$ cat items3.csv
pens#4
plates#2
bottles#4
cups#1
```

## Detecting the format

When we get a CSV file from someone else, we may not know its delimiter. The  
`csv.Sniffer` class tries to guess the format from a sample of the file.  

```python
import csv

for fname in ['numbers.csv', 'items.csv', 'fruits.csv']:

    with open(fname, newline='') as f:

        sample = f.read(1024)
        dialect = csv.Sniffer().sniff(sample, delimiters=',;|#\t')
        has_header = csv.Sniffer().has_header(sample)

        f.seek(0)
        rows = list(csv.reader(f, dialect))

    print(f'{fname:12} delimiter={dialect.delimiter!r} '
          f'header={has_header} first row={rows[0]}')
```

We examine three files with different delimiters.  

```python
sample = f.read(1024)
dialect = csv.Sniffer().sniff(sample, delimiters=',;|#\t')
```

We read the first 1024 characters and let the sniffer analyze them. The  
`delimiters` option lists the characters the sniffer should consider. The  
result is a dialect, which we can pass to a reader.  

```python
has_header = csv.Sniffer().has_header(sample)
```

The `has_header` method guesses whether the first row is a header.  

```python
f.seek(0)
```

We have already read part of the file, so we move back to its beginning before  
creating the reader.  

```
$ ./sniffer.py
numbers.csv  delimiter=',' header=False first row=['16', '6', '4', '12', '81']
items.csv    delimiter='|' header=True first row=['pen', 'cup', 'bottle']
fruits.csv   delimiter=';' header=True first row=['name', 'price', 'qty']
```

All delimiters were detected correctly. The header detection, however, is  
wrong for `items.csv`: the file has no header. The sniffer only makes an  
educated guess, and with small files that contain only text it is easily  
fooled. Use it for exploring unknown files, but specify the format explicitly  
in your programs when you know it.  

## CSV files for Excel

Microsoft Excel has two habits that cause trouble with CSV files. In countries  
that use the decimal comma, it expects semicolons as delimiters. And it does  
not recognize UTF-8 unless the file starts with a special marker, the *byte  
order mark* (BOM); without it, Slovak characters are garbled.  

```python
import csv

rows = [['mesto', 'obyvatelia'], ['Košice', 229040], ['Žilina', 80810]]

with open('mesta.csv', 'w', newline='', encoding='utf-8-sig') as f:
    csv.writer(f, delimiter=';').writerows(rows)

with open('mesta.csv', 'rb') as f:
    print(f.read(12))

with open('mesta.csv', newline='', encoding='utf-8-sig') as f:
    for row in csv.reader(f, delimiter=';'):
        print(row)
```

The `utf-8-sig` encoding writes the BOM at the beginning of the file. When  
reading, it removes the BOM again.  

```python
with open('mesta.csv', 'rb') as f:
    print(f.read(12))
```

To see the BOM, we open the file in binary mode and print its first bytes.  

```
$ ./excel_csv.py
b'\xef\xbb\xbfmesto;oby'
['mesto', 'obyvatelia']
['Košice', '229040']
['Žilina', '80810']
```

The three bytes `\xef\xbb\xbf` are the BOM. If you read such a file with plain  
`utf-8`, the BOM ends up at the start of the first column name, and  
`row['mesto']` raises a `KeyError`. When reading CSV files exported from  
Excel, `utf-8-sig` is the safe choice; it works for files with and without the  
BOM.  

## Converting CSV to JSON

CSV and JSON are often used side by side. Combining the `csv` and `json`  
modules, we can convert one format to the other in a few lines.  

```python
import csv
import json

with open('products.csv', newline='', encoding='utf-8') as f:

    products = []

    for row in csv.DictReader(f):

        row['id'] = int(row['id'])
        row['unit_price'] = float(row['unit_price'])
        row['units_in_stock'] = int(row['units_in_stock'])
        products.append(row)

with open('products_out.json', 'w', encoding='utf-8') as f:
    json.dump(products, f, indent=2, ensure_ascii=False)

print(json.dumps(products[:2], indent=2, ensure_ascii=False))
```

The rows from `DictReader` are dictionaries, which map directly to JSON  
objects. Before writing, we convert the numeric columns, so that they are  
numbers in JSON and not strings.  

```python
json.dump(products, f, indent=2, ensure_ascii=False)
```

The `indent` option makes the output readable. With `ensure_ascii=False`,  
characters such as `ü` in *Thüringer* are written as they are, instead of as  
`ü` escape sequences.  

```
$ ./csv2json.py
[
  {
    "id": 1,
    "product_name": "Chai",
    "category": "Beverages",
    "unit_price": 18.0,
    "units_in_stock": 39
  },
  {
    "id": 2,
    "product_name": "Chang",
    "category": "Beverages",
    "unit_price": 19.0,
    "units_in_stock": 17
  }
]
```

## Generating fake CSV data

To test a program, we often need a larger amount of realistic data. The  
third-party `faker` library generates fake names, addresses, jobs, and much  
more.  

```
$ pip install faker
```

In the next example, we create a CSV file with 100 fake users.  

```python
import csv

from faker import Faker

faker = Faker()
Faker.seed(42)

with open('fake_users.csv', 'w', newline='', encoding='utf-8') as f:

    fieldnames = ['id', 'first_name', 'last_name', 'occupation']
    writer = csv.DictWriter(f, fieldnames=fieldnames)

    writer.writeheader()

    for i in range(1, 101):

        writer.writerow({
            'id': i,
            'first_name': faker.first_name(),
            'last_name': faker.last_name(),
            'occupation': faker.job(),
        })
```

Each call to `faker.first_name`, `faker.last_name`, or `faker.job` returns a  
new random value.  

```python
Faker.seed(42)
```

Setting a seed makes the data reproducible: every run produces the same users.  
This is handy for tests. Remove the line if you want different data each time.  

```
$ head -5 fake_users.csv
id,first_name,last_name,occupation
1,Danielle,Johnson,Haematologist
2,John,Taylor,"Civil engineer, consulting"
3,Erica,Mcclain,Chartered loss adjuster
4,Brittany,Johnson,Chief Financial Officer
```

The job of the second user contains a comma, and the writer quoted it  
automatically.  

Faker supports many languages. We pass a locale name to the constructor.  

```python
from faker import Faker

faker = Faker('sk_SK')
Faker.seed(7)

for _ in range(3):
    print(faker.name(), '|', faker.city(), '|', faker.phone_number())
```

We generate Slovak names, towns, and phone numbers.  

```
$ ./fake_data_sk.py
Boris Konôpka | Čekovce | +421 944 159 083
Ladislav Krajčo | Klubina | 00421 38 609 1390
Juliana Brunovská | Breznica | +421 944 246 281
```

## Summary

| Task | Code |
|---|---|
| Open a file for the csv module | `open(name, newline='', encoding='utf-8')` |
| Read rows as lists | `csv.reader(f)` |
| Skip the header | `next(reader)` |
| Read rows as dictionaries | `csv.DictReader(f)` |
| Ignore spaces after delimiters | `skipinitialspace=True` |
| Use another delimiter | `delimiter=';'` |
| Write one row / many rows | `writer.writerow(row)` / `writer.writerows(rows)` |
| Write dictionaries | `csv.DictWriter(f, fieldnames=[...])` |
| Write the header | `writer.writeheader()` |
| Quote all values | `quoting=csv.QUOTE_ALL` |
| Guess the format | `csv.Sniffer().sniff(sample)` |
| CSV for Excel | `encoding='utf-8-sig'`, `delimiter=';'` |

In this article we have read and written CSV files with the `csv` module. We  
have learned why the module is better than splitting lines, how to work with  
headers, delimiters, quoting, and dialects, and how to analyze real data sets  
with `DictReader`. Remember that the module returns all values as strings;  
converting them to the right types is our job.
