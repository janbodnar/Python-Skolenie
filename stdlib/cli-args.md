# Command-line arguments with argparse and click

In this article we learn how to write Python programs that accept arguments from  
the command line. We start with the raw `sys.argv` list, then move to the  
built-in `argparse` module, and finally to the popular third-party `click`  
library.  

## What are command-line arguments

When we run a program in a terminal, we can type extra words after its name.  
These words are *command-line arguments*. They let the user change what the  
program does without editing its code.  

```
$ ./greet.py --name Jan --times 3
```

There are three kinds of arguments:  

- *positional arguments* are identified by their position, such as a file name  
- *options* have a name and a value, such as `--times 3`  
- *flags* are options without a value; they are either present or absent, such  
  as `--verbose`  

Options usually have a short form with one dash (`-t`) and a long form with two  
dashes (`--times`). Both mean the same thing.  

## Why not just use sys.argv

Python stores the command-line words in the `sys.argv` list. The first element  
is the name of the program; the rest are the arguments.  

```python
import sys

print(sys.argv)
```

The program prints the list.  

```
$ ./argv_show.py hello 42 --name Jan
['argv_show.py', 'hello', '42', '--name', 'Jan']
```

All values are strings, even `42`, and `sys.argv` knows nothing about options:  
`--name` and `Jan` are just two separate words.  

It is tempting to take the values from the list directly.  

```python
import sys

name = sys.argv[1]
times = int(sys.argv[2])

for _ in range(times):
    print(f'Hello {name}!')
```

This works as long as the user types exactly what we expect.  

```
$ ./greet_argv.py Jan 2
Hello Jan!
Hello Jan!
$ ./greet_argv.py Jan
Traceback (most recent call last):
  ...
IndexError: list index out of range
$ ./greet_argv.py Jan two
Traceback (most recent call last):
  ...
ValueError: invalid literal for int() with base 10: 'two'
```

A missing value or a wrong type ends with a traceback, which tells the user  
nothing about how to run the program. Even `--help` crashes. Now the same  
program with `argparse`:  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('name')
parser.add_argument('times', type=int)

args = parser.parse_args()

for _ in range(args.times):
    print(f'Hello {args.name}!')
```

We describe the arguments and let the module do the checking.  

```
$ ./greet_argparse.py Jan
usage: greet_argparse.py [-h] name times
greet_argparse.py: error: the following arguments are required: times
$ ./greet_argparse.py Jan two
usage: greet_argparse.py [-h] name times
greet_argparse.py: error: argument times: invalid int value: 'two'
```

The errors are short and clear, the conversion to an integer is done for us, and  
the program gets a `--help` option for free. This is the reason to use a library  
for command-line arguments.  

## Overview of the argparse module

The `argparse` module is part of the standard library; there is nothing to  
install. The following table lists its most important parts.  

| Name | Description |
|---|---|
| `ArgumentParser` | creates a parser, the object that knows the program's arguments |
| `add_argument` | adds a positional argument, an option, or a flag |
| `parse_args` | reads the command line and returns the values |
| `add_mutually_exclusive_group` | creates a group of options that cannot be used together |
| `add_subparsers` | adds subcommands, such as `git add` and `git commit` |
| `error` | prints a usage message and an error, and exits |

The most common parameters of `add_argument` are:  

| Parameter | Description |
|---|---|
| `type` | converts the value, e.g. `int`, `float`, or `Path` |
| `default` | the value used when the option is not given |
| `required` | makes an option mandatory |
| `help` | the text shown in the help |
| `action` | what to do with the argument, e.g. `'store_true'` |
| `choices` | the list of allowed values |
| `nargs` | the number of values |
| `dest` | the name of the attribute that holds the value |
| `metavar` | the name of the value in help and error messages |

## Our first parser

Every `argparse` program follows the same three steps: create a parser, describe  
the arguments, and parse the command line.  

```python
import argparse

