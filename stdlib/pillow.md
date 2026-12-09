# Working with SQLite in Python

In this lesson we learn how to store data in a database and read it back  
using Python. We go step by step. Each step has a small, complete program  
that you can copy, run, and change.

**What you will learn**

- what a database is and what SQLite is  
- how to connect to a database from Python  
- how to create a table and insert rows  
- how to read rows back  
- how to save (commit) your changes  
- how to safely put your own values into SQL commands

**What you should already know**

- variables, lists, and tuples  
- `for` and `while` loops  
- `try` / `except`

You do not need to install anything. Everything in this lesson comes with Python.


## What is a database?

A *database* is an organized collection of data stored on disk. Instead of  
writing data into a text file line by line, we store it in *tables*.  
A table looks like a spreadsheet:

| id | name       | population |
|----|------------|------------|
| 1  | Bratislava | 432000     |
| 2  | Budapest   | 1759000    |
| 3  | Prague     | 1280000    |

- Each **column** has a name and a type of data (number, text, ...).  
- Each **row** is one record: here, one city.

We talk to a database using **SQL** (Structured Query Language). SQL is  
a separate small language for working with tables. For example:

```sql
SELECT name, population FROM cities;
```

This means: *give me the name and population of every row in the table  
`cities`*. In this lesson we write SQL commands as Python strings and  
send them to the database.


## What is SQLite?

SQLite is a small database engine. Most databases, such as PostgreSQL or  
MySQL, run as a separate *server* program that you must install and  
start. SQLite is different:

- There is **no server**. The whole database is a **single file** on your disk.  
- There is **nothing to configure**.  
- It is very **small and fast**, so it is used almost everywhere: in phones,  
  web browsers, desktop programs, and small devices.

SQLite is a great choice for learning SQL and for small and medium programs.


## The `sqlite3` module

Python talks to SQLite through the `sqlite3` module. It is part of the  
standard library, so you only need to import it:

```python
import sqlite3
```

Before we write code, let us learn five words that we will use all the time.

| Term            | Meaning |
|-----------------|---------|
| **connection**  | An open link to one database file. Created with `sqlite3.connect()`. |
| **cursor**      | An object that sends SQL commands and holds the results. Created with `con.cursor()`. |
| **query**       | An SQL command, for example `SELECT ...` or `INSERT ...`. |
| **row**         | One record returned by a query. In Python, a row is a tuple by default. |
| **transaction** | A group of changes that are saved together with `commit()` or cancelled together with `rollback()`. |

The usual workflow always has the same four parts:

1. connect to the database  
2. create a cursor  
3. execute SQL commands (and fetch results)  
4. commit changes and close the connection


## Step 1: Connect and print the SQLite version

Our first program connects to a database and asks SQLite for its version.

```python
import sqlite3

con = sqlite3.connect('cities.db')

cur = con.cursor()
cur.execute('SELECT sqlite_version()')

version = cur.fetchone()
print(f'SQLite version: {version[0]}')

con.close()
```

Let us go through it line by line.

```python
con = sqlite3.connect('cities.db')
```

We connect to the file `cities.db`. **If the file does not exist, SQLite  
creates it** (an empty database). After you run the program, you will find  
a new file `cities.db` next to your script.

```python
cur = con.cursor()
cur.execute('SELECT sqlite_version()')
```

We create a cursor and use it to run an SQL query. `sqlite_version()` is  
a function built into SQLite.

```python
version = cur.fetchone()
print(f'SQLite version: {version[0]}')
```

`fetchone` returns one row of the result. A row is a tuple, even if it  
has only one value, so we take the first item with `version[0]`.

```python
con.close()
```

When we are done, we close the connection.

```
$ python version.py
SQLite version: 3.45.1
```

Your version number may be different.

> **Tip:** The version is also available directly as `sqlite3.sqlite_version`,  
> without running any SQL.


### Handling errors

Working with files and databases can fail: the file can be locked, the  
disk can be full, or our SQL can contain a typo. All errors from the  
`sqlite3` module are of type `sqlite3.Error`, so we can catch them.

