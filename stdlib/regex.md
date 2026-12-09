# Regular expressions

A *regular expression* (regex for short) is a small pattern that describes  
what text we are looking for. With one line of regex, we can answer  
questions like *"Does this text contain a date?"*, *"Find all email  
addresses in this file"*, or *"Replace every phone number with stars"*.

Regular expressions are not only a Python thing. They are built into many  
tools, like `grep` and `sed` on Linux, text editors like VS Code, vim, and  
Notepad++ (look for the `.*` button in the search box), and into most  
programming languages: Perl, JavaScript, Java, C#, Go, and Python. Once you  
learn them, you can use them everywhere.

We go step by step. Each step has a small, complete program that you can run  
and change.

**What you will learn**

- how to search for a pattern in text with the `re` module  
- the special characters of regular expressions and what they mean  
- how to find all matches and get their positions  
- how to pull out parts of a match with groups  
- how to replace and split text with patterns  
- how to use regex for real tasks: checking input, reading log files,  
  cleaning data

**What you should already know**

- strings and string methods (`find`, `replace`, `split`, `startswith`)  
- lists, tuples, and dictionaries  
- `for` loops, `if` statements, and functions


## Do you need a regex?

For simple tasks, string methods are enough, and easier to read:

| Task | Without regex |
|------|---------------|
| Does the text contain `book`? | `'book' in text` |
| Does it start with `Dear`? | `text.startswith('Dear')` |
| Replace `cat` with `dog` | `text.replace('cat', 'dog')` |
| Split at commas | `text.split(',')` |

Regular expressions are useful when you look for a **kind** of text rather  
than an exact text: *any* number, *any* email, a word that starts with a  
capital letter, a date in any of several formats. That is what this lesson  
is about.


## Step 1: Your first search

Python's regular expressions live in the `re` module. It comes with Python.

```python
import re

text = 'Our office is open from 8 to 16, room 214.'

match = re.search(r'\d+', text)

print(match)
print(match.group())
```

```
$ python first.py
<re.Match object; span=(24, 25), match='8'>
8
```

```python
match = re.search(r'\d+', text)
```

`re.search(pattern, text)` looks through the text for the **first** place  
where the pattern fits. Our pattern is `\d+`:

- `\d` means *one digit* (0 to 9)  
- `+` means *one or more of the previous thing*

So `\d+` means *one or more digits in a row*, in other words, a whole  
number. The first one in the text is `8`.

If the pattern is found, `search` returns a **match object**. It tells us  
what was found (`match='8'`) and where (`span=(24, 25)`: from index 24 up  
to, but not including, 25). `match.group()` gives us the found text.

If the pattern is **not** found, `search` returns `None`:

```python
import re

match = re.search(r'\d+', 'No numbers here.')

if match:
    print('Found:', match.group())
else:
    print('Nothing found')
```

```
Nothing found
```

Always check the result before you use it. Calling `.group()` on `None`  
crashes the program with  
`AttributeError: 'NoneType' object has no attribute 'group'`.

**Try it:** Change the text so that the first number is `214`.


## Step 2: Why the `r` before the pattern?

You have noticed that we write patterns as `r'\d+'`, not `'\d+'`. The `r`  
makes it a **raw string**. In a raw string, a backslash `\` is just a  
backslash.

Why does it matter? In normal Python strings, the backslash already has a  
meaning: `'\n'` is a new line, `'\t'` is a tab, `'\b'` is a "backspace"  
character. Regular expressions use backslashes a lot, and the two meanings  
collide.

```python
import re

print(len('\b'), len(r'\b'))

text = 'The cat sat on the category.'

print(re.findall('\bcat\b', text))
print(re.findall(r'\bcat\b', text))
```

```
$ python raw.py
1 2
[]
['cat']
```

- `'\b'` is one character, the backspace. `r'\b'` is two characters: a  
  backslash and a `b`.  
- In regex, `\b` means *word boundary* (we learn it in Step 8). Without  
  the `r`, Python turns `\b` into a backspace **before** the `re` module  
  sees it, so the pattern looks for backspace characters and finds nothing.  
  With `r`, it works.

**Rule: always write regular expressions as raw strings, `r'...'`.**


## Step 3: `search`, `match`, and `fullmatch`

There are three functions for checking one string. They differ in **where**  
the pattern must fit.

| Function | The pattern must fit... |
|----------|-------------------------|
| `re.search(p, text)` | **anywhere** in the text |
| `re.match(p, text)` | at the **beginning** of the text |
| `re.fullmatch(p, text)` | the **whole** text, from start to end |

Let us try all three on the same words.

```python
import re

