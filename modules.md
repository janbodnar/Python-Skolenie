# Python Modules

A **module** is a file with Python code. Every file with the `.py` extension  
is a module: it can contain functions, classes, variables, and statements.  
Other programs can **import** the module and use what it defines.

Modules help in two ways:

- **Organization**: a long program becomes hard to read. When you split it  
  into several files, each file deals with one topic. For example, a web  
  application might keep database code in `db.py`, user login in `auth.py`,  
  and settings in `config.py`.
- **Reuse**: a function written once in a module can be used in many programs.  
  You do not have to copy it from file to file.

Python code is organized in levels:

- **Functions** group statements into a reusable unit of behavior.
- **Classes** group data and the functions that work with it.
- **Modules** are single `.py` files.
- **Packages** are directories that contain modules.

This chapter starts with modules that come with Python, then shows how to  
write your own modules and packages. A complete small project is at the end,  
followed by exercises.

## How to use this chapter

Every example in this chapter is complete. You can type or copy it, run it,  
and compare your output with the output shown here.

- A line **Save as `name.py`** tells you the file name. Create the file with  
  exactly this name and content, in the folder named at the beginning of the  
  section.
- A block that starts with `$` shows a command you type in the terminal  
  (without the `$`) and the output you should get.
- Create one folder for the whole chapter, for example `modules_course`. The  
  sections tell you which sub-folder to use, such as `lab` or `project`. Open  
  the terminal **in that sub-folder** before you run a command. In Visual  
  Studio Code, you can use *Terminal → New Terminal* and the `cd` command, for  
  example `cd modules_course/lab`.
- The command that starts Python depends on your system. This chapter writes  
  `python`. If it does not work, try `python3` (Linux, macOS) or `py`  
  (Windows).
- Check your version with `python --version`. The examples need Python 3.10 or  
  newer. Only the last section about lazy imports needs Python 3.15.

Some of your outputs will differ in small details. File paths in error  
messages (such as `/home/user/lab/main.py`) will show your own folders, and  
the `sys.path` listing depends on your system. Everything else should match.

<!-- cd lab -->

## Using a module from the standard library

*Folder: `lab`*

Python comes with hundreds of ready-made modules, called the **standard  
library**. For example, the `math` module contains mathematical functions. To  
use it, import it with the `import` statement.

Save as `using_math.py`:

```python
import math

print(math.sqrt(16))
print(math.pi)
print(math.floor(7.8))
```

```text
$ python using_math.py
4.0
3.141592653589793
7
```

After `import math`, the name `math` refers to the module. You reach the  
things inside it with a dot: `math.sqrt` is the `sqrt()` function from the  
`math` module, and `math.pi` is a variable with the value of π.

Imports are written at the top of the file, before the rest of the code.

A common mistake is to forget the module name before the function.

Save as `sqrt_error.py`:

```python
import math

print(sqrt(16))
```

```text
$ python sqrt_error.py
Traceback (most recent call last):
  File "/home/user/lab/sqrt_error.py", line 3, in <module>
    print(sqrt(16))
          ^^^^
NameError: name 'sqrt' is not defined
```

The `import math` statement makes only the name `math` available, not the  
names inside the module. Fix the error by writing `math.sqrt(16)`.

**Tip:** read an error message from the bottom. The last line names the error  
(`NameError`) and the problem (`name 'sqrt' is not defined`). The lines above  
it show where it happened: file `sqrt_error.py`, line 3.

## Ways to import

*Folder: `lab`*

The `import` statement has several forms. The following example uses three of  
them.

Save as `import_styles.py`:

```python
import math
from math import sqrt, pi
import statistics as stats

print(math.floor(7.8))
print(sqrt(25))
print(pi)
print(stats.mean([4, 8, 6]))
```

```text
$ python import_styles.py
7
5.0
3.141592653589793
6
```

- `import math` imports the whole module. You write the module name before  
  every name from it, as in `math.floor()`.
