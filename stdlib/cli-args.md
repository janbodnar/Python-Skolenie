# Command-line arguments in Python: argparse and click

In this lesson we learn how to write Python programs that accept arguments from  
the command line. We go slowly, one small step at a time. Every example is a  
short, complete program that you can save to a file and run.  

We cover two tools:  

- `argparse`, which is part of Python's standard library  
- `click`, a popular third-party library  

We start with `argparse`, because it is always available. Then we write the same  
kinds of programs with `click` and compare the two.  

## What are command-line arguments

When we run a program in a terminal, we can type extra words after its name.  
These words are called *command-line arguments*.  

```
$ python greet.py Jan
```

Here `greet.py` is the program and `Jan` is an argument. Arguments let the user  
change what a program does without editing its code. You already know many  
programs that work this way: `ls -l`, `git commit -m "message"`, or  
`pip install requests`.  

Arguments come in a few kinds:  

- *positional arguments* are identified by their position, such as `Jan` above  
- *options* start with a dash and have a name, such as `-n 5` or `--lines 5`  
- *flags* are options without a value; they are either present or absent, such  
  as `--verbose`  

Options usually come in two forms: a short form with one dash and one letter  
(`-n`), and a long form with two dashes and a word (`--lines`). Both forms mean  
the same thing. The short one is quicker to type, the long one is easier to  
read.  

> **Note:** in this lesson we run the programs with `python program.py`. On some  
> systems the command is `python3` instead of `python`. On Windows, you can also  
> use `py`.  

## The sys.argv list

Before we use any library, let us see what Python gives us on its own. The `sys`  
module has a list called `argv` which holds all the command-line words.  

```python
import sys

print(sys.argv)
```

The program prints the list.  

```
$ python argv_show.py
['argv_show.py']
$ python argv_show.py hello 42 --name Jan
['argv_show.py', 'hello', '42', '--name', 'Jan']
```

The first element is always the name of the program. The rest are the arguments,  
in the order the user typed them.  

Notice two things. First, every argument is a string, even `42`. Second,  
`sys.argv` knows nothing about options: `--name` and `Jan` are just two separate  
words. If we wanted to handle options, check for missing values, convert  
numbers, and print help, we would have to write all that code ourselves. This is  
exactly the work that `argparse` and `click` do for us.  

## Part 1: argparse

The `argparse` module is part of the standard library, so there is nothing to  
install. Working with it always follows the same three steps:  

- create a parser with `argparse.ArgumentParser`  
- describe each argument with `add_argument`  
- parse the command line with `parse_args`  

## Our first argparse program

We write a program which greets a person by name.  

```python
import argparse

parser = argparse.ArgumentParser(description='Greets a person.')
parser.add_argument('name', help='name of the person to greet')

args = parser.parse_args()

print(f'Hello {args.name}!')
```

Let us go through the program line by line.  

```python
import argparse
```

We import the module.  

```python
parser = argparse.ArgumentParser(description='Greets a person.')
```

We create a parser. The parser is the object that knows which arguments our  
program accepts. The `description` is a short text shown in the help.  

```python
parser.add_argument('name', help='name of the person to greet')
```

We add one argument called `name`. Because the name does not start with a dash,  
it is a positional argument. The `help` text describes the argument for the  
user.  

```python
args = parser.parse_args()
```

The `parse_args` method reads the command line and checks it against our  
description. It returns an object which holds the values.  

```python
print(f'Hello {args.name}!')
```

Each argument becomes an attribute of the `args` object, with the same name we  
gave it in `add_argument`.  

```
$ python hello.py Jan
Hello Jan!
```

The program greets Jan. Now let us see what happens when we forget the name.  

```
$ python hello.py
usage: hello.py [-h] name
hello.py: error: the following arguments are required: name
```

We did not write any code to check for a missing name, but `argparse` noticed  
it, printed a short usage line, and stopped the program with an error.  

## The automatic help

Every `argparse` program gets the `-h` and `--help` options for free.  

```
$ python hello.py --help
usage: hello.py [-h] name

Greets a person.

positional arguments:
  name        name of the person to greet

options:
  -h, --help  show this help message and exit
```

The help is built from the `description` and the `help` texts we wrote. This is  
why it is worth writing them: the user of your program can always find out how  
to use it.  

> **Note:** older Python versions print `optional arguments:` instead of  
> `options:`. The meaning is the same.  

## Several positional arguments and their type