words = ('book', 'bookworm', 'Bible', 'bookish',
         'cookbook', 'bookstore', 'pocketbook')

print('search:   ', [w for w in words if re.search(r'book', w)])
print('match:    ', [w for w in words if re.match(r'book', w)])
print('fullmatch:', [w for w in words if re.fullmatch(r'book', w)])
```

```
$ python three_functions.py
search:    ['book', 'bookworm', 'bookish', 'cookbook', 'bookstore', 'pocketbook']
match:     ['book', 'bookworm', 'bookish', 'bookstore']
fullmatch: ['book']
```

- `search` finds `book` anywhere, so `cookbook` and `pocketbook` are  
  included.  
- `match` accepts only words that **start** with `book`.  
- `fullmatch` accepts only the word that **is** exactly `book`.  
- `Bible` never matches: there is no `book` in it.

We used list comprehensions to keep the program short. A match object  
counts as `True` in an `if`, and `None` counts as `False`, so the  
condition `if re.search(...)` works directly.

When should you use which?

- `search` — to **find** something in a text.  
- `fullmatch` — to **check** that an input has the right form, like a postal  
  code or a date. We use it a lot later.  
- `match` — rarely; `search` with the `^` anchor (Step 8) does the same and  
  is easier to read.


## Step 4: Compiling a pattern

If we use the same pattern many times, we can **compile** it first with  
`re.compile`. We get a pattern object, and call the methods on it.

```python
import re

pattern = re.compile(r'book')

words = ('book', 'bookworm', 'cookbook', 'Bible')

for word in words:
    if pattern.search(word):
        print(f'{word} contains book')
```

```
$ python compile.py
book contains book
bookworm contains book
cookbook contains book
```

The two ways are equivalent:

```python
re.search(r'book', word)        # function from the module, pattern as string
pattern.search(word)            # method of a compiled pattern
```

Compiling has two advantages: the pattern gets a **name** that says what it  
is for (like `date_pattern`), and it can be defined once at the top of the  
program. (Python remembers recently used patterns anyway, so compiling does  
not make a big difference in speed for small programs.)

In this lesson we use both ways.


## Step 5: The dot and escaping

Most characters in a pattern match themselves: `book` matches `book`. But  
some characters have a special meaning. They are called  
**metacharacters**:

```
.  ^  $  *  +  ?  {  }  [  ]  \  |  (  )
```

The first one is the **dot**. It matches **any single character**, except  
a new line.

```python
import re

words = ('seven', 'even', 'prevent', 'revenge', 'maven',
         'eleven', 'amen', 'event')

pattern = re.compile(r'.even')

for word in words:
    if pattern.match(word):
        print(f'{word} matches')