- `from math import sqrt, pi` imports only the listed names. You use them  
  directly, without the `math.` prefix.
- `import statistics as stats` imports a module under a shorter name, an  
  **alias**. Some aliases are so common that everybody uses them, for example  
  `import numpy as np`.

The first form is usually the best choice. When you read `math.sqrt(25)`, you  
can see immediately where the function comes from. Use `from ... import` when  
you need only a few names many times.

A long list of imported names can be split over several lines with parentheses  
(this is only an illustration, nothing to run):

```python
from datetime import (
    date,
    datetime,
    timedelta,
)
```

### The wildcard import

The form `from math import *` imports all public names from a module. It looks  
convenient, but it is not recommended. You cannot see which names it creates,  
and a name in your code can quietly replace a name from the module, or the  
other way around.

Save as `star.py`:

```python
from math import *

e = 2.5    # overwrites math.e without warning

print(sqrt(49))
print(e)
```

```text
$ python star.py
7.0
2.5
```

The variable `e` now holds `2.5`, not Euler's number from the `math` module.  
In a larger program, such mistakes are hard to find. PEP 8, the Python style  
guide, recommends avoiding wildcard imports. They are fine for quick  
experiments in the interactive mode.

### Order of imports

PEP 8 recommends putting imports in three groups, separated by an empty line:

1. modules from the standard library
2. third-party modules installed with `pip`
3. your own modules

For example (an illustration; it needs the `requests` package and your own  
`greetings` module, which you create in the next section):

```python
import json
import math

import requests

import greetings
```

## Creating your own module

*Folder: `lab`*

Any `.py` file you write is a module. Create a file named `greetings.py`.

Save as `greetings.py`:

```python
"""Functions for greeting people."""

GREETING = "Hello"


def greet(name):
    return f"{GREETING}, {name}!"


def farewell(name):
    return f"Goodbye, {name}!"
```

The string on the first line is the module's **docstring**, a short  
description of the module.

In the same folder, create `main.py`, which imports the module. The module  
name is the file name without the `.py` extension.

Save as `main.py`:

```python
import greetings

print(greetings.greet("Alice"))
print(greetings.farewell("Bob"))
print(greetings.GREETING)
```

```text
$ python main.py
Hello, Alice!
Goodbye, Bob!
Hello
```

Your own module works exactly like `math`: after the import, you reach its  
functions and variables with a dot.

Keep both files in the same folder. The section *Where Python looks for  
modules* explains why this matters.

## Exploring a module

*Folder: `lab`*

The built-in `dir()` function lists the names defined in a module. The  
docstring is stored in the `__doc__` attribute.

Save as `explore.py`:

```python
import greetings

print(greetings.__doc__)
print(dir(greetings))
print([name for name in dir(greetings) if not name.startswith("_")])
```

```text
$ python explore.py
Functions for greeting people.
['GREETING', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'farewell', 'greet']
['GREETING', 'farewell', 'greet']
```

The full list from `dir()` contains the names `GREETING`, `farewell`, and  
`greet`, and also many names with two underscores on both sides. Python  
creates them automatically for every module. For example, `__file__` holds the  
path to the module's file. The exact list of these automatic names can differ  
a little between Python versions. The third line of the program hides them, so  
that you see only the names that you defined.

In the interactive mode, you can also call `help(greetings)` to read the  
documentation of a module, including the docstrings of its functions.

## The `__name__` variable

*Folder: `lab`*

Every module has a name, stored in its `__name__` variable. For an imported  
module, it is the module name. The file that you run directly is special: its  
`__name__` is always `"__main__"`.

Save as `show_name.py`:

```python
import greetings
import math

print(__name__)
print(greetings.__name__)
print(math.__name__)
```

```text
$ python show_name.py
__main__
greetings
math
```

### The main guard

When Python imports a module, it runs all the code in the file, from top to  
bottom. This becomes a problem when a module also contains code to test  
itself. Look at this module.

Save as `prices_noguard.py`:

```python
"""Helper functions for working with prices (without a main guard)."""

VAT_RATE = 0.20


def add_vat(price):
    return round(price * (1 + VAT_RATE), 2)


print(add_vat(10))
print(add_vat(24.99))
```

The two `print()` calls at the end check that `add_vat()` works. Now another  
program imports the module.

Save as `invoice_bad.py`:

```python
import prices_noguard

print("Total:", prices_noguard.add_vat(100))
```

```text
$ python invoice_bad.py
12.0
29.99
Total: 120.0
```

The test output appears in the invoice, too. The fix is to put the test code  
under the condition `if __name__ == "__main__":`. The condition is true only  
when the file is run directly.

Save as `prices.py`:

```python
"""Helper functions for working with prices."""

VAT_RATE = 0.20


def add_vat(price):
    return round(price * (1 + VAT_RATE), 2)


if __name__ == "__main__":
    print(add_vat(10))
    print(add_vat(24.99))
```

Save as `invoice.py`:

```python
import prices

print("Total:", prices.add_vat(100))
```

```text
$ python prices.py
12.0
29.99
$ python invoice.py
Total: 120.0
```

This condition is called the **main guard**. Thanks to it, one file can serve  
both as a module that others import and as a script that you run. You will see  
it in most Python programs.

## Where Python looks for modules

*Folder: `lab`*

When Python executes `import greetings`, it searches for the module in this  
order:

1. The `sys.modules` dictionary of modules that are already imported. A module  
   is loaded only once; a second `import` reuses it.
2. Built-in modules compiled into the interpreter, such as `sys`.
3. The directories listed in `sys.path`, one by one. The first matching file  
   wins.

You can print `sys.path` to see the directories.

Save as `search_path.py`:

```python
import sys

for path in sys.path:
    print(path)
```

The output depends on your system and on where Python is installed. On Linux,  
it may look like this:

```text
$ python search_path.py
/home/user/lab
/usr/local/lib/python315.zip
/usr/local/lib/python3.15
/usr/local/lib/python3.15/lib-dynload
/usr/local/lib/python3.15/site-packages
```

On Windows, you will see paths such as `C:\Users\you\lab` and  
`C:\...\Python314\Lib`. The first directory is the directory of the script you  
run. That is why `main.py` finds `greetings.py` in the same folder. The other  
directories contain the standard library and, in `site-packages`, modules  
installed with `pip`. You can add more directories with the `PYTHONPATH`  
environment variable.

When Python does not find a module, it raises `ModuleNotFoundError`. You can  
try it without creating a file, with the `-c` option, which runs the code  
given on the command line:

```text
$ python -c "import not_a_module"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
    import not_a_module
ModuleNotFoundError: No module named 'not_a_module'
```

Check the spelling of the name. If the module is a third-party package,  
install it first, for example with `pip install requests`.

<!-- cd trap -->

### Do not name your files after existing modules

*Folder: `trap` (a new, separate folder, so that the trouble stays away from  
your other files)*

Because the script's directory is searched first, your own file can hide a  
module from the standard library. Suppose you are practicing with random  
numbers and save the program as `random.py`.

Save as `random.py`:

```python
import random

print(random.randint(1, 6))
```

```text
$ python random.py
Traceback (most recent call last):
  File "/home/user/trap/random.py", line 1, in <module>
    import random
  File "/home/user/trap/random.py", line 3, in <module>
    print(random.randint(1, 6))
          ^^^^^^^^^^^^^^
AttributeError: module 'random' has no attribute 'randint' (consider renaming '/home/user/trap/random.py' since it has the same name as the standard library module named 'random' and prevents importing that standard library module)
```

The statement `import random` imported the file itself, not the standard  
`random` module. Since Python 3.13, the error message explains the problem. In  
older versions, you see only the first part of the message. The fix is to  
rename the file, for example to `dice.py`. Avoid names such as `math.py`,  
`random.py`, `json.py`, `test.py`, or the names of packages you have  
installed.