parser = argparse.ArgumentParser(description='Greets a person.')
parser.add_argument('name', help='name of the person to greet')

args = parser.parse_args()

print(f'Hello {args.name}!')
```

The name `name` does not start with a dash, so it is a positional argument. The  
`parse_args` method returns an object, and each argument becomes its attribute:  
`args.name`.  

```
$ ./hello.py Jan
Hello Jan!
$ ./hello.py --help
usage: hello.py [-h] name

Greets a person.

positional arguments:
  name        name of the person to greet

options:
  -h, --help  show this help message and exit
```

The help is built from the `description` and the `help` texts. Write them; they  
are the documentation of your program.  

> **Note:** Python versions before 3.10 print `optional arguments:` instead of  
> `options:`.  

## Argument types

All command-line values are strings. The `type` parameter converts them.  

```python
import argparse

parser = argparse.ArgumentParser(
    description='Computes the area of a rectangle.')
parser.add_argument('width', type=int, help='width of the rectangle')
parser.add_argument('height', type=int, help='height of the rectangle')

args = parser.parse_args()

print(f'The area is {args.width * args.height}')
```

Positional arguments are taken in the order in which they were added: first the  
width, then the height.  

```
$ ./rectangle.py 4 5
The area is 20
$ ./rectangle.py 4 five
usage: rectangle.py [-h] width height
rectangle.py: error: argument height: invalid int value: 'five'
```

Without `type=int`, the values would be the strings `'4'` and `'5'`, and the  
multiplication would fail.  

## Options and default values

An argument whose name starts with a dash is an option. Options can be given in  
any order and can be left out.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-n', '--name', default='stranger', help='who to greet')
parser.add_argument('-t', '--times', type=int, default=1,
                    help='how many times to greet')

args = parser.parse_args()

for _ in range(args.times):
    print(f'Hello {args.name}!')
```

The attribute name is taken from the long form: `--times` becomes `args.times`.  
When the user leaves an option out, its `default` is used; without a default,  
the value is `None`.  

```
$ ./greet.py
Hello stranger!
$ ./greet.py -n Jan -t 2
Hello Jan!
Hello Jan!
$ ./greet.py --times=2 --name=Lucy
Hello Lucy!
Hello Lucy!
```

The long form can also be written with an equals sign: `--times=2`.  

An option can be made mandatory with `required=True`.  

```python
parser.add_argument('-u', '--user', required=True, help='user name')
```

A missing required option is reported as an error.  

```
$ ./login.py
usage: login.py [-h] -u USER
login.py: error: the following arguments are required: -u/--user
```

If a value is always needed, a positional argument is usually the simpler  
choice.  

## Flags

A flag is created with `action='store_true'`. Its value is `True` when the flag  
is present and `False` otherwise.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('value', type=int, help='number to cube')
parser.add_argument('-v', '--verbose', action='store_true',
                    help='show a full sentence')

args = parser.parse_args()

cubed = args.value ** 3

if args.verbose:
    print(f'{args.value} cubed is {cubed}')
else:
    print(cubed)
```

The program prints the cube of a number, optionally in a full sentence.  

```
$ ./cube.py 3
27
$ ./cube.py -v 4
4 cubed is 64
```

## Allowed values

The `choices` parameter limits an argument to a list of values.  

```python
import argparse

parser = argparse.ArgumentParser(description='Converts temperatures.')
parser.add_argument('degrees', type=float, help='the temperature')
parser.add_argument('--to', choices=['c', 'f'], default='f',
                    help='target scale: c or f (default: f)')

args = parser.parse_args()

if args.to == 'f':
    result = args.degrees * 9 / 5 + 32
    print(f'{args.degrees} °C = {result:.1f} °F')
else:
    result = (args.degrees - 32) * 5 / 9
    print(f'{args.degrees} °F = {result:.1f} °C')