```python
import sqlite3

con = None

try:
    con = sqlite3.connect('cities.db')

    cur = con.cursor()
    cur.execute('SELECT sqlite_version()')

    version = cur.fetchone()
    print(f'SQLite version: {version[0]}')

except sqlite3.Error as e:
    print(f'Error: {e}')

finally:
    if con:
        con.close()
```

The `finally` block always runs, whether there was an error or not. That is  
where we close the connection.

Why do we write `con = None` at the top? If `sqlite3.connect` itself fails,  
the variable `con` would never be created, and `if con:` in the `finally`  
block would raise a `NameError`. Starting with `None` prevents that.

**Try it:** Change `sqlite_version()` to `sqlite_versio()` (a typo) and run  
the program. What does the error message say?


## Step 2: Create a table and insert rows

Now we create a table called `cities` and put three rows in it.

```python
import sqlite3

con = sqlite3.connect('cities.db')
cur = con.cursor()

cur.execute('DROP TABLE IF EXISTS cities')
cur.execute('CREATE TABLE cities(id INTEGER PRIMARY KEY, name TEXT, population INTEGER)')

cur.execute("INSERT INTO cities(name, population) VALUES('Bratislava', 432000)")
cur.execute("INSERT INTO cities(name, population) VALUES('Budapest', 1759000)")
cur.execute("INSERT INTO cities(name, population) VALUES('Prague', 1280000)")

con.commit()
con.close()

print('Table created')
```

There is a lot new here, so let us take it slowly.

```python
cur.execute('DROP TABLE IF EXISTS cities')
```

This deletes the table if it already exists. Without this line, the second  
run of the program would fail with `table cities already exists`. In a real  
program you would not delete your data like this, but for learning it lets  
us run the example again and again.

```python
cur.execute('CREATE TABLE cities(id INTEGER PRIMARY KEY, name TEXT, population INTEGER)')
```

We create a table with three columns:

- `id INTEGER PRIMARY KEY` — a unique number for each row. We do not fill  
  it ourselves: SQLite gives every new row the next free number automatically.  
- `name TEXT` — the name of the city.  
- `population INTEGER` — a whole number.

```python
cur.execute("INSERT INTO cities(name, population) VALUES('Bratislava', 432000)")
```

`INSERT` adds one row. We list the columns we fill (`name, population`) and  
then their values. Notice the quotes: the Python string uses double quotes  
`"..."`, so inside it we can use single quotes `'...'` for the SQL text value.

```python
con.commit()
```

**This line is very important.** When you change data (`INSERT`, `UPDATE`,  
`DELETE`), Python's `sqlite3` module starts a *transaction*. The changes  
are not saved to the file until you call `commit()`. If you close the  
connection without committing, **your changes are lost**.

**Try it:** Remove the `con.commit()` line, run the program, and then run  
the program from Step 6 to read the table. The rows are not there.  
Put the line back.


## Step 3: Let `with` commit for you

Forgetting `commit()` is a very common mistake. Python can help: a  
connection can be used in a `with` statement.

```python
import sqlite3

con = sqlite3.connect('cities.db')

with con:
    cur = con.cursor()
    cur.execute("INSERT INTO cities(name, population) VALUES('Warsaw', 1748000)")

con.close()

print('Row added')
```

When the `with` block ends:

- if everything went fine, the changes are **committed** automatically;  
- if an error happened inside the block, the changes are **rolled back**  
  (cancelled), so the database does not end up half-changed.

> **Watch out:** `with con:` does **not** close the connection. It only  
> commits or rolls back. That is why we still call `con.close()` at the end.  
> (This is different from `with open(...)` for files, which does close the file.)

From now on, we use `with con:` for every block that changes data.


## Step 4: Insert many rows with `executemany`

Writing one `INSERT` per row is tiring. Usually our data is already in  
a Python list or tuple, and we want to insert all of it at once.