After the experiment, delete `random.py` and the `__pycache__` folder in  
`trap`. If you leave them there, they can cause the same trouble again.

<!-- cd lab -->

## Private names and `__all__`

*Folder: `lab`*

A name that starts with an underscore, such as `_clean`, is **private** by  
convention. It tells other programmers that the name is meant for use inside  
the module only. Python does not forbid using it, but the wildcard import  
skips it.

Save as `textutils.py`:

```python
"""Simple text helpers."""


def shout(text):
    return _clean(text).upper() + "!"


def whisper(text):
    return _clean(text).lower() + "..."


def _clean(text):
    return text.strip()
```

Save as `use_textutils.py`:

```python
from textutils import *

print(shout("  hello  "))
print(whisper("  GOOD NIGHT "))
print(_clean("  text  "))
```

```text
$ python use_textutils.py
HELLO!
good night...
Traceback (most recent call last):
  File "/home/user/lab/use_textutils.py", line 5, in <module>
    print(_clean("  text  "))
          ^^^^^^
NameError: name '_clean' is not defined
```

A module can also list its public names explicitly in the `__all__` variable.  
Then the wildcard import brings in only the names from this list. The next  
module is the same as before, with one added line.

Save as `textutils_all.py`:

```python
"""Simple text helpers."""

__all__ = ["shout"]


def shout(text):
    return _clean(text).upper() + "!"


def whisper(text):
    return _clean(text).lower() + "..."


def _clean(text):
    return text.strip()
```

Save as `use_all.py`:

```python
from textutils_all import *

print(shout("hello"))
print(whisper("good night"))
```

```text
$ python use_all.py
HELLO!
Traceback (most recent call last):
  File "/home/user/lab/use_all.py", line 4, in <module>
    print(whisper("good night"))
          ^^^^^^^
NameError: name 'whisper' is not defined
```

`__all__` affects only the wildcard import. An explicit import, such as  
`from textutils_all import whisper`, still works. `__all__` also tells the  
readers of the module which names form its public interface.

<!-- cd project -->

## Packages

*Folder: `project` (a new folder; create the sub-folder `shop` inside it)*

When a project grows, even modules need to be organized. A **package** is a  
directory that contains modules and a file named `__init__.py`. The file may  
be empty; it marks the directory as a package.

Let's create a package named `shop` with the `prices.py` module from the  
previous sections. This is the structure you need:

```text
project/
    shop/
        __init__.py
        prices.py
```

Save as `shop/__init__.py`:

```python
"""A small package for an online shop."""
```

Save as `shop/prices.py`:

```python
"""Helper functions for working with prices."""

VAT_RATE = 0.20


def add_vat(price):
    return round(price * (1 + VAT_RATE), 2)


if __name__ == "__main__":
    print(add_vat(10))
    print(add_vat(24.99))
```

A module inside a package is imported with a dotted name, `package.module`.  
All three forms of the import work. The three programs go to the `project`  
folder, next to the `shop` folder (not inside it).

Save as `import_a.py`:

```python
import shop.prices

print(shop.prices.add_vat(50))
```

Save as `import_b.py`:

```python
from shop import prices

print(prices.add_vat(50))
```

Save as `import_c.py`:

```python
from shop.prices import add_vat

print(add_vat(50))
```

```text
$ python import_a.py
60.0
$ python import_b.py
60.0
$ python import_c.py
60.0
```

Run them from the `project` folder, so that Python finds the `shop` package  
there.

### Relative imports

Modules inside a package often use each other. Add a `cart.py` module to the  
package:

```text
project/
    import_a.py
    import_b.py
    import_c.py
    shop/
        __init__.py
        cart.py
        prices.py
```

Save as `shop/cart.py`:

```python
"""A simple shopping cart."""

from .prices import add_vat


class Cart:
    def __init__(self):
        self.items = []

    def add(self, name, price):
        self.items.append((name, price))

    def subtotal(self):
        total = 0
        for name, price in self.items:
            total += price
        return total

    def total(self):
        return add_vat(self.subtotal())


if __name__ == "__main__":
    cart = Cart()
    cart.add("Book", 15.0)
    print(cart.total())
```