Our next program computes the area of a rectangle. It needs two numbers.  

```python
import argparse

parser = argparse.ArgumentParser(
    description='Computes the area of a rectangle.')
parser.add_argument('width', type=int, help='width of the rectangle')
parser.add_argument('height', type=int, help='height of the rectangle')

args = parser.parse_args()

area = args.width * args.height
print(f'The area is {area}')
```

We add two positional arguments. The user must give them in the same order in  
which we added them: first the width, then the height.  

```python
parser.add_argument('width', type=int, help='width of the rectangle')
```

Remember that all command-line arguments are strings. The `type=int` option  
tells `argparse` to convert the value to an integer. Without it, `args.width`  
would be the string `'4'`, and `'4' * '5'` would fail.  

```
$ python rectangle.py 4 5
The area is 20
```

What if the user types something that is not a number?  

```
$ python rectangle.py 4 five
usage: rectangle.py [-h] width height
rectangle.py: error: argument height: invalid int value: 'five'
```

The conversion fails and `argparse` reports a clear error. We can use any  
function that takes a string as the `type`; the most common are `int`, `float`,  
and `str` (the default).  

## Optional arguments

Positional arguments are required and their order matters. Options are  
different: they have names, they can be given in any order, and they can be left  
out.  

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

The program has two options, each with a short and a long form.  

```python
parser.add_argument('-n', '--name', default='stranger', help='who to greet')
```

Because the names start with a dash, this is an option. The value is stored in  
`args.name`; `argparse` takes the attribute name from the long form. The  
`default` value is used when the user does not give the option.  

```python
parser.add_argument('-t', '--times', type=int, default=1,
                    help='how many times to greet')
```

Options can have a type, too.  

```
$ python greet.py
Hello stranger!
$ python greet.py --name Jan
Hello Jan!
$ python greet.py -n Jan -t 3
Hello Jan!
Hello Jan!
Hello Jan!
$ python greet.py --times=2 --name=Lucy
Hello Lucy!
Hello Lucy!
```

Without any options, the program uses the defaults. We can use the short or the  
long form, and we can put the options in any order. The long form can also be  
written with an equals sign: `--times=2`.  

> **Tip:** if an option has no `default`, its value is `None` when the user  
> leaves it out.  

## Required options

Sometimes we want a named option that the user must always give. We set  
`required=True`.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-u', '--user', required=True, help='user name')

args = parser.parse_args()

print(f'Logging in as {args.user}')
```

The `--user` option must be present.  

```
$ python login.py
usage: login.py [-h] -u USER
login.py: error: the following arguments are required: -u/--user
$ python login.py --user admin
Logging in as admin
```

Use required options sparingly. If a value is always needed, a positional  
argument is often the simpler choice. Required options are useful when there are  
several values and their names make the command easier to read.  

## Flags

A flag is an option without a value. It is either on or off. We create one with  
`action='store_true'`.  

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

With `store_true`, `args.verbose` is `True` when the flag is present, and  
`False` when it is not.  

```
$ python cube.py 3
27
$ python cube.py 3 --verbose
3 cubed is 27
$ python cube.py -v 4
4 cubed is 64
```

Notice in the last run that the option came before the positional argument.  
Options can stand anywhere on the command line.  

## Limiting values with choices

The `choices` option allows only values from a given list.  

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

The program converts between Celsius and Fahrenheit. The `--to` option accepts  
only `c` or `f`.  

```
$ python convert.py 100
100.0 °C = 212.0 °F
$ python convert.py 212 --to c
212.0 °F = 100.0 °C
$ python convert.py 20 --to k
usage: convert.py [-h] [--to {c,f}] degrees
convert.py: error: argument --to: invalid choice: 'k' (choose from 'c', 'f')
```

An invalid value is rejected, and the error message lists the valid ones.  

## Several values for one argument

The `nargs` option says how many values an argument takes. The value `'+'` means  
one or more.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('nums', type=int, nargs='+', help='numbers to add')

args = parser.parse_args()

print(args.nums)
print(f'The sum is {sum(args.nums)}')
```

With `nargs`, the value is a list.  

```
$ python total.py 1 2 3 4 5
[1, 2, 3, 4, 5]
The sum is 15
$ python total.py
usage: total.py [-h] nums [nums ...]
total.py: error: the following arguments are required: nums
```

The most common values of `nargs` are:  