```

The program converts between Celsius and Fahrenheit.  

```
$ ./convert.py 100
100.0 °C = 212.0 °F
$ ./convert.py 212 --to c
212.0 °F = 100.0 °C
$ ./convert.py 20 --to k
usage: convert.py [-h] [--to {c,f}] degrees
convert.py: error: argument --to: invalid choice: 'k' (choose from 'c', 'f')
```

The error message lists the valid values.  

## Several values

The `nargs` parameter sets the number of values an argument takes. The value is  
then a list.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('nums', type=int, nargs='+', help='numbers to add')

args = parser.parse_args()

print(args.nums)
print(f'The sum is {sum(args.nums)}')
```

With `nargs='+'`, the argument takes one or more values.  

```
$ ./total.py 1 2 3 4 5
[1, 2, 3, 4, 5]
The sum is 15
```

| Value | Meaning |
|---|---|
| `N` | exactly N values, e.g. `2` |
| `'?'` | zero or one value |
| `'*'` | zero or more values |
| `'+'` | one or more values |

Sometimes it is more natural to repeat an option. The `append` action collects  
the values into a list.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-n', '--name', dest='names', action='append',
                    help='a name to greet; can be repeated')

args = parser.parse_args()

for name in args.names:
    print(f'Hello {name}!')
```

The `dest` parameter renames the attribute; it holds several names, so we call  
it `names`.  

```
$ ./appending.py -n Peter -n Lucy --name Jane
Hello Peter!
Hello Lucy!
Hello Jane!
```

A related action is `count`, which counts how many times a flag appears. It is  
typically used for verbosity levels: `-v`, `-vv`, `-vvv`.  

```python
parser.add_argument('-v', '--verbose', action='count', default=0)
```

With `-vvv`, the value of `args.verbose` is 3. The `default=0` is needed;  
otherwise the value would be `None` when the flag is missing.  

## Mutually exclusive options

Some options do not make sense together. We put them into a mutually exclusive  
group.  

```python
import argparse

parser = argparse.ArgumentParser()
group = parser.add_mutually_exclusive_group()
group.add_argument('--short', action='store_true', help='short report')
group.add_argument('--long', action='store_true', help='long report')

args = parser.parse_args()

if args.short:
    print('Short report')
elif args.long:
    print('Long report with many details')
else:
    print('Normal report')
```

The options are added to the group instead of to the parser.  

```
$ ./report.py --short
Short report
$ ./report.py --short --long
usage: report.py [-h] [--short | --long]
report.py: error: argument --long: not allowed with argument --short
```

The `|` in the usage line means "one or the other". If one of the options must  
always be given, create the group with `required=True`.  

## Working with files

The `pathlib.Path` class can be used as a type. The following program is a  
simple version of the Unix `head` command; it prints the first lines of a file.  

```
$ cat words.txt
sky
top
forest
wood
lake
wood
cloud
rock
```

We use this small test file.  

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser(description='Shows the first lines of a file.')
parser.add_argument('file', type=Path, help='file to read')
parser.add_argument('-n', '--lines', type=int, default=5,
                    help='number of lines to show (default: 5)')

args = parser.parse_args()

if not args.file.exists():
    parser.error(f'file {args.file} does not exist')

lines = args.file.read_text().splitlines()

for line in lines[:args.lines]:
    print(line)
```

Thanks to `type=Path`, `args.file` is a `Path` object with methods such as  
`exists` and `read_text`.  

```python
if not args.file.exists():
    parser.error(f'file {args.file} does not exist')
```

`argparse` does not check whether the file exists. We do it ourselves and report  
the problem with `parser.error`, which prints the usage line and our message,  
and exits.  

```
$ ./head.py words.txt -n 2
sky
top
$ ./head.py missing.txt
usage: head.py [-h] [-n LINES] file
head.py: error: file missing.txt does not exist
```

## Subcommands

Larger tools have several commands, each with its own arguments, like `git add`  
and `git commit`. In `argparse` they are created with `add_subparsers`.  