```python
import sqlite3

cities = [
    ('Bratislava', 432000),
    ('Budapest', 1759000),
    ('Prague', 1280000),
    ('Warsaw', 1748000),
    ('Los Angeles', 3971000),
    ('New York', 8550000),
    ('Edinburgh', 464000),
    ('Suzhou', 4327066),
    ('Zhengzhou', 4122087),
    ('Berlin', 3671000),
]

con = sqlite3.connect('cities.db')

with con:
    cur = con.cursor()

    cur.execute('DROP TABLE IF EXISTS cities')
    cur.execute('CREATE TABLE cities(id INTEGER PRIMARY KEY, name TEXT, population INTEGER)')
    cur.executemany('INSERT INTO cities(name, population) VALUES(?, ?)', cities)

con.close()

print(f'{len(cities)} cities inserted')
```

The new part is:

```python
cur.executemany('INSERT INTO cities(name, population) VALUES(?, ?)', cities)
```

- The `?` signs are **placeholders**. They mark where the values go.  
- `executemany` runs the command once for every tuple in the list.  
  The first item of the tuple goes into the first `?`, the second  
  into the second `?`.

So this one line does the same work as ten `INSERT` lines. We will learn  
more about placeholders in Step 9.

The rest of this lesson uses this table with ten cities, so **run this  
program before you continue**.


## Step 5: Run a whole SQL script

Sometimes we have several SQL commands written together, for example in a  
`.sql` file. `executescript` runs them all at once. The commands are  
separated by semicolons `;`.

```python
import sqlite3

con = None

try:
    con = sqlite3.connect(':memory:')
    cur = con.cursor()

    cur.executescript('''
        CREATE TABLE cars(id INTEGER PRIMARY KEY, name TEXT, price INTEGER);
        INSERT INTO cars(name, price) VALUES('Audi', 52642);
        INSERT INTO cars(name, price) VALUES('Mercedes', 57127);
        INSERT INTO cars(name, price) VALUES('Skoda', 9000);
        INSERT INTO cars(name, price) VALUES('Volvo', 29000);
        INSERT INTO cars(name, price) VALUES('Bentley', 350000);
        INSERT INTO cars(name, price) VALUES('Citroen', 21000);
        INSERT INTO cars(name, price) VALUES('Hummer', 41400);
        INSERT INTO cars(name, price) VALUES('Volkswagen', 21600);
    ''')

    con.commit()

    cur.execute('SELECT COUNT(*) FROM cars')
    print(f'Number of cars: {cur.fetchone()[0]}')

except sqlite3.Error as e:
    if con:
        con.rollback()
    print(f'Error executing script: {e}')

finally:
    if con:
        con.close()
```

Two new things here:

```python
con = sqlite3.connect(':memory:')
```

`':memory:'` is a special name. It creates a database **in memory** instead  
of a file. It is very fast, but everything disappears when the connection is  
closed. This is handy for experiments and tests.

```python
con.rollback()
```

If something goes wrong, `rollback()` cancels all changes since the last  
commit. Here we call it ourselves in the `except` block.

```
$ python script.py
Number of cars: 8
```

> **Note:** `executescript` is meant for fixed SQL that you wrote yourself.  
> It does not support `?` placeholders.

**Try it:** Change `INSERT INTO cars` in one line to `INSERT INTO carz`.  
Run the program. What happens?


## Step 6: Read all rows with `fetchall`

Now we read the data back. We use the `SELECT` command.

```python
import sqlite3

con = sqlite3.connect('cities.db')
cur = con.cursor()

cur.execute('SELECT * FROM cities')
rows = cur.fetchall()

for row in rows:
    print(row)

con.close()
```

- `SELECT * FROM cities` means *all columns (`*`) of all rows*.  
- `fetchall()` returns a **list of tuples**, one tuple per row.

We do not change any data here, so we do not need `commit()` or `with con:`.

```
$ python fetch_all.py
(1, 'Bratislava', 432000)
(2, 'Budapest', 1759000)
(3, 'Prague', 1280000)
(4, 'Warsaw', 1748000)
(5, 'Los Angeles', 3971000)
(6, 'New York', 8550000)
(7, 'Edinburgh', 464000)
(8, 'Suzhou', 4327066)
(9, 'Zhengzhou', 4122087)
(10, 'Berlin', 3671000)
```

