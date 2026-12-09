# Files and folders in Python

In this lesson, we learn how to work with files and folders. We read and write text  
files, list and filter the files in a folder, and create, copy, move, and delete  
files. At the end, we pack files into zip archives. We use three modules from the  
standard library: `pathlib`, `shutil`, and `zipfile`.

Almost every data analysis starts with a file. Before we can compute anything, we have  
to find the file, read it, and later save the results. The skills from this lesson  
come back in every lesson that follows.

## Why pathlib

Python can work with files in two ways. The older way treats a path as a plain string.  
We open files with the built-in `open` function and use functions from the `os`,  
`os.path`, and `glob` modules for everything else: joining paths, checking whether a  
file exists, listing a folder. The newer way, available since Python 3.4, is the  
`Path` object from the `pathlib` module.

A `Path` knows that it is a path, not just text. It has everything in one place:

- Paths are joined with `/`, and Python uses the right separator for Windows, Linux,  
  or macOS.
- Parts of a path are attributes: `p.name`, `p.suffix`, `p.parent`.
- Checks and actions are methods: `p.exists()`, `p.mkdir()`, `p.glob('*.txt')`,  
  `p.unlink()`.
- `p.read_text()` and `p.write_text()` read or write a whole file in one line. They  
  open the file and close it again for us, so we cannot forget to close it.