| Value | Meaning                     |
|-------|-----------------------------|
| `N`   | exactly N values, e.g. `2`  |
| `'?'` | zero or one value           |
| `'*'` | zero or more values         |
| `'+'` | one or more values          |

The next program takes exactly two values and prints all the characters between  
them.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('chars', nargs=2, metavar='CHAR',
                    help='first and last character')

args = parser.parse_args()

first, last = args.chars

for code in range(ord(first), ord(last) + 1):
    print(chr(code), end=' ')

print()
```

The `ord` function returns the numeric code of a character and `chr` does the  
opposite. The `metavar` option is explained in a later section; here it only  
gives the values a nicer name in messages.  

```
$ python charseq.py e k
e f g h i j k
$ python charseq.py e
usage: charseq.py [-h] CHAR CHAR
charseq.py: error: the following arguments are required: CHAR
```

## Repeating an option

Sometimes it is more natural to repeat an option than to give it several values.  
The `append` action collects all the values into a list.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-n', '--name', dest='names', action='append',
                    help='a name to greet; can be repeated')

args = parser.parse_args()

for name in args.names:
    print(f'Hello {name}!')
```

Each `-n` or `--name` adds one value to the list. The `dest` option changes the  
attribute name; since the value holds several names, we call it `names` instead  
of `name`.  

```
$ python appending.py -n Peter -n Lucy --name Jane
Hello Peter!
Hello Lucy!
Hello Jane!
```

## Counting flags

Many programs use `-v` for a little more output, `-vv` for more, and `-vvv` for  
everything. The `count` action counts how many times a flag appears.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-v', '--verbose', action='count', default=0,
                    help='increase verbosity (-v, -vv, -vvv)')

args = parser.parse_args()

print(f'verbosity level: {args.verbose}')

if args.verbose >= 1:
    print('some details')
if args.verbose >= 2:
    print('more details')
if args.verbose >= 3:
    print('all the details')
```

We set `default=0`; otherwise the value would be `None` when the flag is  
missing, and `None >= 1` raises an error.  

```
$ python verbosity.py
verbosity level: 0
$ python verbosity.py -v
verbosity level: 1
some details
$ python verbosity.py -vvv
verbosity level: 3
some details
more details
all the details
```

Short flags can be joined together: `-vvv` is the same as `-v -v -v`.  

## The metavar option

In help and error messages, `argparse` shows a placeholder for each value. By  
default, it is the option name in uppercase. The `metavar` option sets a  
different placeholder.  

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-v', type=int, required=True)
parser.add_argument('-w', type=int, required=True, metavar='WIDTH')

args = parser.parse_args()
print(args)
```

The `-v` option gets the default placeholder; `-w` gets `WIDTH`.  

```
$ python metavar.py -h
usage: metavar.py [-h] -v V -w WIDTH

options:
  -h, --help  show this help message and exit
  -v V
  -w WIDTH
```

`-w WIDTH` tells the user much more than `-w W` would. The `metavar` changes  
only what is displayed; the value is still stored in `args.w`.  

## Mutually exclusive options

Some options do not make sense together. A report cannot be short and long at  
the same time. We put such options into a mutually exclusive group.  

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

We add the options to the group instead of to the parser.  

```
$ python report.py --short
Short report
$ python report.py --short --long
usage: report.py [-h] [--short | --long]
report.py: error: argument --long: not allowed with argument --short
```

The `|` in the usage line means "one or the other". If one of the options must  
always be given, create the group with `required=True`.  

## Working with files

Many command-line programs work with files. The `pathlib.Path` class can be used  
as a `type`, so we get a ready-made path object. In the following example we  
write a simple version of the Unix `head` command, which prints the first lines  
of a file.  

We use this small text file, `words.txt`:  

```
sky
top
forest
wood
lake
wood
cloud
rock
```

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

The program takes a file name and an optional number of lines.  

```python
parser.add_argument('file', type=Path, help='file to read')
```

Thanks to `type=Path`, `args.file` is a `Path` object, so we can call methods  
such as `exists` and `read_text` on it.  

```python
if not args.file.exists():
    parser.error(f'file {args.file} does not exist')
```

`argparse` does not check whether the file exists. We do it ourselves, and we  
report the problem with `parser.error`. It prints the usage line and our  
message, and stops the program, just like the built-in errors.  

```python
for line in lines[:args.lines]:
    print(line)
```

A slice gives us the first `args.lines` lines.  