Because each row is a tuple, we can unpack it into variables:

```python
for id, name, population in rows:
    print(f'{id:>2}  {name:<12} {population:>9}')
```

### Choosing columns, filtering, and sorting

SQL can do much of the work for us. A few examples you can put into  
`cur.execute(...)`:

```sql
SELECT name FROM cities
SELECT name, population FROM cities WHERE population > 3000000
SELECT name, population FROM cities ORDER BY population DESC
```

**Try it:** Print only the names of cities with fewer than one million  
people, sorted alphabetically. (Hint: `WHERE` and `ORDER BY name`.)


## Step 7: Read rows one by one

`fetchall` loads all rows into memory at once. For a very big table, it is  
better to take rows one at a time.

```python
import sqlite3

con = sqlite3.connect('cities.db')
cur = con.cursor()

cur.execute('SELECT * FROM cities')

while True:
    row = cur.fetchone()

    if row is None:
        break

    print(row[0], row[1], row[2])

con.close()
```

`fetchone` returns the next row. When there are no more rows, it returns  
`None`, and we leave the loop with `break`.

> **Note:** We compare with `is None`, not `== None`. This is the correct  
> Python style for checking `None`.

### A shorter way

A cursor can be used directly in a `for` loop. It gives us the rows one by  
one, just like the `while` loop above, but with less code:

```python
cur.execute('SELECT * FROM cities')

for row in cur:
    print(row[0], row[1], row[2])
```

### Reading in small groups: `fetchmany`

There is also `fetchmany(size)`, which returns up to `size` rows at a time.  
It returns an empty list when there is nothing left.

```python
cur.execute('SELECT name FROM cities')

print(cur.fetchmany(3))   # first three rows
print(cur.fetchmany(3))   # next three rows
```


## Step 8: Access columns by name

`row[1]` is not very readable. Which column is number 1? We can ask SQLite  
to return rows where columns can also be accessed **by name**.

```python
import sqlite3

con = sqlite3.connect('cities.db')
con.row_factory = sqlite3.Row

cur = con.cursor()
cur.execute('SELECT * FROM cities')

rows = cur.fetchall()

for row in rows:
    print(f"{row['id']} {row['name']} {row['population']}")

con.close()
```

The key line is:

```python
con.row_factory = sqlite3.Row
```

It must come **before** we create the cursor. Now every row is a  
`sqlite3.Row` object. It works like a tuple (`row[1]` still works), but we  
can also write `row['name']`. You can see the column names with  
`row.keys()`.

> **Note:** A `sqlite3.Row` is not a real dictionary. If you need one,  
> convert it with `dict(row)`.


## Step 9: Put your own values into SQL safely

Very often the values in our SQL come from the user or from a variable.  
It is tempting to build the SQL string with an f-string. **Do not do it.**  
Let us see why.

```python
import sqlite3

con = sqlite3.connect('cities.db')
cur = con.cursor()

name = input('City name: ')

# WRONG - never build SQL from user input like this
sql = f"SELECT * FROM cities WHERE name = '{name}'"
print(sql)

cur.execute(sql)
print(cur.fetchall())

con.close()
```

Run it and type `Prague`. You get one row. Now run it again and type this  
exactly:

```
x' OR '1'='1
```

The program prints:

```
SELECT * FROM cities WHERE name = 'x' OR '1'='1'
```

and returns **every row** in the table. The text the user typed changed the  
meaning of our SQL command. This is called **SQL injection**, and it is one  
of the most common security problems in real programs. A malicious user could  
also read or destroy data this way.

### The right way: placeholders

Instead, we put a `?` in the SQL and pass the values separately as a tuple.  
The `sqlite3` module then inserts them safely: a value is always treated as  
data, never as part of the SQL command.