```python
import argparse

parser = argparse.ArgumentParser(description='A tiny task manager.')
subparsers = parser.add_subparsers(dest='command', required=True)

add_parser = subparsers.add_parser('add', help='add a new task')
add_parser.add_argument('task', help='text of the task')

list_parser = subparsers.add_parser('list', help='list all tasks')
list_parser.add_argument('--done', action='store_true',
                         help='show only finished tasks')

args = parser.parse_args()

if args.command == 'add':
    print(f'Adding task: {args.task}')
elif args.command == 'list':
    if args.done:
        print('Listing finished tasks')
    else:
        print('Listing all tasks')
```

Each subcommand gets its own small parser, and we add arguments to it in the  
usual way. With `dest='command'`, the name of the chosen subcommand is stored in  
`args.command`.  

```
$ ./todo.py add "Buy milk"
Adding task: Buy milk
$ ./todo.py list --done
Listing finished tasks
$ ./todo.py -h
usage: todo.py [-h] {add,list} ...

A tiny task manager.

positional arguments:
  {add,list}
    add       add a new task
    list      list all tasks

options:
  -h, --help  show this help message and exit
```

The quotes around `"Buy milk"` keep the two words together as one argument.  

## The click library

`click` is a third-party library for command-line programs. Instead of creating  
a parser, we write an ordinary function and describe its arguments with  
*decorators*, the lines starting with `@` above the function.  

```
$ pip install click
```

| Name | Description |
|---|---|
| `@click.command` | turns a function into a command |
| `@click.argument` | adds a positional argument |
| `@click.option` | adds an option or a flag |
| `@click.group` | creates a command with subcommands |
| `click.echo` | prints a value, like `print` |
| `click.secho` | prints a value in colour |
| `click.Choice` | a type that allows only listed values |
| `click.IntRange` | a type that allows only numbers in a range |
| `click.Path` | a type for file and directory paths |

## Our first click command

Here is the greeting program written with `click`.  

```python
import click


@click.command()
@click.argument('name')
def hello(name):
    """Greets a person."""
    click.echo(f'Hello {name}!')


if __name__ == '__main__':
    hello()
```

The `@click.command` decorator turns the function into a command, and  
`@click.argument` adds a positional argument. Its value is passed to the  
function as a parameter of the same name; there is no `args` object. The  
docstring becomes the description in the help.  

```python
if __name__ == '__main__':
    hello()
```

We call the function without arguments; `click` reads the command line and fills  
them in.  

```
$ ./hello.py Jan
Hello Jan!
$ ./hello.py
Usage: hello.py [OPTIONS] NAME
Try 'hello.py --help' for help.

Error: Missing argument 'NAME'.
```

Note that `click` provides only `--help` by default, not `-h`.  

## Options in click

Options are added with `@click.option`.  

```python
import click


@click.command()
@click.option('-n', '--name', default='stranger', help='Who to greet.')
@click.option('-t', '--times', default=1, help='How many times to greet.')
def greet(name, times):
    """Greets a person several times."""
    for _ in range(times):
        click.echo(f'Hello {name}!')


if __name__ == '__main__':
    greet()
```

We did not write `type=int` for `--times`. When an option has a default value,  
`click` takes the type from it.  

```
$ ./greet.py -n Jan -t 2
Hello Jan!
Hello Jan!
$ ./greet.py --help
Usage: greet.py [OPTIONS]

  Greets a person several times.

Options:
  -n, --name TEXT      Who to greet.
  -t, --times INTEGER  How many times to greet.
  --help               Show this message and exit.
$ ./greet.py -t many
Usage: greet.py [OPTIONS]
Try 'greet.py --help' for help.

Error: Invalid value for '-t' / '--times': 'many' is not a valid integer.
```

The help shows the type of each option. Required options are created with  
`required=True`, as in `argparse`.  

## Prompts

If an option is missing, `click` can ask the user for it. `argparse` has no such  
feature.  