```
$ python head.py words.txt
sky
top
forest
wood
lake
$ python head.py words.txt -n 2
sky
top
$ python head.py missing.txt
usage: head.py [-h] [-n LINES] file
head.py: error: file missing.txt does not exist
```

## Subcommands

Larger programs often have several commands, each with its own arguments. Think  
of `git add` and `git commit`, or `pip install` and `pip list`. In `argparse`,  
these are called *subcommands* and are created with `add_subparsers`.  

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

This example is a little longer, so let us take it in parts.  

```python
subparsers = parser.add_subparsers(dest='command', required=True)
```

We create a place for subcommands. With `dest='command'`, the name of the chosen  
subcommand is stored in `args.command`.  

```python
add_parser = subparsers.add_parser('add', help='add a new task')
add_parser.add_argument('task', help='text of the task')
```

Each subcommand gets its own small parser, and we add arguments to it in the  
usual way. The `add` command takes the task text.  

```python
list_parser = subparsers.add_parser('list', help='list all tasks')
list_parser.add_argument('--done', action='store_true',
                         help='show only finished tasks')
```

The `list` command has a `--done` flag.  

```
$ python todo.py add "Buy milk"
Adding task: Buy milk
$ python todo.py list --done
Listing finished tasks
$ python todo.py -h
usage: todo.py [-h] {add,list} ...

A tiny task manager.

positional arguments:
  {add,list}
    add       add a new task
    list      list all tasks

options:
  -h, --help  show this help message and exit
$ python todo.py add -h
usage: todo.py add [-h] task

positional arguments:
  task        text of the task

options:
  -h, --help  show this help message and exit
```

Notice the quotes around `"Buy milk"`. Without them, the shell would split the  
text into two arguments. Each subcommand also has its own help.  

## Part 2: click

`click` is a third-party library for building command-line programs. It does the  
same job as `argparse`, but in a different style: instead of creating a parser  
and adding arguments to it, we write an ordinary function and describe its  
arguments with *decorators*.  

A decorator is the line starting with `@` that stands right above a function  
definition. You do not need to know how decorators work inside; for now it is  
enough to read them as labels that give `click` extra information about the  
function.  

Because `click` is not part of the standard library, we install it first.  

```
$ pip install click
```

## Our first click program

Here is the greeting program again, now written with `click`.  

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

Let us go through it.  

```python
@click.command()
```

This decorator turns the `hello` function into a command-line command.  

```python
@click.argument('name')
def hello(name):
```

The `@click.argument` decorator adds a positional argument. `click` passes its  
value to the function as a parameter with the same name. There is no `args`  
object; the values arrive directly as function parameters.  

```python
    """Greets a person."""
```

The docstring of the function becomes the description in the help.  

```python
    click.echo(f'Hello {name}!')
```

The `click.echo` function works like `print`. It is recommended in `click`  
programs because it behaves more consistently across terminals and operating  
systems.  

```python
if __name__ == '__main__':
    hello()
```

We call the function without any arguments. `click` reads the command line  
itself and fills in the parameters.  

```
$ python hello.py Jan
Hello Jan!
$ python hello.py
Usage: hello.py [OPTIONS] NAME
Try 'hello.py --help' for help.

Error: Missing argument 'NAME'.
$ python hello.py --help
Usage: hello.py [OPTIONS] NAME

  Greets a person.

Options:
  --help  Show this message and exit.
```

The behaviour is the same as with `argparse`: a missing argument is an error,  
and the help is created for us. Note that `click` provides only `--help` by  
default, not `-h`.  

## Argument types in click

Types are given with `type`, just as in `argparse`.  

```python
import click


@click.command()
@click.argument('width', type=int)
@click.argument('height', type=int)
def rectangle(width, height):
    """Computes the area of a rectangle."""
    click.echo(f'The area is {width * height}')


if __name__ == '__main__':
    rectangle()
```

The arguments are passed to the function in the order of the decorators.  

```
$ python rectangle.py 4 5
The area is 20
$ python rectangle.py 4 five
Usage: rectangle.py [OPTIONS] WIDTH HEIGHT
Try 'rectangle.py --help' for help.

Error: Invalid value for 'HEIGHT': 'five' is not a valid integer.
```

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

Look closely at the `--times` option: we did not write `type=int`. When an  
option has a default value, `click` takes the type from it. Since the default is  
`1`, an integer, the value is converted to an integer.  