```python
import sqlite3

name = 'Bratislava'
population = 432001

con = sqlite3.connect('cities.db')

with con:
    cur = con.cursor()
    cur.execute('UPDATE cities SET population = ? WHERE name = ?', (population, name))
    print(f'Number of rows updated: {cur.rowcount}')

con.close()
```

- The first `?` gets the first item of the tuple (`population`),  
  the second `?` gets the second item (`name`).  
- `UPDATE` changes data, so we use `with con:` to commit.  
- `cur.rowcount` tells us how many rows were changed.

```
$ python update.py
Number of rows updated: 1
```

> **Watch out:** Even if there is only one value, you must pass a tuple.  
> A tuple with one item needs a trailing comma: `(name,)`.  
>  
> ```python  
> cur.execute('SELECT * FROM cities WHERE name = ?', (name,))  
> ```

**Try it:** Fix the "WRONG" program above so that it uses a `?` placeholder.  
Type `x' OR '1'='1` again. Now you should get an empty list.


## Step 10: Named placeholders

With many values, it is easy to mix up the order of the `?` signs.  
**Named placeholders** solve this. We write `:name` in the SQL and pass a  
dictionary.

```python
import sqlite3

uid = 2

con = sqlite3.connect('cities.db')
cur = con.cursor()

cur.execute('SELECT name, population FROM cities WHERE id = :id', {'id': uid})
row = cur.fetchone()

print(row[0], row[1])

con.close()
```

The placeholder `:id` takes its value from the dictionary key `'id'`.

```
$ python named.py
Budapest 1759000
```

**Try it:** Change `uid` to `99`. There is no such row. What does `fetchone`  
return now, and why does the `print` line fail? Add an `if` that prints  
`City not found` instead.


## Step 11: List all tables in a database

SQLite keeps information about its own tables in a special table called  
`sqlite_master`. We can query it like any other table.

```python
import sqlite3

con = sqlite3.connect('cities.db')
cur = con.cursor()

cur.execute("SELECT name FROM sqlite_master WHERE type = 'table'")

for row in cur:
    print(row[0])

con.close()
```

```
$ python list_tables.py
cities
```

This is useful when you open a database file and do not know what is inside.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| My inserted rows are gone | No `commit()` | Call `con.commit()` or use `with con:` |
| `table cities already exists` | Running `CREATE TABLE` twice | Use `CREATE TABLE IF NOT EXISTS` (or `DROP TABLE IF EXISTS` while learning) |
| `no such table: cities` | Wrong file name, or the table was never created | Check the name in `connect()`; run Step 4 |
| `Incorrect number of bindings supplied` | Passing `name` instead of `(name,)` | Always pass a tuple, even for one value |
| `TypeError: 'NoneType' object is not subscriptable` | `fetchone()` found no row | Check `if row is None:` before using it |
| `database is locked` | Another program has the file open | Close other programs (e.g. a DB browser) |

Remember also that `with con:` commits, but **does not close** the connection.


## Summary

- SQLite stores a whole database in one file. No server is needed.  
- `sqlite3.connect('file.db')` opens (or creates) a database.  
- A cursor runs SQL with `execute`, `executemany`, and `executescript`.  
- Read results with `fetchone`, `fetchall`, `fetchmany`, or a `for` loop.  
- Changes are saved only after `commit()`. `with con:` commits for you  
  or rolls back on error.  
- Always close the connection with `con.close()`.  
- **Never** build SQL with f-strings from outside data. Use `?` or `:name`  
  placeholders.


## Exercises

1. Create a database `library.db` with a table `books` that has the columns  
   `id`, `title`, `author`, and `year`. Insert at least five books using  
   `executemany`.  
2. Print all books, one per line, in the form `Title (Year) by Author`.  
   Use `sqlite3.Row` and column names.  
3. Print only the books written after the year 2000, sorted by year.  
4. Ask the user for an author name with `input()` and print all books by  
   that author. Use a placeholder.  
5. Ask the user for a book `id` and a new year, and update that book.  
   Print how many rows were updated. What happens if the `id` does not exist?
