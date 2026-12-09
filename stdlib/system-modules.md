# Python system modules

In this lesson, we learn how a Python program can find out things about the computer  
it runs on and how it can work with the operating system. We cover four modules from  
the standard library:

| Module       | What we use it for                                          |
|--------------|-------------------------------------------------------------|
| `os`         | environment variables and basic operating system info       |
| `sys`        | information about Python itself and command-line arguments  |
| `platform`   | which operating system and hardware we are running on       |
| `subprocess` | running other programs from Python                          |

All four modules are part of the standard library. We do not need to install anything;  
we only import them.

> **Note:** Many outputs in this lesson depend on your computer. Your paths, versions,  
> and numbers will be different. The outputs shown here come from a Linux machine.  
> Where Windows behaves differently, we say so.

## The os module

The `os` module is a bridge between Python and the operating system. The name stands  
for *operating system*.

### Reading environment variables

Every running program has a set of *environment variables*. These are simple  
name–value pairs that the operating system gives to the program. For example,  
the `HOME` variable holds the path to the user's home folder, and the `PATH`  
variable holds a list of folders where the system looks for programs.

In Python, environment variables are stored in `os.environ`. It behaves like  
a dictionary.

```python
# env_var.py

import os

home = os.environ.get('HOME')
print(home)

editor = os.environ.get('EDITOR', 'not set')
print(editor)
```

The `get` method works the same way as with a dictionary. It returns the value of  
the variable, or `None` if the variable does not exist. As a second argument, we can  
give a default value that is returned instead of `None`.

```
$ python env_var.py
/home/jan
not set
```

The `EDITOR` variable does not exist on this computer, so we get our default value.

> **Windows:** There is no `HOME` variable on Windows; the home folder is stored  
> in `USERPROFILE`. On Windows, the first line prints `None`.

### Missing variables

We can also use square brackets, as with a dictionary. But if the variable does not  
exist, the program fails.

```python
# env_missing.py

import os

print(os.environ['MY_SECRET_KEY'])
```

```
$ python env_missing.py
Traceback (most recent call last):
  ...
KeyError: 'MY_SECRET_KEY'
```

Use square brackets only when the program cannot work without the variable.  
Otherwise, use `get` with a sensible default value.

### Setting environment variables

We can add or change variables in `os.environ`, and we can check whether a variable  
exists with the `in` operator.

```python
# env_set.py

import os

os.environ['APP_MODE'] = 'debug'
print(os.environ['APP_MODE'])

print('APP_MODE' in os.environ)
print('APP_COLOR' in os.environ)
```

```
$ python env_set.py
debug
True
False
```

The change is visible only inside our program and in programs started from it.  
When the program ends, the variable is gone. The settings of the operating system  
are not changed.

### The PATH variable

The `PATH` variable contains many folders in a single string. The folders are separated  
by a colon `:` on Linux and macOS, and by a semicolon `;` on Windows. We do not have to  
remember which is which: the `os.pathsep` constant holds the correct separator for the  
current system.

```python
# path_dirs.py

import os

path_var = os.environ.get('PATH', '')
dirs = path_var.split(os.pathsep)

print(f'PATH has {len(dirs)} directories:')

for d in dirs:
    print(d)
```

We split the string into a list of folders and print each of them. We use `''` as  
the default value; if `PATH` were missing, `get` would return `None`, and calling  
`split` on `None` would fail.

```
$ python path_dirs.py
PATH has 7 directories:
/home/jan/.local/bin
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
```

When we type a command such as `python` or `git` in the terminal, the system searches  
these folders one by one, from top to bottom.

### Other useful information

```python
# os_info.py

import os

print(os.getcwd())
print(os.name)
print(os.cpu_count())
print(os.sep)
print(os.pathsep)
```

- `os.getcwd()` returns the *current working directory*, the folder the program runs in
- `os.name` is `'posix'` on Linux and macOS, and `'nt'` on Windows
- `os.cpu_count()` returns the number of CPU cores
- `os.sep` is the character that separates folders in a path
- `os.pathsep` is the character that separates paths in `PATH`

```
$ python os_info.py
/home/jan/python/system
posix
8
/
:
```

On Windows, the last two lines would be `\` and `;`.

> **Tip:** For working with files and folders, the `pathlib` module is usually  
> a better choice than `os`. We cover it in the lesson about files.

## The sys module

The `os` module tells us about the operating system. The `sys` module tells us about  
Python itself: which version is running, where it is installed, and how our program  
was started.

### Python version

```python
# py_version.py

import sys

print(sys.version)
print(sys.version_info)
print(sys.version_info.major, sys.version_info.minor)