```
$ python greet.py -n Jan -t 2
Hello Jan!
Hello Jan!
$ python greet.py --help
Usage: greet.py [OPTIONS]

  Greets a person several times.

Options:
  -n, --name TEXT      Who to greet.
  -t, --times INTEGER  How many times to greet.
  --help               Show this message and exit.
$ python greet.py -t many
Usage: greet.py [OPTIONS]
Try 'greet.py --help' for help.

Error: Invalid value for '-t' / '--times': 'many' is not a valid integer.
```

The help shows the type of each option: `TEXT` and `INTEGER`.  

Required options work like in `argparse`.  

```python
import click


@click.command()
@click.option('-u', '--user', required=True, help='User name.')
def login(user):
    click.echo(f'Logging in as {user}')


if __name__ == '__main__':
    login()
```

A missing required option is an error.  

```
$ python login.py
Usage: login.py [OPTIONS]
Try 'login.py --help' for help.

Error: Missing option '-u' / '--user'.
```

## Asking the user with prompts

Here `click` offers something that `argparse` does not have. If an option is  
missing, `click` can ask the user for it.  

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

The `prompt` option gives the question to ask.  

```
$ python ask.py
Your name: Jan
Your age: abc
Error: 'abc' is not a valid integer.
Your age: 30
Jan is 30 years old
$ python ask.py --name Jan --age 30
Jan is 30 years old
```

In the first run, the program asked for both values. When we typed `abc` instead  
of a number, it asked again. In the second run, the values were on the command  
line, so there was nothing to ask.  

Prompts are handy for passwords. With `hide_input=True`, the typed characters  
are not shown, and `confirmation_prompt=True` asks for the value twice.  

```python
import click


@click.command()
@click.option('--password', prompt=True, hide_input=True,
              confirmation_prompt=True)
def secret(password):
    click.echo(f'Your password has {len(password)} characters')


if __name__ == '__main__':
    secret()
```

With `prompt=True`, `click` makes the question from the option name.  

```
$ python secret.py
Password:
Repeat for confirmation:
Your password has 3 characters
```

## Flags in click

A flag is an option with `is_flag=True`.  

```python
import click


@click.command()
@click.argument('value', type=int)
@click.option('-v', '--verbose', is_flag=True, help='Show a full sentence.')
def cube(value, verbose):
    cubed = value ** 3

    if verbose:
        click.echo(f'{value} cubed is {cubed}')
    else:
        click.echo(cubed)


if __name__ == '__main__':
    cube()
```

The `verbose` parameter is `True` or `False`.  

```
$ python cube.py 3 -v
3 cubed is 27
```

## Choices and ranges

In `click`, the allowed values are given as a special type, `click.Choice`.  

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

The `show_default=True` option adds the default value to the help, so we do not  
have to write it into the help text by hand.  

```
$ python convert.py 212 --to c
212.0 °F = 100.0 °C
$ python convert.py 20 --to k
Usage: convert.py [OPTIONS] DEGREES
Try 'convert.py --help' for help.

Error: Invalid value for '--to': 'k' is not one of 'c', 'f'.
$ python convert.py --help
Usage: convert.py [OPTIONS] DEGREES

  Converts temperatures.

Options:
  --to [c|f]  Target scale.  [default: f]
  --help      Show this message and exit.
```

For numbers, `click.IntRange` limits the value to a range.  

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
$ python rng.py -n 4
78
33
31
87
$ python rng.py -n 20
Usage: rng.py [OPTIONS]
Try 'rng.py --help' for help.

Error: Invalid value for '-n' / '--count': 20 is not in the range 1<=x<=10.
```

The numbers are different on each run. In `argparse`, we would have to check the  
range ourselves.  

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

Two details differ from `argparse`. The values arrive as a tuple, not a list.  
And `nargs=-1` accepts zero values too, so we add `required=True` to get the  
"one or more" behaviour.  

```
$ python total.py 1 2 3
(1, 2, 3)
The sum is 6
$ python total.py
Usage: total.py [OPTIONS] NUMS...
Try 'total.py --help' for help.

Error: Missing argument 'NUMS...'.
```

A repeatable option is created with `multiple=True`.  

```python
import click


@click.command()
@click.option('-n', '--name', 'names', multiple=True,
              help='A name to greet; can be repeated.')
def appending(names):
    for name in names:
        click.echo(f'Hello {name}!')


if __name__ == '__main__':
    appending()