In this lesson, we use `pathlib` for paths and for simple reading and writing. We  
still need `open` when we read a large file line by line, append to a file, or write  
it piece by piece. The section [Path or open?](#path-or-open) compares the two in  
detail and explains why closing a file matters. At the end of the lesson, a table  
matches the older `os.path` functions to `pathlib`, because you will meet them in many  
programs.

## Preparing the test data

All examples in this lesson work with a small folder called `data`. Create a new,  
empty folder for this lesson, save the following program in it, and run it once.

```python
# make_data.py

from pathlib import Path

data = Path('data')
(data / 'reports').mkdir(parents=True, exist_ok=True)
(data / 'images').mkdir(exist_ok=True)

(data / 'notes.txt').write_text('Buy milk\nCall Peter\nFinish the report\n',
                                encoding='utf-8')
(data / 'cities.txt').write_text('Bratislava\nKošice\nŽilina\nPrešov\n',
                                 encoding='utf-8')
(data / 'sales.csv').write_text('month,amount\njan,120\nfeb,95\nmar,143\n',
                                encoding='utf-8')

(data / 'reports' / 'jan.txt').write_text('Sales in January: 120\n', encoding='utf-8')
(data / 'reports' / 'feb.txt').write_text('Sales in February: 95\n', encoding='utf-8')
(data / 'reports' / 'mar.txt').write_text('Sales in March: 143\n', encoding='utf-8')

(data / 'images' / 'logo.png').write_bytes(bytes(2048))
(data / 'images' / 'photo.jpg').write_bytes(bytes(51200))

print('Test data created')
```

```
$ python make_data.py
Test data created
```

Do not worry if the program is not clear yet; we explain every line of it in this  
lesson. It creates this structure:

```
data/
├── cities.txt
├── images/
│   ├── logo.png
│   └── photo.jpg
├── notes.txt
├── reports/
│   ├── feb.txt
│   ├── jan.txt
│   └── mar.txt
└── sales.csv
```

The two images are not real pictures. They are files filled with zero bytes, 2 KB and  
50 KB in size. For working with files, that is all we need.

> **Note:** Some examples change, move, or delete files. If you get lost, delete the  
> `data` folder and run `make_data.py` again.

## Paths

A *path* tells the computer where a file is. On Linux and macOS, a path looks like  
`data/reports/jan.txt`; on Windows, like `data\reports\jan.txt`. The `pathlib` module  
hides this difference from us.

### The Path object

```python
# paths.py

from pathlib import Path

p = Path('data') / 'reports' / 'jan.txt'

print(p)
print(p.name)
print(p.stem)
print(p.suffix)
print(p.parent)
print(p.parts)
```

We create a `Path` object and join its parts with the `/` operator. Python uses the  
correct separator for our system.

```
$ python paths.py
data/reports/jan.txt
jan.txt
jan
.txt
data/reports
('data', 'reports', 'jan.txt')
```

- `name` is the last part of the path, the file name
- `stem` is the name without the extension
- `suffix` is the extension, including the dot
- `parent` is the folder that contains the file
- `parts` splits the path into its pieces

On Windows, the first line shows `data\reports\jan.txt`. The rest is the same.

> **Tip:** In a path written as one string, a forward slash works on Windows too:  
> `Path('data/reports/jan.txt')`. Avoid backslashes in strings, because `\n` or `\t`  
> in a path such as `'data\notes.txt'` is read as a newline or a tab.

### Relative and absolute paths

```python
# where.py

from pathlib import Path

print(Path.cwd())
print(Path.home())

p = Path('data/notes.txt')
print(p.is_absolute())
print(p.resolve())
```

```
$ python where.py
/home/student/files
/home/student
False
/home/student/files/data/notes.txt
```

`Path.cwd()` returns the *current working directory*: the folder we were in when we  
started the program. `Path.home()` returns our home folder. On Windows, these look  
like `C:\Users\student\files` and `C:\Users\student`.

The path `data/notes.txt` is *relative*. It does not say where it starts, so Python  
starts from the current working directory. The `resolve` method turns it into an  
*absolute* path, one that starts at the top of the disk. Keep this in mind; we come  
back to it in Pitfall 4.

## Reading text files

The easiest way to read a whole text file is the `read_text` method.

```python
# read_notes.py

from pathlib import Path

text = Path('data/notes.txt').read_text(encoding='utf-8')

print(text)
print(repr(text))
```

```
$ python read_notes.py
Buy milk
Call Peter
Finish the report

'Buy milk\nCall Peter\nFinish the report\n'
```

The whole file comes back as one string. The `repr` function shows the string the way  
Python sees it, with each line break written as `\n`. Notice the empty line in the  
output: the file ends with `\n`, and `print` adds one more.

We will talk about `encoding='utf-8'` in Pitfall 3. For now, always write it.

### Pitfall 1: lines end with a newline

We usually want to work with a file line by line. There are several ways to split it,  
and they do not give the same result.

```python
# lines.py

from pathlib import Path

text = Path('data/notes.txt').read_text(encoding='utf-8')

print(text.split('\n'))
print(text.splitlines())

for i, line in enumerate(text.splitlines(), start=1):
    print(i, line)
```

```
$ python lines.py
['Buy milk', 'Call Peter', 'Finish the report', '']
['Buy milk', 'Call Peter', 'Finish the report']
1 Buy milk
2 Call Peter
3 Finish the report
```

`split('\n')` cuts the text at every `\n`. Because the file ends with `\n`, the last  
piece is an empty string. If we counted lines this way, we would get one line too  
many. `splitlines` knows about this and gives exactly the lines of the file.

### Reading with open and with

For large files, such as a log with millions of lines, reading everything at once  
wastes memory. The built-in `open` function lets us read a file one line at a time.

```python
# with_open.py

with open('data/notes.txt', encoding='utf-8') as f:
    for line in f:
        print(repr(line))

with open('data/notes.txt', encoding='utf-8') as f:
    for line in f:
        print(line.rstrip('\n'))
```

```
$ python with_open.py
'Buy milk\n'
'Call Peter\n'
'Finish the report\n'
Buy milk
Call Peter
Finish the report
```

The `with` statement opens the file and closes it automatically when the block ends,  
even if an error happens inside. Always open files with `with`. We see what happens  
when a file is not closed in [Path or open?](#path-or-open).

When we loop over a file, each line keeps its `\n` at the end. If we printed it  
directly, we would get an empty line after each one. `rstrip('\n')` removes the  
newline from the end; `strip()` would also remove spaces and tabs from both ends.

> **Note:** `open` accepts both a string and a `Path` object. A `Path` also has its  
> own `open` method: `Path('data/notes.txt').open(encoding='utf-8')`.

## Writing text files

The `write_text` method writes a string to a file. If the file does not exist, it is  
created.

### Pitfall 2: writing erases the file

```python
# write_text.py

from pathlib import Path

out = Path('todo.txt')

out.write_text('Learn pathlib\n', encoding='utf-8')
print(out.read_text(encoding='utf-8'))

out.write_text('Learn shutil\n', encoding='utf-8')
print(out.read_text(encoding='utf-8'))
```

```
$ python write_text.py
Learn pathlib

Learn shutil
```

The second `write_text` did not add a line. It replaced the whole content of the file,  
without any warning. The first line is gone for good.

Notice that we wrote `todo.txt` into the lesson folder, next to the programs. Our  
examples keep their output files there and leave the `data` folder unchanged.

### Writing many lines

```python
# write_lines.py

from pathlib import Path

with open('squares.txt', 'w', encoding='utf-8') as f:
    for n in range(1, 6):
        f.write(f'{n} {n * n}\n')

print(Path('squares.txt').read_text(encoding='utf-8'))
```

The second argument of `open` is the *mode*. `'w'` means writing. Unlike `print`, the  
`write` method does not add a newline, so we add `\n` ourselves.

```
$ python write_lines.py
1 1
2 4
3 9
4 16
5 25
```

### Appending to a file

To add text to the end of a file, we use the mode `'a'`, for *append*. This is how  
programs write log files.

```python
# append.py

from pathlib import Path

with open('log.txt', 'a', encoding='utf-8') as f:
    for msg in ['start', 'loading data', 'done']:
        f.write(msg + '\n')

print(Path('log.txt').read_text(encoding='utf-8'))
```

We run the program twice.

```
$ python append.py
start
loading data
done
$ python append.py
start
loading data
done
start
loading data
done
```

After the second run, the file contains both runs.

### File modes

| Mode  | Meaning           | If the file exists      | If it does not exist  |
|-------|-------------------|-------------------------|-----------------------|
| `'r'` | read (default)    | reads it                | `FileNotFoundError`   |
| `'w'` | write             | **erases** it first     | creates it            |
| `'a'` | append            | writes to the end       | creates it            |
| `'x'` | create new        | `FileExistsError`       | creates it            |

Adding `b` to a mode, as in `'rb'` or `'wb'`, works with bytes instead of text. We  
need it for images, zip files, and other files that are not text.

The `'x'` mode protects existing files.

```python
# safe_write.py

try:
    with open('data/notes.txt', 'x', encoding='utf-8') as f:
        f.write('New notes\n')
except FileExistsError:
    print('data/notes.txt already exists, nothing written')
```

```
$ python safe_write.py
data/notes.txt already exists, nothing written
```

## Path or open?

We now know two ways to read and write files. Let's read the same file three times.

```python
# three_ways.py

from pathlib import Path

# 1. open and close by hand
f = open('data/notes.txt', encoding='utf-8')
text1 = f.read()
f.close()

# 2. open with the with statement
with open('data/notes.txt', encoding='utf-8') as f:
    text2 = f.read()

print(f.closed)

# 3. the Path object
text3 = Path('data/notes.txt').read_text(encoding='utf-8')

print(text1 == text2 == text3)
```

```
$ python three_ways.py
True
True
```

All three give the same text. The difference is in what we have to remember:

1. With a bare `open`, we must call `close` ourselves. If we forget, or if an error  
   happens before the `close` line, the file stays open.
2. With `with`, Python closes the file when the block ends. The `closed` attribute  
   confirms it: after the block, the file is closed.
3. With `read_text`, there is no file object at all. The method opens the file, reads  
   it, and closes it in one step.

### Why closing matters

When we open a file, the operating system gives our program a *file handle*, a  
connection to the file. Closing the file gives the handle back. Leaving files open  
causes three kinds of trouble:

- **Lost data.** Writing to a file is slow, so Python collects the written text in  
  memory, in a *buffer*, and sends it to the disk in larger pieces. Only closing the  
  file makes sure that everything is really written.
- **Locked files.** On Windows, a file that is open in one program often cannot be  
  deleted, renamed, or opened by another program.
- **Too many open files.** The operating system allows a program only a limited number  
  of open files. A program that opens files in a loop and never closes them eventually  
  fails with an error.

The first problem is easy to see.

```python
# not_closed.py

from pathlib import Path

f = open('unclosed.txt', 'w', encoding='utf-8')
f.write('Hello\n')

print(repr(Path('unclosed.txt').read_text(encoding='utf-8')))

f.close()

print(repr(Path('unclosed.txt').read_text(encoding='utf-8')))
```

We write a line, read the file back while it is still open, then close it and read it  
again.

```
$ python not_closed.py
''
'Hello\n'
```

While the file is open, it is still empty on the disk; the text waits in the buffer.  
Only after `close` is the text in the file. If the program crashed before `close`, the  
text would be lost. Python usually closes forgotten files when the program ends, but  
we should never rely on that.

### Which one to use

| Task                                   | Use                                          |
|----------------------------------------|----------------------------------------------|
| Read a whole small file                | `p.read_text(encoding='utf-8')`              |
| Write a whole file at once             | `p.write_text(text, encoding='utf-8')`       |
| Read a large file line by line         | `with open(p, encoding='utf-8') as f:`       |
| Write a file piece by piece, in a loop | `with open(p, 'w', encoding='utf-8') as f:`  |
| Append to a file                       | `with open(p, 'a', encoding='utf-8') as f:`  |
| Create a file only if it does not exist| `with open(p, 'x', encoding='utf-8') as f:`  |
| Read or write bytes                    | `p.read_bytes()`, `p.write_bytes(data)`      |

The two ways work well together: `open` accepts a `Path` object, and `p.open(...)`  
does the same as `open(p, ...)`. A good habit is to build and check paths with  
`pathlib` and to use `read_text` and `write_text` when the whole file fits in memory.  
When you need `open`, always use it with `with`.

## Pitfall 3: the encoding

A file on disk does not contain letters; it contains bytes. An *encoding* is the table  
that says which bytes mean which character. For the English alphabet, almost all  
encodings agree. For letters such as `š`, `Ž`, `ä`, or `é`, they do not.

```python
# encoding.py

from pathlib import Path

p = Path('data/cities.txt')

print(p.read_text(encoding='utf-8'))
print(p.read_text(encoding='cp1252'))
```

```
$ python encoding.py
Bratislava
Košice
Žilina
Prešov

Bratislava
KoÅ¡ice
Å½ilina
PreÅ¡ov
```

The file was written in UTF-8. Read as UTF-8, it is correct. Read with `cp1252`, an  
old Windows encoding for Western Europe, every special letter turns into two strange  
characters. Nothing tells us that something went wrong; we just get bad data.

The opposite case is common too. Older programs often save files in a local encoding,  
for example `cp1250` for Central Europe. Reading such a file as UTF-8 fails.

```python
# decode_error.py

from pathlib import Path

p = Path('old.txt')
p.write_text('Košice\n', encoding='cp1250')

print(p.read_bytes())

try:
    print(p.read_text(encoding='utf-8'))
except UnicodeDecodeError as e:
    print('Error:', e)

print(p.read_text(encoding='cp1250'))
```

```
$ python decode_error.py
b'Ko\x9aice\n'
Error: 'utf-8' codec can't decode byte 0x9a in position 2: invalid start byte
Košice
```

The `read_bytes` method shows the raw bytes. In `cp1250`, the letter `š` is the single  
byte `\x9a`, which is not valid UTF-8. When we tell Python the right encoding, the  
text is correct again.

Why do we write `encoding='utf-8'` everywhere? When we leave it out, older Python  
versions use the encoding of the operating system. On Linux and macOS, that is UTF-8.  
On Windows, it is usually a local encoding such as `cp1250` or `cp1252`. The same  
program then reads the same file differently on different computers. Python 3.15  
changed the default to UTF-8 on all systems, but many computers still run an older  
version.

> **Rule of thumb:** Always give the encoding. Use `'utf-8'` for your own files. For  
> files from other programs, find out which encoding they use.

> **Note:** CSV files saved from Excel as "CSV UTF-8" begin with three invisible bytes  
> called a BOM. Read them with `encoding='utf-8-sig'`, which removes the BOM. We  
> return to this in the lesson on CSV.

## Checking files and folders

```python
# check.py

from pathlib import Path

for name in ['data', 'data/notes.txt', 'data/missing.txt']:
    p = Path(name)
    print(name, p.exists(), p.is_file(), p.is_dir())
```

```
$ python check.py
data True False True
data/notes.txt True True False
data/missing.txt False False False
```

- `exists` returns `True` if there is a file or a folder with this path
- `is_file` returns `True` only for a file
- `is_dir` returns `True` only for a folder (a *directory*)

### A missing file

Reading a file that does not exist raises `FileNotFoundError`. We can check first, or  
catch the error.

```python
# missing.py

from pathlib import Path

p = Path('data/missing.txt')

if p.exists():
    print(p.read_text(encoding='utf-8'))
else:
    print(f'{p} does not exist')

try:
    text = p.read_text(encoding='utf-8')
except FileNotFoundError:
    print(f'Cannot read {p}')
```

```
$ python missing.py
data/missing.txt does not exist
Cannot read data/missing.txt
```

Both work. The `try` version is a little safer: the file can disappear between the  
check and the reading, for example when another program deletes it.

## Creating folders

```python
# mkdir.py

from pathlib import Path

out = Path('output/2026/12')
out.mkdir(parents=True, exist_ok=True)
print(out.is_dir())

try:
    Path('output').mkdir()
except FileExistsError as e:
    print(e)
```

```
$ python mkdir.py
True
[Errno 17] File exists: 'output'
```

The `mkdir` method has two useful options:

- `parents=True` also creates the missing folders on the way, here `output` and  
  `output/2026`
- `exist_ok=True` does nothing if the folder already exists

Without `exist_ok=True`, creating a folder that already exists raises  
`FileExistsError`. In most programs we want both options set to `True`.

## Listing files

### All items in a folder

```python
# list_dir.py

from pathlib import Path

for p in sorted(Path('data').iterdir()):
    kind = 'dir ' if p.is_dir() else 'file'
    print(kind, p.name)
```

```
$ python list_dir.py
file cities.txt
dir  images
file notes.txt
dir  reports
file sales.csv
```

The `iterdir` method returns everything inside a folder: files and subfolders. It does  
not look inside the subfolders.

> **Watch out:** `iterdir` returns the items in no guaranteed order. The order can  
> differ between Windows and Linux, and even between two runs. Use `sorted` whenever  
> the order matters.

### Searching with patterns

The `glob` method finds files whose names match a pattern.

```python
# find_files.py

from pathlib import Path

data = Path('data')

print('Text files in data:')
for p in sorted(data.glob('*.txt')):
    print(' ', p)

print('Text files in data and its subfolders:')
for p in sorted(data.rglob('*.txt')):
    print(' ', p)

print('Names starting with "s":')
for p in sorted(data.glob('s*')):
    print(' ', p)
```

```
$ python find_files.py
Text files in data:
  data/cities.txt
  data/notes.txt
Text files in data and its subfolders:
  data/cities.txt
  data/notes.txt
  data/reports/feb.txt
  data/reports/jan.txt
  data/reports/mar.txt
Names starting with "s":
  data/sales.csv
```

`glob` searches only the folder itself; `rglob` (recursive glob) searches all  
subfolders too. The patterns use a few special characters:

| Pattern       | Matches                                    |
|---------------|--------------------------------------------|
| `*`           | any number of characters                   |
| `?`           | exactly one character                      |
| `[abc]`       | one of the characters `a`, `b`, `c`        |
| `**/`         | this folder and all its subfolders         |

So `data.glob('**/*.txt')` does the same as `data.rglob('*.txt')`, and  
`data.glob('reports/???.txt')` finds the three monthly reports.

> **Note:** Do not name your own program `glob.py`, `zipfile.py`, or `shutil.py`.  
> Python would import your file instead of the standard module, and you would get  
> confusing errors.

### File sizes

The `stat` method returns information about a file. Its `st_size` attribute is the  
size in bytes.

```python
# sizes.py

from pathlib import Path

total = 0

for p in sorted(Path('data').rglob('*')):
    if p.is_file():
        size = p.stat().st_size
        total += size
        print(f'{size:>8,}  {p}')

print(f'{total:>8,}  total')
```

The pattern `'*'` with `rglob` returns every file and every folder, so we skip the  
folders with `is_file`.

```
$ python sizes.py
      35  data/cities.txt
   2,048  data/images/logo.png
  51,200  data/images/photo.jpg
      38  data/notes.txt
      22  data/reports/feb.txt
      22  data/reports/jan.txt
      20  data/reports/mar.txt
      36  data/sales.csv
  53,421  total
```

### Grouping files by extension

A typical question about a folder: how much space does each type of file take?

```python
# by_suffix.py

from pathlib import Path

sizes = {}

for p in Path('data').rglob('*'):
    if p.is_file():
        ext = p.suffix.lower()
        sizes[ext] = sizes.get(ext, 0) + p.stat().st_size

for ext, size in sorted(sizes.items()):
    print(f'{ext:6} {size:>8,} bytes')
```

We use the extension as a key in a dictionary and add up the sizes. `lower` makes sure  
that `.TXT` and `.txt` count as the same type. The pattern `sizes.get(ext, 0) + ...`  
is a common way to sum values per group; in the lesson on collections, we meet a  
shorter one.

```
$ python by_suffix.py
.csv         36 bytes
.jpg     51,200 bytes
.png      2,048 bytes
.txt        137 bytes
```

## Putting it together: merging files

Let's join the three monthly reports into one file.

```python
# merge.py

from pathlib import Path

parts = []

for p in sorted(Path('data/reports').glob('*.txt')):
    text = p.read_text(encoding='utf-8')
    parts.append(f'== {p.stem} ==\n{text}')

out = Path('all_reports.txt')
out.write_text('\n'.join(parts), encoding='utf-8')

print(out.read_text(encoding='utf-8'))
```

```
$ python merge.py
== feb ==
Sales in February: 95

== jan ==
Sales in January: 120

== mar ==
Sales in March: 143
```

The program works, but look at the order: February comes first. `sorted` sorts the  
names alphabetically, and `feb` comes before `jan`. The computer does not know that  
these are months.

The fix is to choose good file names. Names such as `2026-01.txt`, `2026-02.txt`, and  
`2026-03.txt` sort in the right order, because the year comes first and the month  
always has two digits. This is worth doing for any files that belong to dates.

## Renaming and deleting files

```python
# rename.py

from pathlib import Path

p = Path('todo.txt')

new = p.rename('tasks.txt')
print(new, new.exists(), p.exists())

md = new.with_suffix('.md')
new.rename(md)
print(md, md.exists())

md.unlink()
print(md, md.exists())

md.unlink(missing_ok=True)
```

```
$ python rename.py
tasks.txt True False
tasks.md True
tasks.md False
```

- `rename` gives a file a new name and returns the new path. With a path to another  
  folder, it also moves the file.
- `with_suffix` and `with_name` create a new path with a changed extension or name.  
  They do not change anything on disk; only `rename` does.
- `unlink` deletes a file. With `missing_ok=True`, it does not complain when the file  
  is already gone.

> **Watch out:** Files deleted from Python do not go to the Recycle Bin. They are  
> gone.

There is one difference between systems. If the target name already exists, `rename`  
replaces that file on Linux and macOS but raises `FileExistsError` on Windows. When  
you want to overwrite on every system, use `replace` instead of `rename`.

### Deleting folders

The `rmdir` method deletes a folder, but only an empty one.

```python
# rmdir.py

from pathlib import Path

try:
    Path('output').rmdir()
except OSError as e:
    print(e)

Path('output/2026/12').rmdir()
Path('output/2026').rmdir()
Path('output').rmdir()
print(Path('output').exists())
```

```
$ python rmdir.py
[Errno 39] Directory not empty: 'output'
False
```

The folder `output` contains `2026`, so the first attempt fails. We have to delete the  
folders from the inside out. On Windows, the error message reads differently, but the  
error is the same. To delete a folder with everything in it, we need the `shutil`  
module.

## Copying and moving with shutil

The `shutil` module ("shell utilities") does the work we would otherwise do in a file  
manager: copying files, copying whole folders, moving, and deleting folders with their  
content.

### Copying files

```python
# copy_files.py

import shutil
from pathlib import Path

backup = Path('backup')
backup.mkdir(exist_ok=True)

shutil.copy('data/notes.txt', backup)
shutil.copy('data/sales.csv', backup / 'sales_2026.csv')

for p in sorted(backup.iterdir()):
    print(p)
```

```
$ python copy_files.py
backup/notes.txt
backup/sales_2026.csv
```

When the target is a folder, `shutil.copy` copies the file into it under the same  
name. When the target is a file path, the copy gets that name. An existing file with  
that name is overwritten.

`shutil.copy` copies the content of a file. The copy gets a new modification time, as  
if we had just created it. `shutil.copy2` keeps the original modification time.

```python
# copy2.py

import shutil
from pathlib import Path

src = Path('data/notes.txt')
a = Path(shutil.copy(src, 'backup/copy.txt'))
b = Path(shutil.copy2(src, 'backup/copy2.txt'))

print(a.stat().st_mtime == src.stat().st_mtime)
print(b.stat().st_mtime == src.stat().st_mtime)
```

```
$ python copy2.py
False
True
```

For backups, `copy2` is usually the better choice.

### Copying a whole folder

```python
# copy_tree.py

import shutil
from pathlib import Path

shutil.copytree('data', 'backup/data',
                ignore=shutil.ignore_patterns('*.png', '*.jpg'),
                dirs_exist_ok=True)

for p in sorted(Path('backup/data').rglob('*')):
    print(p)
```

`copytree` copies a folder with all its files and subfolders. The `ignore` option  
skips files matching the given patterns; here we leave out the images. The `images`  
folder itself is still created, just empty. `dirs_exist_ok=True` lets us run the  
program again; without it, `copytree` fails when the target folder exists.

```
$ python copy_tree.py
backup/data/cities.txt
backup/data/images
backup/data/notes.txt
backup/data/reports
backup/data/reports/feb.txt
backup/data/reports/jan.txt
backup/data/reports/mar.txt
backup/data/sales.csv
```

### Moving

```python
# move.py

import shutil
from pathlib import Path

shutil.move('backup/sales_2026.csv', 'backup/data/reports')

for p in sorted(Path('backup/data/reports').iterdir()):
    print(p)
```

```
$ python move.py
backup/data/reports/feb.txt
backup/data/reports/jan.txt
backup/data/reports/mar.txt
backup/data/reports/sales_2026.csv
```

`shutil.move` moves a file or a whole folder. Unlike `rename`, it also works between  
two different disks, for example from `C:` to a USB stick.

### Deleting a folder with its content

```python
# remove_tree.py

import shutil
from pathlib import Path

shutil.rmtree('backup')
print(Path('backup').exists())
```

```
$ python remove_tree.py
False
```

> **Watch out:** `shutil.rmtree` deletes a folder and everything inside it, without  
> asking and without the Recycle Bin. A wrong path, such as `'.'` or a variable with  
> an unexpected value, can delete far more than you wanted. Print the path and check  
> it before you call `rmtree`.

## Zip archives

A zip file packs many files into one and usually makes them smaller. It is the common  
way to send a folder by email or to keep a backup. The `zipfile` module creates and  
reads zip files.

### Creating a zip file

```python
# make_zip.py

import zipfile
from pathlib import Path

data = Path('data')

with zipfile.ZipFile('data.zip', 'w', compression=zipfile.ZIP_DEFLATED) as zf:
    for p in sorted(data.rglob('*')):
        if p.is_file():
            zf.write(p, arcname=p.relative_to(data))

print(Path('data.zip').stat().st_size)
```

Two details matter here:

- `arcname` is the name of the file inside the archive. `p.relative_to(data)` turns  
  `data/reports/jan.txt` into `reports/jan.txt`. Without `arcname`, the archive would  
  contain the full path as we gave it.
- `compression=zipfile.ZIP_DEFLATED` turns compression on. The default, `ZIP_STORED`,  
  only packs the files together without making them smaller.

```
$ python make_zip.py
1106
```

Our files together take more than 53,000 bytes, and the archive about 1,100. That is  
because our "images" are only zero bytes, which compress extremely well. Real photos  
are already compressed, so zipping them saves almost nothing. Text files, on the other  
hand, often shrink to a third of their size or less.

### Looking inside

```python
# read_zip.py

import zipfile

with zipfile.ZipFile('data.zip') as zf:
    for info in zf.infolist():
        print(f'{info.filename:20} {info.file_size:>6} {info.compress_size:>6}')

    text = zf.read('reports/feb.txt').decode('utf-8')
    print(text)
```

```
$ python read_zip.py
cities.txt               35     37
images/logo.png        2048     17
images/photo.jpg      51200     66
notes.txt                38     40
reports/feb.txt          22     24
reports/jan.txt          22     24
reports/mar.txt          20     22
sales.csv                36     38
Sales in February: 95
```

`infolist` describes every file in the archive: its name, its original size, and its  
compressed size. Notice that the small text files got slightly *bigger*: compression  
has a small cost, which only pays off for larger files.

`read` returns the content of one file as bytes, without unpacking anything to disk.  
The `decode` method turns bytes into a string; it is the same encoding question as  
before.

### Unpacking

```python
# extract_zip.py

import zipfile
from pathlib import Path

with zipfile.ZipFile('data.zip') as zf:
    zf.extractall('unpacked')

for p in sorted(Path('unpacked').rglob('*')):
    print(p)
```

```
$ python extract_zip.py
unpacked/cities.txt
unpacked/images
unpacked/images/logo.png
unpacked/images/photo.jpg
unpacked/notes.txt
unpacked/reports
unpacked/reports/feb.txt
unpacked/reports/jan.txt
unpacked/reports/mar.txt
unpacked/sales.csv
```

`extractall` unpacks everything into the given folder and creates it if needed. To  
unpack one file, use `zf.extract('notes.txt', 'unpacked')`.

> **Watch out:** Only unpack archives from sources you trust. A small zip file can  
> unpack into gigabytes of data.

### The quick way: shutil

For the common case, zipping or unzipping a whole folder, `shutil` has two shortcuts.

```python
# archive.py

import shutil
from pathlib import Path

name = shutil.make_archive('data_backup', 'zip', root_dir='data')
print(name)

shutil.unpack_archive(name, 'restored')

for p in sorted(Path('restored').iterdir()):
    print(p)
```

```
$ python archive.py
/home/student/files/data_backup.zip
restored/cities.txt
restored/images
restored/notes.txt
restored/reports
restored/sales.csv
```

`make_archive` takes the archive name without the extension, the format, and the  
folder to pack. It returns the full path of the new file. `unpack_archive` recognises  
the format from the extension.

## Pitfall 4: the program runs in another folder

A relative path such as `data/notes.txt` starts from the current working directory,  
not from the folder where the program is saved. Usually they are the same. But if we  
start the program from another folder, or an editor starts it for us from the project  
folder, the relative paths point somewhere else.

```python
# here.py

from pathlib import Path

here = Path(__file__).parent

print(Path.cwd())
print(Path('data/notes.txt').resolve())
print(Path('data/notes.txt').exists())
print((here / 'data' / 'notes.txt').resolve())
print((here / 'data' / 'notes.txt').exists())
```

We go one folder up and start the program from there.

```
$ cd ..
$ python files/here.py
/home/student
/home/student/data/notes.txt
False
/home/student/files/data/notes.txt
True
```

Python looks for `data/notes.txt` in the folder we started from and does not find it.  
`__file__` is a special variable that holds the path of the running program.  
`Path(__file__).parent` is therefore the folder of the program, and paths built from  
it work no matter where we start the program.

> **Tip:** For a program that should run from anywhere, build paths from  
> `Path(__file__).parent`. For quick scripts that you always run from their own  
> folder, relative paths are fine.

## The older way: os and os.path

Before `pathlib` existed, Python worked with paths as plain strings, using the `os`  
and `os.path` modules. You will see this style in many older tutorials and programs.  
This table shows how the two styles match.

| `os` and `os.path`               | `pathlib`                              |
|----------------------------------|----------------------------------------|
| `os.getcwd()`                    | `Path.cwd()`                           |
| `os.path.join('data', 'a.txt')`  | `Path('data') / 'a.txt'`               |
| `os.path.exists(p)`              | `p.exists()`                           |
| `os.path.isfile(p)`              | `p.is_file()`                          |
| `os.path.basename(p)`            | `p.name`                               |
| `os.path.splitext(p)[1]`         | `p.suffix`                             |
| `os.path.getsize(p)`             | `p.stat().st_size`                     |
| `os.listdir(d)`                  | `d.iterdir()`                          |
| `os.makedirs(d, exist_ok=True)`  | `d.mkdir(parents=True, exist_ok=True)` |
| `os.remove(p)`                   | `p.unlink()`                           |
| `glob.glob('data/*.txt')`        | `Path('data').glob('*.txt')`           |

Both styles work, and you can mix them: `open`, `shutil`, `zipfile`, and later pandas  
accept both strings and `Path` objects. If a function insists on a string, `str(p)`  
converts a path to one.

## Summary

- `Path` from the `pathlib` module represents a path. Join parts with `/`; use `name`,  
  `stem`, `suffix`, and `parent` to take a path apart.
- `read_text` and `write_text` read and write a whole file. For large files, use `with  
  open(...)` and loop over the lines.
- An open file must be closed, or written data may be lost. `read_text` and  
  `write_text` close the file for you; with `open`, always use `with`.
- Always give the encoding: `encoding='utf-8'` for your own files.
- `write_text` and the mode `'w'` erase the old content. Use `'a'` to append and `'x'`  
  to protect existing files.
- Lines read from a file end with `\n`. Use `splitlines` or `rstrip('\n')`.
- `exists`, `is_file`, and `is_dir` check a path. `mkdir(parents=True, exist_ok=True)`  
  creates folders.
- `iterdir`, `glob`, and `rglob` list files. Their order is not guaranteed, so sort  
  them.
- `shutil` copies (`copy`, `copy2`, `copytree`), moves (`move`), and deletes folders  
  (`rmtree`). Deleting is permanent.
- `zipfile` creates and reads zip archives; remember `ZIP_DEFLATED` and `arcname`.  
  `shutil.make_archive` zips a folder in one line.
- Relative paths start from the current working directory. `Path(__file__).parent` is  
  the folder of the program.

## Exercises

1. Write a program that counts the lines, words, and characters in `data/cities.txt`.  
   Check that the file has 4 lines. How many characters does it have, and how many  
   bytes? Why do the two numbers differ?
2. Write a function `find_large(folder, min_size)` that returns a sorted list of all  
   files in a folder and its subfolders that are larger than `min_size` bytes. Test it  
   on the `data` folder with `1000`.
3. Rename the three monthly reports to `2026-01.txt`, `2026-02.txt`, and  
   `2026-03.txt`, then run `merge.py` again. Do the rename with a program that uses a  
   dictionary such as `{'jan': '01', 'feb': '02', 'mar': '03'}`.
4. Write a program that tidies up a folder: it creates one subfolder for each file  
   extension (`txt`, `csv`, `png`, ...) and moves every file into the matching  
   subfolder. Test it on a copy of `data` made with `shutil.copytree`, never on the  
   original.
5. Write a backup program that zips the `data` folder into a file whose name contains  
   today's date, for example `backup_2026-12-09.zip`. Use `from datetime import date`  
   and `date.today().isoformat()` to get the date. If a backup with that name already  
   exists, the program should print a message and not overwrite it.