if sys.version_info < (3, 10):
    print('This program needs Python 3.10 or newer')
else:
    print('Python version is OK')
```

`sys.version` is a long text meant for people. `sys.version_info` is meant for  
programs: it holds the version as separate numbers, so we can compare it.

```python
if sys.version_info < (3, 10):
```

We compare the version with the tuple `(3, 10)`. Python compares the numbers one  
by one: first the major version, then the minor version. This is a common way  
to check that a program runs on a new enough Python.

```
$ python py_version.py
3.13.1 (main, Dec  4 2024, 18:05:56) [GCC 14.2.1]
sys.version_info(major=3, minor=13, micro=1, releaselevel='final', serial=0)
3 13
Python version is OK
```

### Where Python lives

```python
# py_info.py

import sys

print(sys.executable)
print(sys.platform)
```

`sys.executable` is the full path to the Python program that runs our script.  
`sys.platform` is a short name of the platform: `'linux'`, `'win32'`, or `'darwin'`  
(macOS).

```
$ python py_info.py
/usr/bin/python3
linux
```

If you have several Python versions installed, `sys.executable` tells you exactly  
which one is running your code. This is very useful when a module "is installed but  
cannot be found": often it was installed for a different Python.

### Command-line arguments

When we start a program from the terminal, we can write extra words after its name.  
These are called *command-line arguments*. Python stores them in the `sys.argv` list.

```python
# args.py

import sys

print(sys.argv)
print(f'Script name: {sys.argv[0]}')
print(f'Number of arguments: {len(sys.argv) - 1}')

for arg in sys.argv[1:]:
    print(arg)
```

The first item, `sys.argv[0]`, is always the name of the script. The real arguments  
start at index 1, so we use the slice `sys.argv[1:]` to get them.

```
$ python args.py one two "three four"
['args.py', 'one', 'two', 'three four']
Script name: args.py
Number of arguments: 3
one
two
three four
```

The arguments are separated by spaces. If an argument should contain a space, we put  
it in quotes. Note that all arguments are strings, even if we type a number.  
To get a number, we must convert it, for example with `int(sys.argv[1])`.

### Ending a program

The `sys.exit` function ends the program immediately. We can pass it an *exit code*,  
a number that tells the system whether the program succeeded. By convention, `0` means  
success and any other number means an error.

```python
# greet.py

import sys

if len(sys.argv) < 2:
    print('Usage: python greet.py NAME')
    sys.exit(1)

name = sys.argv[1]
print(f'Hello, {name}!')
```

The program needs a name. If we do not give one, it prints a short help message  
and ends with the exit code `1`.

```
$ python greet.py
Usage: python greet.py NAME
$ python greet.py Jan
Hello, Jan!
```

We will see later in this lesson how another program can read the exit code.

### Where Python looks for modules

When we write `import something`, Python searches for the module in the folders listed  
in `sys.path`.

```python
# mod_path.py

import sys

for p in sys.path:
    print(p)
```

```
$ python mod_path.py
/home/jan/python/system
/usr/lib/python313.zip
/usr/lib/python3.13
/usr/lib/python3.13/lib-dynload
/home/jan/.local/lib/python3.13/site-packages
/usr/lib/python3.13/site-packages
```

The first folder is the folder of our script. That is why we can import our own  
modules that sit next to the script. The `site-packages` folders hold modules  
installed with `pip`.

> **Warning:** Because our own folder is searched first, never name your script after  
> a standard module. A file called `random.py` or `json.py` in your folder will  
> be imported instead of the real module, and nothing will work as expected.

### Loaded modules

Python remembers every module it has imported in the `sys.modules` dictionary.

```python
# loaded.py

import sys

print('random' in sys.modules)

import random

print('random' in sys.modules)
print(f'Modules loaded: {len(sys.modules)}')
```

Before the import, the `random` module is not loaded. After the import, it is.

```
$ python loaded.py
False
True
Modules loaded: 45
```

Even this tiny program has dozens of modules loaded. Python loads many of them  
itself when it starts. If a module is imported a second time, Python finds it in  
`sys.modules` and does not load it again.

## The platform module

The `platform` module gives us information about the operating system and the hardware  
in a readable form.

```python
# plat.py

import platform