```

The third string, `'names'`, is the name of the function parameter. It does the  
same job as `dest` in `argparse`.  

```
$ python appending.py -n Peter -n Lucy --name Jane
Hello Peter!
Hello Lucy!
Hello Jane!
```

Counting flags use `count=True`.  

```python
import click


@click.command()
@click.option('-v', '--verbose', count=True, help='Increase verbosity.')
def verbosity(verbose):
    click.echo(f'verbosity level: {verbose}')


if __name__ == '__main__':
    verbosity()
```

Unlike in `argparse`, the default is already `0`.  

```
$ python verbosity.py -vvv
verbosity level: 3
```

## Files in click

The `click.Path` type can check that a file exists before our function even  
runs.  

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
directory is rejected too. Compare this with the `argparse` version, where we  
had to check the file ourselves.  

```python
            click.echo(line, nl=False)
```

Each line read from a file already ends with a newline, so we tell `echo` not to  
add another one.  

```
$ python head.py words.txt -n 3
sky
top
forest
$ python head.py missing.txt
Usage: head.py [OPTIONS] FILE
Try 'head.py --help' for help.

Error: Invalid value for 'FILE': File 'missing.txt' does not exist.
```

## Asking for confirmation

Before a program does something dangerous, such as deleting files, it should ask  
the user. The `confirmation_option` decorator does this in one line.  

```python
import click


@click.command()
@click.confirmation_option(prompt='Do you really want to delete all files?')
def cleanup():
    click.echo('All files deleted (not really, this is a demo).')


if __name__ == '__main__':
    cleanup()
```

If the user answers anything but yes, the program stops.  

```
$ python cleanup.py
Do you really want to delete all files? [y/N]: n
Aborted!
$ python cleanup.py
Do you really want to delete all files? [y/N]: y
All files deleted (not really, this is a demo).
$ python cleanup.py --yes
All files deleted (not really, this is a demo).
```

The `[y/N]` hint shows that the default answer is no. The decorator also adds a  
`--yes` option, which skips the question; this is useful in scripts.  

## Coloured output

`click` can print coloured text in the terminal.  

```python
import click


@click.command()
def colors():
    click.secho('Success!', fg='green')
    click.secho('Warning!', fg='yellow', bold=True)
    click.secho('Error!', fg='white', bg='red')
    click.echo(click.style('blue text', fg='blue') + ' and normal text')


if __name__ == '__main__':
    colors()
```

The `secho` function is `echo` with style. `fg` sets the text colour, `bg` the  
background colour, and `bold` makes the text bold. The `style` function only  
returns a styled string, so we can combine it with other text. Run the program  
in your terminal to see the colours.  

## Subcommands in click

Subcommands are where `click` really shines. We create a group with  
`@click.group` and attach commands to it.  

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

Each subcommand is its own function. There is no `if args.command == ...` chain;  
`click` calls the right function for us.  

```python
@click.group()
def cli():
    """A tiny task manager."""
```

The group function has only a docstring. It is the entry point of the program.  

```python
@cli.command(name='list')
```

We use `@cli.command` instead of `@click.command`, which attaches the command to  
the group. We name the function `list_tasks`, because `list` is the name of a  
built-in Python function and we should not hide it. The `name` option sets the  
name the user types.  

```
$ python todo.py
Usage: todo.py [OPTIONS] COMMAND [ARGS]...

  A tiny task manager.

Options:
  --help  Show this message and exit.

Commands:
  add   Add a new task.
  list  List all tasks.