```python
import click


@click.command()
@click.option('--name', prompt='Your name', help='Who to greet.')
@click.option('--age', prompt='Your age', type=int, help='Age in years.')
def ask(name, age):
    click.echo(f'{name} is {age} years old')


if __name__ == '__main__':
    ask()
```

The `prompt` parameter is the question to ask.  

```
$ ./ask.py
Your name: Jan
Your age: abc
Error: 'abc' is not a valid integer.
Your age: 30
Jan is 30 years old
$ ./ask.py --name Jan --age 30
Jan is 30 years old
```

An invalid value is asked again. When the values are on the command line, there  
is nothing to ask.  

For passwords, we add `hide_input=True`, so that the typed characters are not  
shown, and `confirmation_prompt=True`, which asks for the value twice.  

```python
@click.option('--password', prompt=True, hide_input=True,
              confirmation_prompt=True)
```

With `prompt=True`, the question is made from the option name: `Password:`.  

## Flags, choices, and ranges

A flag is an option with `is_flag=True`. Allowed values are given as the  
`click.Choice` type.  

```python
import click


@click.command()
@click.argument('degrees', type=float)
@click.option('--to', type=click.Choice(['c', 'f']), default='f',
              show_default=True, help='Target scale.')
def convert(degrees, to):
    """Converts temperatures."""
    if to == 'f':
        result = degrees * 9 / 5 + 32
        click.echo(f'{degrees} °C = {result:.1f} °F')
    else:
        result = (degrees - 32) * 5 / 9
        click.echo(f'{degrees} °F = {result:.1f} °C')


if __name__ == '__main__':
    convert()
```

The `show_default=True` parameter adds the default value to the help.  

```
$ ./convert.py 20 --to k
Usage: convert.py [OPTIONS] DEGREES
Try 'convert.py --help' for help.

Error: Invalid value for '--to': 'k' is not one of 'c', 'f'.
$ ./convert.py --help
Usage: convert.py [OPTIONS] DEGREES

  Converts temperatures.

Options:
  --to [c|f]  Target scale.  [default: f]
  --help      Show this message and exit.
```

For numbers, the `click.IntRange` type checks that the value lies within a  
range.  

```python
import random

import click


@click.command()
@click.option('-n', '--count', type=click.IntRange(1, 10), default=3,
              show_default=True, help='How many numbers (1-10).')
def rng(count):
    for _ in range(count):
        click.echo(random.randint(1, 100))


if __name__ == '__main__':
    rng()
```

The program prints between 1 and 10 random numbers.  

```
$ ./rng.py -n 20
Usage: rng.py [OPTIONS]
Try 'rng.py --help' for help.

Error: Invalid value for '-n' / '--count': 20 is not in the range 1<=x<=10.
```

In `argparse`, we would have to check the range ourselves.  

## Several values in click

For a positional argument with any number of values, we use `nargs=-1`.  

```python
import click


@click.command()
@click.argument('nums', type=int, nargs=-1, required=True)
def total(nums):
    click.echo(nums)
    click.echo(f'The sum is {sum(nums)}')


if __name__ == '__main__':
    total()
```

The values arrive as a tuple. `nargs=-1` also accepts zero values, so we add  
`required=True` to require at least one.  

```
$ ./total.py 1 2 3
(1, 2, 3)
The sum is 6
```

Repeated options use `multiple=True`, and counted flags use `count=True`.  

```python
@click.option('-n', '--name', 'names', multiple=True)
@click.option('-v', '--verbose', count=True)
```

The third string, `'names'`, is the name of the function parameter; it does the  
same job as `dest` in `argparse`.  

## Files in click

The `click.Path` type can check that a file exists before our function runs.  