The line `from .prices import add_vat` is a **relative import**. The dot means  
"the current package", so `.prices` is the `prices` module next to `cart.py`.  
Two dots mean the parent package, as in `from ..models import User`. You can  
also write the absolute form, `from shop.prices import add_vat`.

Relative imports work only inside a package. If you run the file directly,  
Python does not know which package it belongs to:

```text
$ python shop/cart.py
Traceback (most recent call last):
  File "/home/user/project/shop/cart.py", line 3, in <module>
    from .prices import add_vat
ImportError: attempted relative import with no known parent package
```

On Windows, write `python shop\cart.py`. To run a module that is part of a  
package, use the `-m` option with the dotted module name, from the `project`  
folder:

```text
$ python -m shop.cart
18.0
```

### The `__init__.py` file

Python runs `__init__.py` when the package is first imported. Besides marking  
the directory as a package, it can make the most important names available  
directly from the package. Replace the content of `shop/__init__.py` with  
this.

Save as `shop/__init__.py` (replace the old content):

```python
"""A small package for an online shop."""

from .cart import Cart
from .prices import add_vat
```

Users of the package can now write `from shop import Cart` instead of  
`from shop.cart import Cart`.

Save as `use_init.py` (in the `project` folder):

```python
from shop import Cart, add_vat

cart = Cart()
cart.add("Pen", 2.0)
print(cart.total())
print(add_vat(100))
```

```text
$ python use_init.py
2.4
120.0
```

A directory without `__init__.py` can also be imported; Python treats it as a  
**namespace package**. Namespace packages are meant for large projects that  
are split across several directories. For your own packages, always create  
`__init__.py`.

## The `__pycache__` directory

After you import a module, you will find a new directory named `__pycache__`  
next to it. List it in your terminal (`ls shop/__pycache__` on Linux and  
macOS, `dir shop\__pycache__` on Windows):

```text
$ ls shop/__pycache__
__init__.cpython-315.pyc
cart.cpython-315.pyc
prices.cpython-315.pyc
```

When Python imports a module, it first compiles the source code to  
**bytecode**, a form that the interpreter runs faster. It saves the bytecode  
to a `.pyc` file, so that the next import can skip the compilation. The file  
name contains the Python version, here `cpython-315` for CPython 3.15 (you  
will see your own version). When you change the source file, Python compiles  
it again automatically.

The script that you run directly is not cached, only imported modules. You can  
delete `__pycache__` at any time; Python creates it again. Do not add it to  
version control: put `__pycache__/` in the `.gitignore` file.

<!-- cd lab -->

## Handling a missing module

*Folder: `lab`*

Some programs can work without an optional third-party module. Because a  
missing module raises `ModuleNotFoundError`, you can catch it with `try` and  
`except`.

Save as `optional.py`:

```python
try:
    import numpy
except ModuleNotFoundError:
    numpy = None

if numpy is None:
    print("numpy is not installed")
    print("Install it with: pip install numpy")
else:
    print("numpy version:", numpy.__version__)
```

```text
$ python optional.py
numpy is not installed
Install it with: pip install numpy
```

If `numpy` is installed on your computer, the program prints its version  
instead.

## Importing a module by its name

*Folder: `lab`*

The `import` statement needs the module name written in the code. When the  
name is known only while the program runs, for example when it comes from a  
configuration file, use the `import_module()` function from the `importlib`  
module.

Save as `by_name.py`:

```python
import importlib

module_name = "math"
module = importlib.import_module(module_name)

print(module.sqrt(81))
```

```text
$ python by_name.py
9.0
```

This technique is used, for example, by programs that load plugins.

## Lazy imports

*Folder: `lab`. Requires Python 3.15 or newer.*