```

```
$ python dot.py
seven matches
revenge matches
```

The pattern `.even` means *one character of any kind, followed by `even`*,  
and `match` requires it at the start of the word.

- `seven`: `s` + `even` ✓  
- `revenge`: `r` + `even` ✓  
- `even`: the dot needs **one** character before `even`, but there is none ✗  
- `eleven`: starts with `e` + `leve`, not `even` ✗

### Escaping: a real dot

What if we want to find a real dot, for example in a price or a file name?  
We put a backslash before it: `\.` means *a dot character*. This is called  
**escaping**. The same works for every metacharacter: `\?`, `\+`, `\$`,  
`\(` and so on.

```python
import re

files = ['report.pdf', 'report_pdf', 'photo.jpg', 'notes.txt']

print([f for f in files if re.search(r'.pdf', f)])
print([f for f in files if re.search(r'\.pdf', f)])
```

```
$ python escape.py
['report.pdf', 'report_pdf']
['report.pdf']
```

With `.pdf`, the dot matches any character, also the `_` in `report_pdf`.  
With `\.pdf`, only a real dot matches.

If you want to search for text typed by a user, which may contain special  
characters, `re.escape` adds all the backslashes for you:

```python
print(re.escape('3.50 $ (sale)'))    # 3\.50\ \$\ \(sale\)
```


## Step 6: How many times — quantifiers

A **quantifier** says how many times the previous character (or group) may  
repeat.

| Quantifier | Meaning | Example | Matches |
|------------|---------|---------|---------|
| `?` | 0 or 1 time (optional) | `colou?r` | `color`, `colour` |
| `*` | 0 or more times | `go*l` | `gl`, `gol`, `gooool` |
| `+` | 1 or more times | `go+l` | `gol`, `gooool`, not `gl` |
| `{3}` | exactly 3 times | `\d{3}` | `123` |
| `{2,4}` | 2 to 4 times | `\d{2,4}` | `12`, `123`, `1234` |
| `{2,}` | 2 or more times | `\d{2,}` | `12`, `123456` |

```python
import re

words = ('seven', 'even', 'prevent', 'revenge', 'maven',
         'eleven', 'amen', 'event')

pattern = re.compile(r'.?even')

for word in words:
    if pattern.match(word):
        print(f'{word} matches')
```

```
$ python question_mark.py
seven matches
even matches
revenge matches
event matches
```

Now the dot is optional: `.?even` means *maybe one character, then `even`*.  
So `even` and `event` match too.

Let us see more quantifiers at work. We check whether each text is a valid  
Slovak postal code, which has the form `811 01` (three digits, an optional  
space, two digits):

```python
import re

codes = ['811 01', '81101', '811  01', '8110', '040 01', 'ABC 12']

for code in codes:
    if re.fullmatch(r'\d{3} ?\d{2}', code):
        print(f'{code:<8} valid')
    else:
        print(f'{code:<8} invalid')
```

```
$ python postal_codes.py
811 01   valid
81101    valid
811  01  invalid
8110     invalid
040 01   valid
ABC 12   invalid
```

Read the pattern `\d{3} ?\d{2}` piece by piece:

| Piece | Meaning |
|-------|---------|
| `\d{3}` | exactly three digits |
| ` ?` | a space, zero or one time |
| `\d{2}` | exactly two digits |

We use `fullmatch`, because the **whole** text must be a postal code. With  
`search`, the text `'Code: 811 01, Bratislava'` would also pass.

> **Note:** A quantifier applies only to the **one** thing right before it.  
> `ab+` means `a` followed by one or more `b`: `ab`, `abbb`. To repeat  
> more characters, put them in parentheses: `(ab)+` matches `ab`, `abab`.

**Try it:** Write a pattern for a time like `9:05` or `14:30`: one or two  
digits, a colon, two digits.


## Step 7: Character classes

A **character class** in square brackets matches **one** character from a  
set.

| Class | Matches one character that is... |
|-------|----------------------------------|
| `[ea]` | `e` or `a` |
| `[aeiou]` | a vowel |
| `[a-z]` | a lowercase letter from `a` to `z` |
| `[A-Za-z]` | an English letter |
| `[0-9]` | a digit |
| `[^0-9]` | **not** a digit (`^` at the start means *not*) |
| `[.?!]` | `.`, `?`, or `!` — inside brackets, most metacharacters are normal |

```python
import re

texts = ('a gray bird', 'grey hair', 'great look', 'groy')

for text in texts:
    if re.search(r'gr[ea]y', text):
        print(f'{text} matches')
```

```
$ python character_class.py
a gray bird matches
grey hair matches
```

`gr[ea]y` matches both spellings, `gray` and `grey`. `great` does not match,  
because after `gre` comes `a`, not `y`. `groy` does not match, because `o`  
is not in the class.

### Ready-made classes

Some classes are used so often that they have short names:

| Short | Meaning | Opposite |
|-------|---------|----------|
| `\d` | a digit | `\D` — not a digit |
| `\w` | a "word" character: a letter, a digit, or `_` | `\W` — not a word character |
| `\s` | a whitespace character: space, tab `\t`, new line `\n`, `\r`, `\f`, `\v` | `\S` — not whitespace |

The uppercase version is always the opposite of the lowercase one.

```python
import re

text = 'Ján (27) moved to Žilina in 2019. Phone: 0905 123 456.'

print(re.findall(r'\d+', text))
print(re.findall(r'\w+', text))
print(re.findall(r'\S+', text))
```

```
$ python named_classes.py
['27', '2019', '0905', '123', '456']
['Ján', '27', 'moved', 'to', 'Žilina', 'in', '2019', 'Phone', '0905', '123', '456']
['Ján', '(27)', 'moved', 'to', 'Žilina', 'in', '2019.', 'Phone:', '0905', '123', '456.']
```

(`findall` returns a list of all matches. We look at it closely in Step 10.)

- `\d+` finds all numbers.  
- `\w+` finds all words. Notice that `Ján` and `Žilina` are complete:  
  in Python, `\w` understands letters of **all** languages, including `á`,  
  `ž`, `ľ`, `ô`. So `\w` is **more** than `[a-zA-Z0-9_]`.  
  `[a-zA-Z]+` would split `Ján` into `J` and `n`.  
- `\S+` finds everything that is not whitespace, including punctuation.

**Try it:** Find all words that start with a capital letter. Hint: a  
capital letter `[A-ZÁČĎÉÍĽĹŇÓÔŔŠŤÚÝŽ]`, then `\w*`.


## Step 8: Anchors and word boundaries

**Anchors** do not match characters. They match **positions**.

| Anchor | Position |
|--------|----------|
| `^` | the start of the text |
| `$` | the end of the text |
| `\b` | a word boundary: between a word character and a non-word character |

```python
import re

sentences = ('I am looking for Jane.',
             'Jane was walking along the river.',
             'Kate and Jane are close friends.')

print('Starts with Jane:')
for sentence in sentences:
    if re.search(r'^Jane', sentence):
        print('   ', sentence)

print('Ends with Jane.:')
for sentence in sentences:
    if re.search(r'Jane\.$', sentence):
        print('   ', sentence)
```

```
$ python anchors.py
Starts with Jane:
    Jane was walking along the river.
Ends with Jane.:
    I am looking for Jane.
```

- `^Jane` — `Jane` at the very start.  
- `Jane\.$` — `Jane` followed by a real dot (escaped!) at the very end.

With both anchors, the pattern must cover the whole text: `^book$` works  
like `fullmatch(r'book', ...)`.

> **Watch out:** `^` has two different meanings. At the **start of a  
> pattern**, it is an anchor: `^Jane`. At the **start of a character  
> class**, it means *not*: `[^0-9]`.

### Word boundaries

`\b` is very useful for finding **whole words**:

```python
import re

text = 'The cat scattered the catalogue, but the cat did not care.'

print(re.findall(r'cat', text))
print(re.findall(r'\bcat\b', text))
```

```
$ python boundaries.py
['cat', 'cat', 'cat', 'cat']
['cat', 'cat']
```

Without `\b`, `cat` is also found inside `scattered` and `catalogue`. With  
`\b` on both sides, only the word `cat` on its own is found.


## Step 9: Alternation and grouping

The `|` character means **or**.

```python
import re

names = ('Jane', 'Thomas', 'Robert', 'Lucy', 'Beky', 'John', 'Peter', 'Andy')

for name in names:
    if re.fullmatch(r'Jane|Beky|Robert', name):
        print(name)
```

```
$ python alternation.py
Jane
Robert
Beky
```

`Jane|Beky|Robert` matches any of the three names.

Here is another example: words with a double `e` or a double `o`.

```python
import re

words = ('a gray bird', 'grey hair', 'leet', 'feet', 'meet',
         'great look', 'book', 'cool', 'moot')

print([w for w in words if re.search(r'ee|oo', w)])
```

```
['leet', 'feet', 'meet', 'great look', 'book', 'cool', 'moot']
```

### Parentheses group parts of a pattern

`|` has the **lowest priority** of all: it splits the whole pattern into  
alternatives. To limit it to a part of the pattern, use parentheses.

```python
import re

for word in ('gray', 'grey', 'gry', 'ey'):
    print(word,
          bool(re.fullmatch(r'gra|ey', word)),
          bool(re.fullmatch(r'gr(a|e)y', word)))
```

```
gray False True
grey False True
gry False False
ey True False
```

- `gra|ey` means `gra` **or** `ey` — probably not what we wanted.  
- `gr(a|e)y` means `gr`, then `a` or `e`, then `y`.

(For single characters, `gr[ae]y` is simpler. But parentheses work with  
longer alternatives too: `(Mon|Tues|Wednes)day`.)

Parentheses also let a quantifier apply to several characters: `(ha)+`  
matches `ha`, `haha`, `hahaha`. And they do one more important thing:  
they **capture** the text. We use that in Step 11.


## Step 10: Find all matches

`search` finds only the first match. To find **all** of them, there are two  
functions:

- `re.findall` returns a **list** of the found texts  
- `re.finditer` returns match objects, one by one, with more information

```python
import re

text = 'I saw a fox in the wood. The fox had red fur.'

print(re.findall(r'fox', text))

for match in re.finditer(r'fox', text):
    print(f'Found {match.group()!r} at {match.start()}:{match.end()}')
```

```
$ python find_all.py
['fox', 'fox']
Found 'fox' at 8:11
Found 'fox' at 29:32
```

The match object has useful methods:

| Method | Returns |
|--------|---------|
| `group()` | the found text |
| `start()` | the index where the match starts |
| `end()` | the index right after the match |
| `span()` | both, as a tuple `(start, end)` |

So `text[match.start():match.end()]` is the same as `match.group()`.

Use `findall` when you only need the texts, and `finditer` when you also  
need the positions or the groups.

A practical example: count the words in a text, and find the most common  
ones.

```python
import re
from collections import Counter

text = '''Python is easy to learn. Python is powerful.
Many people learn Python as their first language, and many keep using it.'''

words = re.findall(r'\w+', text.lower())

print(f'{len(words)} words')

for word, count in Counter(words).most_common(3):
    print(f'{word}: {count}')
```

```
$ python word_count.py
21 words
python: 3
is: 2
learn: 2
```

`Counter` from the `collections` module counts how many times each item  
appears in a list. Splitting with `text.split()` would keep the punctuation  
(`powerful.`), but `\w+` takes only the words.


## Step 11: Capturing groups

Often we want not only the whole match, but its **parts**. Parentheses  
**capture** the text they match, and we can get it with `group(1)`,  
`group(2)`, and so on.

```python
import re

text = 'The invoice was issued on 2026-12-09 and is due on 2027-01-08.'

for match in re.finditer(r'(\d{4})-(\d{2})-(\d{2})', text):

    print('whole date:', match.group())
    print('year:      ', match.group(1))
    print('month:     ', match.group(2))
    print('day:       ', match.group(3))
    print('all groups:', match.groups())
    print()
```

```
$ python groups.py
whole date: 2026-12-09
year:       2026
month:      12
day:        09
all groups: ('2026', '12', '09')

whole date: 2027-01-08
year:       2027
month:      01
day:        08
all groups: ('2027', '01', '08')
```

The groups are numbered from left to right by their opening parenthesis.  
`group()` (or `group(0)`) is always the whole match.

### `findall` and groups

When the pattern has groups, `findall` returns the **groups** instead of  
the whole match. With several groups, we get a list of tuples:

```python
dates = re.findall(r'(\d{4})-(\d{2})-(\d{2})', text)
print(dates)    # [('2026', '12', '09'), ('2027', '01', '08')]

for year, month, day in dates:
    print(f'{day}.{month}.{year}')
```

```
09.12.2026
08.01.2027
```

This surprises many people, so remember it: **groups change what `findall`  
returns.**

If you need parentheses only for grouping (for `|` or a quantifier), and do  
not want to capture, write `(?:...)`. For example, `(?:Mon|Tues)day`.

### Named groups

Group numbers are hard to remember in a long pattern. We can give a group a  
**name** with `(?P<name>...)`:

```python
import re

pattern = re.compile(r'(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})')

match = pattern.search('Born on 2003-05-17 in Košice.')

print(match.group('year'))
print(match.groupdict())
```

```
$ python named_groups.py
2003
{'year': '2003', 'month': '05', 'day': '17'}
```

`groupdict()` returns all named groups as a dictionary. This is very  
handy, as we will see in Step 16.


## Step 12: Greedy and lazy

Quantifiers are **greedy**: they take as much text as they can. This is  
sometimes a surprise. Let us try to find all HTML tags in a text.

```python
import re

content = '<p>The <code>Pattern</code> is a compiled regular expression.</p>'

print(re.findall(r'<.*>', content))
print(re.findall(r'<.*?>', content))
print(re.findall(r'<[^>]*>', content))
```

```
$ python greedy.py
['<p>The <code>Pattern</code> is a compiled regular expression.</p>']
['<p>', '<code>', '</code>', '</p>']
['<p>', '<code>', '</code>', '</p>']
```

- `<.*>` — `.*` is greedy: it runs to the **last** `>` in the text, so we  
  get the whole string as one match.  
- `<.*?>` — a `?` after a quantifier makes it **lazy**: it takes as  
  **little** as possible, so it stops at the first `>`. Lazy versions exist  
  for all quantifiers: `*?`, `+?`, `??`, `{2,5}?`.  
- `<[^>]*>` — another solution: *`<`, then any characters except `>`, then  
  `>`*. This is often the clearest way.

Now we can also pull out just the **names** of the tags, with a group:

```python
print(re.findall(r'</?(\w+)>', content))    # ['p', 'code', 'code', 'p']
```

`</?` is `<` followed by an optional `/`, so the pattern finds both opening  
and closing tags, and the group captures only the name.

> **Note:** Regular expressions are fine for small tasks with HTML, but for  
> real web pages, use an HTML library like BeautifulSoup. HTML is too  
> complex to handle fully with regex.


## Step 13: Replace with `re.sub`

`re.sub(pattern, replacement, text)` replaces every match with something  
else. It is like `str.replace`, but with patterns.

```python
import re

text = 'Call me at 0905 123 456 or 0911 654 321.'
print(re.sub(r'\d', '*', text))

messy = '  Too    many     spaces\there.  '
print(repr(re.sub(r'\s+', ' ', messy).strip()))

print(re.sub(r'\bcolou?r\b', 'farba', 'The colour and the color.'))
```

```
$ python sub.py
Call me at **** *** *** or **** *** ***.
'Too many spaces here.'
The farba and the farba.
```

- Every digit is replaced by a star.  
- `\s+` (any group of whitespace) becomes a single space. This is a very  
  common way to clean up text.  
- Both spellings are replaced at once.

### Using groups in the replacement

In the replacement, `\1`, `\2`, ... insert the text of the groups. (Write  
the replacement as a raw string too.) Let us change dates from the  
international format `2026-12-09` to the Slovak format `9.12.2026`:

```python
import re

text = 'Start: 2026-12-09, end: 2027-01-31.'

print(re.sub(r'(\d{4})-(\d{2})-(\d{2})', r'\3.\2.\1', text))
```

```
Start: 09.12.2026, end: 31.01.2027.
```

The groups are reordered: day (`\3`), month (`\2`), year (`\1`). With named  
groups, write `\g<name>`, for example `r'\g<day>.\g<month>.\g<year>'`.

### A function as the replacement

For more complex changes, the replacement can be a **function**. It gets  
each match object and returns the new text. Let us convert prices from EUR  
to CZK:

```python
import re

RATE = 24.3

def to_czk(match):
    eur = float(match.group(1))
    return f'{eur * RATE:.0f} CZK'

text = 'Coffee 2.50 EUR, cake 3.90 EUR, total 6.40 EUR.'

print(re.sub(r'(\d+\.\d{2}) EUR', to_czk, text))
```

```
$ python sub_function.py
Coffee 61 CZK, cake 95 CZK, total 156 CZK.
```

For every match, `re.sub` calls `to_czk` and puts the returned text in  
place of the match. Notice that we pass the function **without**  
parentheses: `to_czk`, not `to_czk()`.

**Try it:** Write a `re.sub` that hides email addresses in a text:  
`anna@example.com` → `[email]`.


## Step 14: Split with `re.split`

`str.split` can split only at one fixed separator. `re.split` splits at a  
**pattern**:

```python
import re

data = 'apples, pears;plums ; cherries,grapes'

print(data.split(','))
print(re.split(r'\s*[,;]\s*', data))

sentence = 'Hello!   How are you?I am fine.Thanks'
print(re.split(r'(?<=[.!?])\s*', sentence))
```

```
$ python split.py
['apples', ' pears;plums ; cherries', 'grapes']
['apples', 'pears', 'plums', 'cherries', 'grapes']
['Hello!', 'How are you?', 'I am fine.', 'Thanks']
```

- `\s*[,;]\s*` means *a comma or a semicolon, with any spaces around it*.  
  The spaces are removed too, because they are part of the separator.  
- The second pattern splits text into sentences. `(?<=[.!?])` is a  
  *lookbehind*: it matches the position right **after** `.`, `!`, or `?`  
  without taking the character away, so the punctuation stays with its  
  sentence. You do not need to learn lookbehinds now; just know they exist.


## Step 15: Flags

**Flags** change how a pattern works. We pass them as the last argument.

### Ignoring case

By default, regex is case-sensitive: `dog` does not match `Dog`.  
`re.IGNORECASE` (short: `re.I`) changes that.

```python
import re

words = ('dog', 'Dog', 'DOG', 'Doggy', 'hotdog')

print([w for w in words if re.match(r'dog', w)])
print([w for w in words if re.match(r'dog', w, re.IGNORECASE)])
```

```
$ python ignore_case.py
['dog']
['dog', 'Dog', 'DOG', 'Doggy']
```

`hotdog` does not match in either case, because `match` looks only at the  
beginning.

### Multiple lines

By default, `^` and `$` mean the start and end of the **whole** text. With  
`re.MULTILINE` (`re.M`), they mean the start and end of **each line**.

```python
import re

text = '''TODO: buy milk
done: call mom
TODO: learn regex'''

print(re.findall(r'^TODO: (.*)$', text))
print(re.findall(r'^TODO: (.*)$', text, re.MULTILINE))
```

```
[]
['buy milk', 'learn regex']
```

### Readable patterns

Long patterns are hard to read. With `re.VERBOSE` (`re.X`), spaces and new  
lines in the pattern are ignored, and we can add comments with `#`:

```python
import re

date = re.compile(r'''
    (?P<day>\d{1,2})      # day: 1 or 2 digits
    \.\s?                 # a dot, maybe a space
    (?P<month>\d{1,2})    # month
    \.\s?
    (?P<year>\d{4})       # year: 4 digits
''', re.VERBOSE)

match = date.search('The meeting is on 9. 12. 2026 at 10:00.')
print(match.groupdict())
```

```
{'day': '9', 'month': '12', 'year': '2026'}
```

Several flags can be combined with `|`: `re.IGNORECASE | re.MULTILINE`.


## Step 16: Real-world examples

### Checking email addresses

Let us check whether texts look like email addresses.

```python
import re

EMAIL = re.compile(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9-]+(\.[a-zA-Z0-9-]+)*\.[a-zA-Z]{2,}')

emails = ('luke@gmail.com', 'andy@yahoocom', '34234sdfa#2345',
          'f344@gmail.com', 'jan.novak@mail.stuba.sk', 'john@example.co.uk',
          'anna@@example.com', 'bad@example.c')

for email in emails:
    if EMAIL.fullmatch(email):
        print(f'{email:<26} looks valid')
    else:
        print(f'{email:<26} invalid')
```

```
$ python emails.py
luke@gmail.com             looks valid
andy@yahoocom              invalid
34234sdfa#2345             invalid
f344@gmail.com             looks valid
jan.novak@mail.stuba.sk    looks valid
john@example.co.uk         looks valid
anna@@example.com          invalid
bad@example.c              invalid
```

Let us read the pattern part by part:

| Part | Meaning |
|------|---------|
| `[a-zA-Z0-9._%+-]+` | the name before `@`: letters, digits, and `. _ % + -`, one or more |
| `@` | the `@` character |
| `[a-zA-Z0-9-]+` | the first part of the domain, like `gmail` or `mail` |
| `(\.[a-zA-Z0-9-]+)*` | more parts of the domain, each starting with a dot, like `.stuba` or `.co`; zero or more of them |
| `\.[a-zA-Z]{2,}` | the last part (the top-level domain), like `.com` or `.sk`: a dot and at least two letters |

We use `fullmatch`, so nothing may come before or after the address.

> **Note:** This pattern catches typical typing mistakes, but no regex can  
> tell whether an email address really **exists**. The exact rules for  
> email addresses are very complicated. In practice, websites use a simple  
> pattern like this one, and then send a confirmation email.

### Reading a log file

Programs often write **log files**: one line for each event. With named  
groups, we can turn each line into a dictionary.

```python
import re

log = '''2026-12-09 08:15:02 INFO  User anna logged in
2026-12-09 08:17:45 ERROR Database connection failed
2026-12-09 08:18:00 INFO  User peter logged in
2026-12-09 08:21:13 WARN  Disk usage at 91%
2026-12-09 08:30:59 ERROR Timeout while reading /api/products'''

LINE = re.compile(r'(?P<date>\S+) (?P<time>\S+) (?P<level>[A-Z]+)\s+(?P<message>.*)')

records = []

for line in log.splitlines():
    match = LINE.fullmatch(line)
    if match:
        records.append(match.groupdict())

print(records[0])
print()

errors = [r for r in records if r['level'] == 'ERROR']
print(f'{len(errors)} errors:')
for r in errors:
    print(f"    {r['time']}  {r['message']}")

users = re.findall(r'User (\w+) logged in', log)
print('Users:', users)
```

```
$ python log.py
{'date': '2026-12-09', 'time': '08:15:02', 'level': 'INFO', 'message': 'User anna logged in'}

2 errors:
    08:17:45  Database connection failed
    08:30:59  Timeout while reading /api/products
Users: ['anna', 'peter']
```

Once the lines are dictionaries, we can filter, count, and save them, for  
example to JSON or SQLite, as in the earlier lessons.

### Finding Slovak phone numbers

```python
import re

text = '''Contact us: +421 905 123 456 (office), 0911 654 321 (mobile),
or 02/5293 1234. Order number 123456789 is not a phone number.'''

PHONE = re.compile(r'(?:\+421 ?|0)9\d{2} ?\d{3} ?\d{3}')

print(PHONE.findall(text))
```

```
$ python phones.py
['+421 905 123 456', '0911 654 321']
```

The pattern finds Slovak mobile numbers in two forms: starting with `+421`  
(and an optional space), or starting with `0`. After that comes `9` and  
two more digits, then two groups of three digits with optional spaces. We  
use `(?:...)`, a non-capturing group, so that `findall` returns the whole  
number and not just the group. The order number is not found, because it  
does not start with `0` or `+421`. The landline number `02/5293 1234` is not  
found either, because the pattern only looks for mobile numbers starting  
with `9`.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `AttributeError: 'NoneType' object has no attribute 'group'` | No match was found | Check `if match:` before using it |
| `\b` does not work, finds nothing | Pattern not a raw string; `'\b'` is a backspace | Always use `r'...'` |
| `.` matches too much | The dot matches any character | Escape it: `\.` |
| A valid-looking input is rejected or accepted wrongly | `search` instead of `fullmatch`, or the opposite | Use `fullmatch` to check input, `search` to find in text |
| `findall` returns tuples or only part of the match | The pattern has groups | Use `(?:...)`, or use `finditer` and `group()` |
| A match is much longer than expected | Greedy `.*` | Use lazy `.*?`, or a class like `[^>]*` |
| `gra\|ey` does not mean `gray` or `grey` | `\|` splits the whole pattern | Use parentheses: `gr(a\|e)y`, or `gr[ae]y` |
| `[a-z]+` splits words like `Ján` | `[a-z]` has no accented letters | Use `\w` or add the letters to the class |
| `^` does not match each line | It means the start of the whole text | Use `re.MULTILINE` |
| `re.error: nothing to repeat` | A quantifier with nothing before it, e.g. `+5` or `*.txt` | Escape it: `\+5`, `\*\.txt` |
| `re.error: missing ), unterminated subpattern` | A `(` without `)` | Close the group, or escape it: `\(` |


## Cheat sheet

| Pattern | Meaning |
|---------|---------|
| `abc` | the text `abc` |
| `.` | any character except a new line |
| `\.` `\?` `\(` | the character itself (escaped) |
| `[abc]` `[a-z]` `[^abc]` | one of these characters / a range / none of these |
| `\d` `\w` `\s` | a digit / a word character / whitespace |
| `\D` `\W` `\S` | not a digit / not a word character / not whitespace |
| `?` `*` `+` | 0–1 / 0 or more / 1 or more times |
| `{n}` `{n,m}` `{n,}` | exactly n / n to m / n or more times |
| `*?` `+?` | lazy versions: as few as possible |
| `^` `$` | start / end of the text (of each line with `re.M`) |
| `\b` | a word boundary |
| `a\|b` | `a` or `b` |
| `(...)` | a capturing group |
| `(?:...)` | a group that does not capture |
| `(?P<name>...)` | a named group |

| Function | Does |
|----------|------|
| `re.search(p, s)` | first match anywhere, or `None` |
| `re.match(p, s)` | match at the start, or `None` |
| `re.fullmatch(p, s)` | match of the whole string, or `None` |
| `re.findall(p, s)` | list of all matches (or of groups) |
| `re.finditer(p, s)` | match objects for all matches |
| `re.sub(p, repl, s)` | replace all matches |
| `re.split(p, s)` | split at all matches |
| `re.compile(p)` | create a pattern object |


## Summary

- A regular expression describes a **kind** of text. Use it when string  
  methods are not enough.  
- Always write patterns as raw strings: `r'...'`.  
- `search` finds, `fullmatch` checks, `findall` and `finditer` find all,  
  `sub` replaces, `split` splits.  
- Metacharacters like `.`, `+`, `?`, `(` have special meanings; escape them  
  with `\` to match them literally.  
- Quantifiers say how many times; they are greedy unless you add `?`.  
- Character classes `[...]` match one character from a set; `\d`, `\w`,  
  `\s` are ready-made classes.  
- `^`, `$`, and `\b` match positions, not characters.  
- Parentheses group and capture; `findall` returns the groups if there are  
  any; named groups give you a dictionary.  
- Regex is great for checking forms and extracting data, but some formats  
  (email, HTML) are more complex than any simple pattern.


## Exercises

1. **Numbers.** Find all whole and decimal numbers in  
   `'Prices: 12, 4.50, 0.99 and 100.'` The result should be  
   `['12', '4.50', '0.99', '100']`.  
2. **Hashtags.** Find all hashtags (`#python`, `#regex2026`) in a social  
   media post. Remember to include Slovak letters.  
3. **Car plates.** Check Slovak car registration numbers in the format  
   `BA-123AB` or `BA123AB`: two letters, an optional dash, three digits,  
   two letters.  
4. **Strong password.** Write a function `is_strong(password)` that returns  
   `True` if the password has at least 8 characters, at least one digit, at  
   least one lowercase and one uppercase letter. Hint: use several simple  
   `re.search` calls instead of one complex pattern.  
5. **Date formats.** Convert all dates in the format `9.12.2026` in a text  
   to the format `2026-12-09`. Remember to add a leading zero to the day and  
   the month. Hint: use a function as the replacement.  
6. **Log statistics.** Using the log from Step 16, count how many lines  
   there are of each level (`INFO`, `WARN`, `ERROR`).  
7. **Links.** Download a web page with `requests` (see the `requests`  
   lesson) and print all links (`href="..."`) that lead to other websites.  
8. **Censor.** Write a function that replaces each word from a list of  
   forbidden words with stars of the same length, as whole words only and  
   regardless of case: `censor('Darn it, DARN!', ['darn'])` →  
   `'**** it, ****!'`.