```python
import click


@click.command()
@click.argument('file', type=click.Path(exists=True, dir_okay=False))
@click.option('-n', '--lines', default=5, show_default=True,
              help='Number of lines to show.')
def head(file, lines):
    """Shows the first lines of a FILE."""
    with open(file) as f:
        for i, line in enumerate(f):
            if i == lines:
                break
            click.echo(line, nl=False)


if __name__ == '__main__':
    head()
```

With `exists=True`, a missing file is an error; with `dir_okay=False`, a  
directory is rejected too. Each line read from the file already ends with a  
newline, so we pass `nl=False` to `echo`.  

```
$ ./head.py words.txt -n 3
sky
top
forest
$ ./head.py missing.txt
Usage: head.py [OPTIONS] FILE
Try 'head.py --help' for help.

Error: Invalid value for 'FILE': File 'missing.txt' does not exist.
```

## Confirmation and colours

Before a program does something dangerous, it should ask the user. The  
`confirmation_option` decorator does this in one line.  

```python
import click


@click.command()
@click.confirmation_option(prompt='Do you really want to delete all files?')
def cleanup():
    click.echo('All files deleted (not really, this is a demo).')


if __name__ == '__main__':
    cleanup()
```

If the user does not answer yes, the program stops.  

```
$ ./cleanup.py
Do you really want to delete all files? [y/N]: n
Aborted!
$ ./cleanup.py --yes
All files deleted (not really, this is a demo).
```

The decorator also adds a `--yes` option, which skips the question; this is  
useful in scripts.  

The `click.secho` function prints coloured text.  

```python
click.secho('Success!', fg='green')
click.secho('Warning!', fg='yellow', bold=True)
click.secho('Error!', fg='white', bg='red')
```

`fg` sets the text colour, `bg` the background colour.  

## Command groups

Subcommands are where `click` shines. We create a group with `@click.group` and  
attach commands to it.  

```python
import click


@click.group()
def cli():
    """A tiny task manager."""


@cli.command()
@click.argument('task')
def add(task):
    """Add a new task."""
    click.echo(f'Adding task: {task}')


@cli.command(name='list')
@click.option('--done', is_flag=True, help='Show only finished tasks.')
def list_tasks(done):
    """List all tasks."""
    if done:
        click.echo('Listing finished tasks')
    else:
        click.echo('Listing all tasks')


if __name__ == '__main__':
    cli()
```

Each subcommand is its own function, and `click` calls the right one; there is  
no `if args.command == ...` chain. We named the function `list_tasks`, because  
`list` is a built-in function; the `name` parameter sets the command name.  

```
$ ./todo.py
Usage: todo.py [OPTIONS] COMMAND [ARGS]...

  A tiny task manager.

Options:
  --help  Show this message and exit.

Commands:
  add   Add a new task.
  list  List all tasks.
$ ./todo.py add "Buy milk"
Adding task: Buy milk
```

Without a command, `click` shows the help with the list of commands.  

## A word counter

Finally, we write one practical program with both libraries: a simple version of  
the Unix `wc` command, which counts lines, words, and characters in files.  
Without options it shows all three counts; the `-l`, `-w`, and `-c` flags select  
them.  

```
$ cat poem.txt
The sky is blue.
The forest is green.
```

Together with `words.txt`, we use this file for testing.  

```python
import argparse
from pathlib import Path


def parse_arguments():
    parser = argparse.ArgumentParser(
        description='Counts lines, words, and characters in files.')
    parser.add_argument('files', type=Path, nargs='+', help='files to count')
    parser.add_argument('-l', '--lines', action='store_true',
                        help='show only the number of lines')
    parser.add_argument('-w', '--words', action='store_true',
                        help='show only the number of words')
    parser.add_argument('-c', '--chars', action='store_true',
                        help='show only the number of characters')
    return parser.parse_args()


def count(path):
    text = path.read_text()
    return len(text.splitlines()), len(text.split()), len(text)


def main():
    args = parse_arguments()

    # with no flag given, show everything
    show_all = not (args.lines or args.words or args.chars)

    for path in args.files:
        if not path.is_file():
            print(f'{path}: no such file')
            continue

        lines, words, chars = count(path)
        parts = []

        if args.lines or show_all:
            parts.append(f'{lines:>5}')
        if args.words or show_all:
            parts.append(f'{words:>5}')
        if args.chars or show_all:
            parts.append(f'{chars:>5}')

        print(' '.join(parts), path)


main()
```