Python 3.15 added **lazy imports**. When an import is marked with the `lazy`  
soft keyword, Python does not load the module at once, but only when the  
program uses it for the first time.

Save as `lazy.py`:

```python
import sys

lazy import json

print("json" in sys.modules)
print(json.dumps({"name": "Alice"}))
print("json" in sys.modules)
```

```text
$ python lazy.py
False
{"name": "Alice"}
True
```

The first line of the output shows that the `json` module is not loaded yet.  
It is loaded when `json.dumps()` is called. Lazy imports make programs start  
faster when they import many modules but use only some of them in a typical  
run. In older versions of Python, `lazy import` is a syntax error. If you get  
`SyntaxError`, check your version with `python --version` and skip this  
section.

<!-- cd circular -->

## Common mistakes

- **Forgetting the module prefix**: after `import math`, write `math.sqrt()`,  
  not `sqrt()`.
- **Naming a file after a module**: a file named `random.py` or `json.py`  
  hides the standard module of the same name.
- **Running a package module directly**: a module with relative imports must  
  be run with `python -m package.module`.
- **Wildcard imports**: `from module import *` hides where names come from and  
  can overwrite your own names.
- **Circular imports**: see below.

### Circular imports

When module `alpha` imports module `beta` and `beta` imports `alpha`, one of  
them is only partly loaded at the time of the import. You can see it in a tiny  
experiment. Create a new folder `circular` with two files.

Save as `alpha.py`:

```python
from beta import func_b


def func_a():
    return "a"


print(func_b())
```

Save as `beta.py`:

```python
from alpha import func_a


def func_b():
    return "b" + func_a()
```

```text
$ python alpha.py
Traceback (most recent call last):
  File "/home/user/circular/alpha.py", line 1, in <module>
    from beta import func_b
  File "/home/user/circular/beta.py", line 1, in <module>
    from alpha import func_a
  File "/home/user/circular/alpha.py", line 1, in <module>
    from beta import func_b
ImportError: cannot import name 'func_b' from 'beta' (consider renaming '/home/user/circular/beta.py' if it has the same name as a library you intended to import)
```

The traceback shows the loop: `alpha.py` imports `beta.py`, which imports  
`alpha.py` again, and the name `func_b` does not exist yet, because `beta.py`  
has not finished loading. Depending on the Python version, the last line may  
instead say `partially initialized module 'beta' (most likely due to a  
circular import)`; both messages describe the same problem.

The fix is to move the shared code to a third module that both of them  
import, so that the imports go in one direction only. Here, `func_a` is needed  
by `beta`, so it moves to a new module.

Save as `common.py`:

```python
def func_a():
    return "a"
```

Change `beta.py` to import from `common`:

Save as `beta.py` (replace the old content):

```python
from common import func_a


def func_b():
    return "b" + func_a()
```

Change `alpha.py`, which no longer defines `func_a`:

Save as `alpha.py` (replace the old content):

```python
from beta import func_b

print(func_b())
```

```text
$ python alpha.py
ba
```

Now `alpha` imports `beta`, and `beta` imports `common`. Nobody imports back,  
so there is no loop. A good design has dependencies that go in one direction  
only.

<!-- cd receipt -->

## A complete example

*Folder: `receipt` (a new folder; create the sub-folder `shop` inside it)*

The following small project puts the parts of this chapter together. It prints  
a receipt for a shopping cart. Create these four files and the empty-looking  
folder structure first:

```text
receipt/
    main.py
    shop/
        __init__.py
        cart.py
        prices.py
```

The `prices.py` module calculates the price with VAT.

Save as `shop/prices.py`:

```python
"""Helper functions for working with prices."""

VAT_RATE = 0.20


def add_vat(price):
    return round(price * (1 + VAT_RATE), 2)
```

The `cart.py` module defines the shopping cart. It uses a relative import to  
get `add_vat()` from its sibling module.

Save as `shop/cart.py`:

```python
"""A simple shopping cart."""

from .prices import add_vat


class Cart:
    def __init__(self):
        self.items = []

    def add(self, name, price):
        self.items.append((name, price))

    def subtotal(self):
        total = 0
        for name, price in self.items:
            total += price
        return total

    def total(self):
        return add_vat(self.subtotal())
```

The `__init__.py` file makes the public names available directly from the  
`shop` package and lists them in `__all__`.

Save as `shop/__init__.py`:

```python
"""A small package for an online shop."""

from .cart import Cart
from .prices import add_vat

__all__ = ["Cart", "add_vat"]
```

The `main.py` script uses the package. Its code is in the `main()` function,  
which runs only when the file is executed directly.

Save as `main.py`:

```python
"""Print a receipt for a shopping cart."""

from shop import Cart


def print_receipt(cart):
    for name, price in cart.items:
        print(f"{name:<16}{price:>8.2f}")
    print("-" * 24)
    print(f"{'Subtotal':<16}{cart.subtotal():>8.2f}")
    print(f"{'Total with VAT':<16}{cart.total():>8.2f}")


def main():
    cart = Cart()
    cart.add("Python book", 29.90)
    cart.add("Notebook", 3.50)
    cart.add("Pen", 1.20)
    print_receipt(cart)


if __name__ == "__main__":
    main()
```

Run the program from the `receipt` folder:

```text
$ python main.py
Python book        29.90
Notebook            3.50
Pen                 1.20
------------------------
Subtotal           34.60
Total with VAT     41.52
```

Thanks to the main guard, another program can import `main` and call  
`print_receipt()` with its own cart, without printing this receipt.

## Exercises

1. **Your own module.** In `lab`, create `converter.py` with two functions,  
   `km_to_miles(km)` and `miles_to_km(miles)` (1 mile is 1.609344 km). Add a  
   main guard that prints a few test conversions. Then write `trip.py` that  
   imports `converter` and prints the length of a 42 km trip in miles.
2. **Import styles.** Rewrite `trip.py` with  
   `from converter import km_to_miles` and then with  
   `import converter as conv`. Which version do you find most readable?
3. **Private helper.** Add a private function `_round2(value)` to  
   `converter.py` that rounds to two decimal places, and use it in both  
   functions. Add `__all__` with the two public functions.
4. **Extend the package.** In the `receipt` project, add a method  
   `remove(name)` to `Cart`, which deletes an item by its name. Test it in  
   `main.py`.
5. **Find the bug.** A student saves the program `import statistics` and  
   `print(statistics.mean([1, 2, 3]))` as `statistics.py` and gets an error.  
   Explain why, and fix it.

## Summary

| Topic | Example |
| --- | --- |
| Import a module | `import math` |
| Import selected names | `from math import sqrt, pi` |
| Import with an alias | `import statistics as stats` |
| Wildcard import (avoid) | `from math import *` |
| List names in a module | `dir(math)` |
| Module name | `__name__` |
| Main guard | `if __name__ == "__main__":` |
| Module search path | `sys.path` |
| Private name | `_clean` |
| Public names for `*` | `__all__ = ["shout"]` |
| Import from a package | `from shop.prices import add_vat` |
| Relative import | `from .prices import add_vat` |
| Run a module in a package | `python -m shop.cart` |
| Import by name | `importlib.import_module("math")` |
| Lazy import (3.15+) | `lazy import json` |

## References

- [Python Tutorial: Modules](https://docs.python.org/3/tutorial/modules.html)
- [Python Language Reference: The import  
  system](https://docs.python.org/3/reference/import.html)
- [Python Language Reference: The import  
  statement](https://docs.python.org/3/reference/simple_stmts.html#the-import-statement)
- [The Python Standard Library](https://docs.python.org/3/library/index.html)
- [importlib](https://docs.python.org/3/library/importlib.html)
- [PEP 8: Imports](https://peps.python.org/pep-0008/#imports)
- [PEP 810: Explicit lazy imports](https://peps.python.org/pep-0810/)