$ python todo.py add "Buy milk"
Adding task: Buy milk
$ python todo.py list --done
Listing finished tasks
```

When we run the program without a command, `click` shows the help with the list  
of commands.  

## argparse and click compared

The following table shows the same tasks in both libraries.  

| Task                 | argparse                           | click                              |
|----------------------|------------------------------------|------------------------------------|
| Installation         | built in                           | `pip install click`                |
| Positional argument  | `add_argument('name')`             | `@click.argument('name')`          |
| Option               | `add_argument('-n', '--name')`     | `@click.option('-n', '--name')`    |
| Type                 | `type=int`                         | `type=int`, or from the default    |
| Flag                 | `action='store_true'`              | `is_flag=True`                     |
| Allowed values       | `choices=['a', 'b']`               | `type=click.Choice(['a', 'b'])`    |
| One or more values   | `nargs='+'`                        | `nargs=-1, required=True`          |
| Repeated option      | `action='append'`                  | `multiple=True`                    |
| Counting flag        | `action='count', default=0`        | `count=True`                       |
| Existing file        | check it yourself                  | `click.Path(exists=True)`          |
| Ask the user         | not available                      | `prompt='Question'`                |
| Subcommands          | `add_subparsers`                   | `@click.group`                     |
| Values are in        | the `args` object                  | function parameters                |

Which one should you choose? Use `argparse` for small scripts and whenever you  
cannot install extra packages; it is always there. Choose `click` for larger  
tools, especially those with several subcommands, prompts, or file handling,  
where its decorators keep the code short and readable.  

## Project: a word counter

To finish, we write one complete, useful program in both libraries. It is a  
simple version of the Unix `wc` command, which counts lines, words, and  
characters in files.  

The program takes one or more file names. Without options, it shows all three  
counts. The flags `-l`, `-w`, and `-c` show only the lines, words, or  
characters. For testing, we use `words.txt` from earlier and this `poem.txt`:  

```
The sky is blue.
The forest is green.
```

### The argparse version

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

We split the program into small functions, each with one job: reading the  
arguments, counting, and the main logic.  

```python
def count(path):
    text = path.read_text()
    return len(text.splitlines()), len(text.split()), len(text)
```

The `count` function returns three numbers at once, as a tuple. `splitlines`  
splits the text into lines, `split` into words, and `len` of the text is the  
number of characters.  

```python
show_all = not (args.lines or args.words or args.chars)
```

If the user gave none of the three flags, we show everything.  

```python
parts.append(f'{lines:>5}')
```

The `>5` format aligns the number to the right in a five-character column, so  
that the columns line up.  

```
$ python wc.py words.txt poem.txt
    8     8    41 words.txt
    2     8    38 poem.txt
$ python wc.py -l words.txt poem.txt
    8 words.txt
    2 poem.txt
$ python wc.py -wc poem.txt
    8    38 poem.txt
$ python wc.py nope.txt
nope.txt: no such file
```

In the third run, `-wc` combines two short flags, `-w` and `-c`.  

### The click version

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

The `count` function is exactly the same; only the argument handling changed.  

```python
type=click.Path(exists=True, dir_okay=False, path_type=Path)
```

`click` checks that every file exists, and `path_type=Path` gives us `Path`  
objects instead of strings. We no longer need the `is_file` check in the loop.  

```python
@click.option('-l', '--lines', 'show_lines', is_flag=True,
```

We rename the parameters to `show_lines`, `show_words`, and `show_chars`.  
Otherwise the parameter `lines` would clash with the local variable `lines` that  
holds the count.  

```
$ python wc.py words.txt poem.txt
    8     8    41 words.txt
    2     8    38 poem.txt
$ python wc.py -lw poem.txt
    2     8 poem.txt
$ python wc.py nope.txt
Usage: wc.py [OPTIONS] FILES...
Try 'wc.py --help' for help.

Error: Invalid value for 'FILES...': File 'nope.txt' does not exist.
```

Notice one difference in behaviour: the `argparse` version skips a missing file  
and goes on, while the `click` version refuses to start. Neither is wrong; it is  
a design decision, and it is worth thinking about which one your users would  
expect.  

## Exercises

Try these on your own. Solve each one with `argparse` first, then with `click`.  

1. Write a program `calc.py` which takes two numbers and an `--op` option with  
   the choices `add`, `sub`, `mul`, and `div`, and prints the result. Make `add`  
   the default. What happens when the user divides by zero?  
2. Write a program `repeat.py` which prints a text N times. The text is a  
   positional argument; N is set with `-n` and has a default of 3. Add an  
   `--upper` flag that prints the text in uppercase.  
3. Add a `--total` flag to the word counter which shows a final line with the  
   totals for all files, like the real `wc` command does.  
4. Write a program `tail.py` which shows the last N lines of a file. Reuse the  
   `head.py` program as a starting point.  
5. Extend the `todo.py` program with a `done` subcommand which takes the number  
   of a task. Then store the tasks in a text file, so that they are kept between  
   runs.  

## Summary

In this lesson we have learned how to read command-line arguments in Python. We  
started with the raw `sys.argv` list and saw why we need a library. With  
`argparse` we have created positional arguments, options, flags, choices,  
multiple values, mutually exclusive groups, and subcommands. With `click` we  
have built the same programs using decorators, and we have used its extra  
features: prompts, value ranges, file checks, confirmations, and colours.