The `argparse` version. The `count` function returns three numbers as a tuple,  
and the `>5` format aligns each number in a five-character column.  

```
$ ./wc.py words.txt poem.txt
    8     8    41 words.txt
    2     8    38 poem.txt
$ ./wc.py -wc poem.txt
    8    38 poem.txt
$ ./wc.py nope.txt
nope.txt: no such file
```

Short flags can be joined: `-wc` is the same as `-w -c`.  

```python
from pathlib import Path

import click


def count(path):
    text = path.read_text()
    return len(text.splitlines()), len(text.split()), len(text)


@click.command()
@click.argument('files', nargs=-1, required=True,
                type=click.Path(exists=True, dir_okay=False, path_type=Path))
@click.option('-l', '--lines', 'show_lines', is_flag=True,
              help='Show only the number of lines.')
@click.option('-w', '--words', 'show_words', is_flag=True,
              help='Show only the number of words.')
@click.option('-c', '--chars', 'show_chars', is_flag=True,
              help='Show only the number of characters.')
def wc(files, show_lines, show_words, show_chars):
    """Counts lines, words, and characters in FILES."""

    # with no flag given, show everything
    show_all = not (show_lines or show_words or show_chars)

    for path in files:
        lines, words, chars = count(path)
        parts = []

        if show_lines or show_all:
            parts.append(f'{lines:>5}')
        if show_words or show_all:
            parts.append(f'{words:>5}')
        if show_chars or show_all:
            parts.append(f'{chars:>5}')

        click.echo(' '.join(parts) + f' {path}')


if __name__ == '__main__':
    wc()
```

The `click` version. The `count` function is unchanged; only the argument  
handling differs. `click.Path` checks the files, and `path_type=Path` gives us  
`Path` objects. The parameters are renamed to `show_lines` and so on, so that  
they do not clash with the `lines` variable.  

```
$ ./wc.py -lw poem.txt
    2     8 poem.txt
$ ./wc.py nope.txt
Usage: wc.py [OPTIONS] FILES...
Try 'wc.py --help' for help.

Error: Invalid value for 'FILES...': File 'nope.txt' does not exist.
```

Notice the difference: the `argparse` version skips a missing file, while the  
`click` version refuses to start. Both are valid design decisions.  

## Summary

| Task | argparse | click |
|---|---|---|
| Installation | built in | `pip install click` |
| Positional argument | `add_argument('name')` | `@click.argument('name')` |
| Option | `add_argument('-n', '--name')` | `@click.option('-n', '--name')` |
| Type | `type=int` | `type=int`, or from the default |
| Required option | `required=True` | `required=True` |
| Flag | `action='store_true'` | `is_flag=True` |
| Allowed values | `choices=['a', 'b']` | `type=click.Choice(['a', 'b'])` |
| One or more values | `nargs='+'` | `nargs=-1, required=True` |
| Repeated option | `action='append'` | `multiple=True` |
| Counted flag | `action='count', default=0` | `count=True` |
| Existing file | check it yourself | `click.Path(exists=True)` |
| Ask the user | not available | `prompt='Question'` |
| Subcommands | `add_subparsers` | `@click.group` |
| Values are in | the `args` object | function parameters |

In this article we have learned how to read command-line arguments in Python. We  
have seen why `sys.argv` alone is not enough, and we have built programs with  
positional arguments, options, flags, types, and subcommands, first with  
`argparse` and then with `click`. Use `argparse` for small scripts and whenever  
you cannot install extra packages; choose `click` for larger tools, where its  
decorators, prompts, and file checks keep the code short.