print(platform.system())
print(platform.release())
print(platform.machine())
print(platform.node())
print(platform.python_version())
print(platform.platform())
```

| Function            | Returns                                                 |
|---------------------|---------------------------------------------------------|
| `system()`          | name of the system: `'Linux'`, `'Windows'`, `'Darwin'`  |
| `release()`         | version of the system                                   |
| `machine()`         | type of processor, for example `'x86_64'` or `'arm64'`  |
| `node()`            | name of the computer on the network                     |
| `python_version()`  | Python version as a short string                        |
| `platform()`        | everything in one line                                  |

```
$ python plat.py
Linux
6.12.4-arch1-1
x86_64
jan-laptop
3.13.1
Linux-6.12.4-arch1-1-x86_64-with-glibc2.40
```

On Windows, the output might look like this:

```
Windows
11
AMD64
JAN-PC
3.13.1
Windows-11-10.0.26100-SP0
```

> **Note:** macOS is reported as `'Darwin'`, the name of the core of the macOS  
> operating system.

### Code for different systems

The most common use of `platform.system()` is to run different code on different  
systems.

```python
# plat_cond.py

import platform

system = platform.system()

if system == 'Windows':
    print('Running on Windows')
elif system == 'Darwin':
    print('Running on macOS')
elif system == 'Linux':
    print('Running on Linux')
else:
    print(f'Running on {system}')
```

```
$ python plat_cond.py
Running on Linux
```

We will use this idea in the next section.

## The subprocess module

The `subprocess` module lets our Python program start other programs, wait for them  
to finish, and read what they printed.

### Running a program

```python
# run_first.py

import subprocess
import sys

subprocess.run([sys.executable, '--version'])
```

The `subprocess.run` function starts a program and waits until it ends. We give  
it the command as a *list*: the first item is the program, the other items are its  
arguments.

Here we run Python itself with the `--version` argument. We use `sys.executable`  
instead of simply `'python'`, because the name of the Python command differs between  
systems (`python`, `python3`, `py`). `sys.executable` always points to the Python that  
is running right now, so this example works everywhere.

```
$ python run_first.py
Python 3.13.1
```

The text was printed by the second Python program directly to the terminal.

### Capturing the output

Usually, we want to use the output in our program rather than just see it.

```python
# run_capture.py

import subprocess
import sys

result = subprocess.run([sys.executable, '--version'],
                        capture_output=True, text=True)

print(f'Return code: {result.returncode}')
print(f'Output: {result.stdout.strip()}')
```

We add two arguments:

- `capture_output=True` stores the output instead of printing it
- `text=True` gives us the output as a string instead of bytes

The `run` function returns a result object. Its `stdout` attribute holds the output,  
and `returncode` holds the exit code of the program. We call `strip` to remove the  
newline at the end of the output.

```
$ python run_capture.py
Return code: 0
Output: Python 3.13.1
```

The exit code `0` means the program ended successfully.

### Using the output

Now that the output is in a variable, we can work with it. In this example, we ask  
another Python program to compute something and use the answer.

```python
# run_code.py

import subprocess
import sys

code = 'print(sum(range(1, 101)))'

result = subprocess.run([sys.executable, '-c', code],
                        capture_output=True, text=True)

print(f'The sum of 1..100 is {result.stdout.strip()}')
```

The `-c` option tells Python to run the code given as a string.

```
$ python run_code.py
The sum of 1..100 is 5050
```

Note that `result.stdout` is always a string. If we needed a number, we would convert  
it with `int`.

### When a program fails

Earlier, we wrote a program that ended with `sys.exit(1)` on an error. Let's see how  
`subprocess` reports such a failure.

```python
# run_fail.py

import subprocess
import sys

result = subprocess.run([sys.executable, '-c', 'import sys; sys.exit(3)'])
print(f'Return code: {result.returncode}')

try:
    subprocess.run([sys.executable, '-c', 'import sys; sys.exit(3)'], check=True)
except subprocess.CalledProcessError as e:
    print(f'The command failed with code {e.returncode}')
```

We run a tiny program that ends with the exit code `3`.

By default, `run` does not complain about a failed program. It is our job to check  
`returncode`. If we add `check=True`, a failed program raises the  
`CalledProcessError` exception instead, which we can catch with `try/except`.

```
$ python run_fail.py
Return code: 3
The command failed with code 3
```

### When a program does not exist

If the program cannot be found at all, `run` raises `FileNotFoundError`.

```python
# run_missing.py

import subprocess

try:
    subprocess.run(['no-such-program'])
except FileNotFoundError:
    print('The program was not found')
```

```
$ python run_missing.py
The program was not found
```

### Different commands on different systems

The same task often needs a different command on each system. To list files, Linux  
and macOS use `ls`, while Windows uses `dir`. Here we combine `platform` and  
`subprocess`.

```python
# run_ls.py

import platform
import subprocess

if platform.system() == 'Windows':
    cmd = ['cmd', '/c', 'dir', '/b']
else:
    cmd = ['ls']

result = subprocess.run(cmd, capture_output=True, text=True)
files = result.stdout.splitlines()

print(f'Found {len(files)} files')
print(files[:3])
```

On Windows, `dir` is not a separate program; it is built into the command prompt  
`cmd`. So we start `cmd` and tell it with `/c` to run `dir`. The `/b` option prints  
only the file names. The `splitlines` method splits the output into a list of lines.

```
$ python run_ls.py
Found 20 files
['args.py', 'env_missing.py', 'env_set.py']
```

> **Tip:** This example shows how `subprocess` works, but to list files you do not  
> need an external program at all. Python can do it itself, and the same code works  
> on every system. We learn how in the lesson about files.

### A word about shell=True

In other tutorials, you may see commands written as a single string with  
`shell=True`:

```python
subprocess.run('ls -l', shell=True)
```

This runs the command through the system shell. It is convenient, but it is easy  
to make mistakes with spaces and quotes, and it is dangerous if any part of the command  
comes from the user. Stick to the list form shown in this lesson.

## Putting it all together

The following program uses all four modules to print a short report about the computer.

```python
# sysreport.py

import os
import platform
import subprocess
import sys


def main():
    print('=== System report ===')
    print(f'Operating system: {platform.system()} {platform.release()}')
    print(f'Machine:          {platform.machine()}')
    print(f'CPU cores:        {os.cpu_count()}')
    print(f'Current folder:   {os.getcwd()}')

    print()
    print('=== Python ===')
    print(f'Version:          {platform.python_version()}')
    print(f'Executable:       {sys.executable}')

    path_dirs = os.environ.get('PATH', '').split(os.pathsep)
    python_dirs = [d for d in path_dirs if 'python' in d.lower()]

    print(f'PATH entries:     {len(path_dirs)}')
    print(f'Python in PATH:   {len(python_dirs)}')

    for d in python_dirs:
        print(f'  {d}')

    print()
    print('=== Tools ===')

    result = subprocess.run([sys.executable, '-m', 'pip', '--version'],
                            capture_output=True, text=True)
    print(f'pip: {result.stdout.strip()}')

    try:
        result = subprocess.run(['git', '--version'],
                                capture_output=True, text=True)
        print(f'git: {result.stdout.strip()}')
    except FileNotFoundError:
        print('git: not installed')


if __name__ == '__main__':
    main()
```

A few things to notice:

- We find the folders in `PATH` whose name contains "python". We compare in lowercase,  
  because on Windows the folder is usually called `Python313`.
- We run `pip` as `python -m pip`. This is the reliable way to reach the `pip` that  
  belongs to the running Python.
- `git` may not be installed, so we catch `FileNotFoundError`.

```
$ python sysreport.py
=== System report ===
Operating system: Linux 6.12.4-arch1-1
Machine:          x86_64
CPU cores:        8
Current folder:   /home/jan/python/system

=== Python ===
Version:          3.13.1
Executable:       /usr/bin/python3
PATH entries:     7
Python in PATH:   0

=== Tools ===
pip: pip 24.3.1 from /usr/lib/python3.13/site-packages/pip (python 3.13)
git: git version 2.47.1
```

On Linux, Python is usually installed in `/usr/bin`, so no `PATH` entry contains  
"python". On Windows, you will typically see one or two entries such as  
`C:\Users\jan\AppData\Local\Programs\Python\Python313\`.

## Summary

- `os.environ` holds environment variables; read them with `get` and a default value.
- `os.pathsep` and `os.sep` hide the differences between Windows and other systems.
- `sys.version_info` lets us check the Python version; `sys.executable` shows which  
  Python is running.
- `sys.argv` holds command-line arguments as strings; `sys.argv[0]` is the script name.
- `sys.exit(code)` ends the program; `0` means success.
- `platform.system()` tells us the operating system.
- `subprocess.run([...], capture_output=True, text=True)` runs a program and gives us  
  its output and exit code.
- Use `check=True` to turn a failed command into an exception.

## Exercises

1. Write a program that prints the value of the `USERNAME` variable on Windows, or  
   `USER` on Linux and macOS. Use `platform.system()` to decide which one to read.
2. Write a program that prints only the folders in `PATH` that really exist.  
   Hint: `os.path.isdir(folder)` returns `True` for an existing folder.
3. Write a program `add.py` that takes two numbers as command-line arguments and prints  
   their sum. If the user does not give exactly two arguments, print a usage message  
   and end with the exit code `1`.
4. Write a program that runs your `add.py` from exercise 3 with `subprocess`, once with  
   correct arguments and once without arguments, and prints the exit code each time.
5. Extend `sysreport.py` so that it also checks whether `node` and `java` are  
   installed and prints their versions. Note: `java -version` prints its version  
   to `stderr`, not `stdout`. Find out how to read it from the result object.
