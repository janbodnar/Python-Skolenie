# Localization in Python

In this article we learn how to adapt Python programs to different languages  
and regions. We format numbers, currencies, and dates the way people in a  
given country expect them, and we translate the text of a program into another  
language.  

We work with two tools: the `locale` module from the standard library, and the  
third-party Babel library.  

## What is localization

Imagine a program that prints the price `1234.5`. An American user expects to  
see `$1,234.50`. A German user expects `1.234,50 €`, and a Slovak user  
`1 234,50 €`. The number is the same; only its presentation differs. The same  
is true for dates: `03/10/2026` is the 10th of March in the US, but the 3rd of  
October in most of Europe.  

There are two related terms:  

- *Internationalization* is preparing a program so that it *can* be adapted:  
  the program must not hard-code the decimal point, the date format, or the  
  English text.  
- *Localization* is the actual adaptation to one specific language and region:  
  translating the text and applying local conventions for numbers, dates,  
  currencies, and units.  

Both words are long, so programmers often abbreviate them to *i18n* and  
*l10n*. The number counts the letters between the first and the last one.  

## What is a locale

A *locale* is a set of rules for one language in one region. It is identified  
by a name such as `sk_SK.UTF-8`:  

| Part    | Meaning                      | Example |
|---------|------------------------------|---------|
| `sk`    | language (ISO 639)           | Slovak  |
| `SK`    | territory (ISO 3166)         | Slovakia|
| `UTF-8` | character encoding           | UTF-8   |

The territory matters. English in the US (`en_US`) and English in the UK  
(`en_GB`) share a language but write dates differently. German in Germany  
(`de_DE`) and German in Switzerland (`de_CH`) use different thousands  
separators.  

A locale covers several areas, called *categories*:  

| Category      | What it controls                         |
|---------------|------------------------------------------|
| `LC_NUMERIC`  | decimal point and thousands separator    |
| `LC_MONETARY` | currency symbol and money formatting     |
| `LC_TIME`     | names of months and days, date formats   |
| `LC_COLLATE`  | alphabetical order of strings            |
| `LC_MESSAGES` | language of system messages              |
| `LC_ALL`      | all of the above at once                 |

## The locale module or Babel?

Python offers two approaches, and it is useful to know the difference from the  
start.  

The `locale` module is part of the standard library. It does not contain any  
locale data itself; it uses the locales installed in the operating system. It  
works with one global setting for the whole program.  

Babel is an external library. It ships its own data from the Unicode CLDR  
project, so it works the same on every system, and it has many more features.  
The locale is passed to each function call, so there is no global state.  

We start with the `locale` module because it is always available, and then  
move on to Babel.  

# Part 1: the locale module

## Setting a locale

When a Python program starts, it uses the neutral `C` locale, which formats  
everything the American way. We change the locale with the `setlocale`  
function.  

```python
import locale

locale.setlocale(locale.LC_ALL, '')
print(locale.getlocale())

locale.setlocale(locale.LC_ALL, 'sk_SK.UTF-8')
print(locale.getlocale())
```

The first argument is the category; `LC_ALL` sets all of them. The second  
argument is the locale name.  

```python
locale.setlocale(locale.LC_ALL, '')
```

An empty string is a special value: it means the user's default locale, as  
configured in the operating system (on Linux and macOS, via the `LANG` and  
`LC_*` environment variables). This is what most programs should do.  

```python
print(locale.getlocale())
```

The `getlocale` function returns the current language code and encoding.  

```
$ ./current_locale.py
('en_US', 'UTF-8')
('sk_SK', 'UTF-8')
```

The first line depends on your system's settings.  

## When a locale is not installed

The `locale` module can only use locales installed in the system. If a locale  
is missing, `setlocale` raises a `locale.Error`.  

```python
import locale

try:
    locale.setlocale(locale.LC_ALL, 'xx_XX.UTF-8')
except locale.Error as e:
    print('Cannot set locale:', e)
```

It is a good habit to catch this error, especially in programs that run on  
other people's computers.  

```
$ ./missing_locale.py
Cannot set locale: unsupported locale setting
```

On Linux, the `locale -a` command lists the installed locales. On Debian and  
Ubuntu, a new one is added with `sudo locale-gen sk_SK.UTF-8`. On Windows, the  
names are different, for example `'Slovak_Slovakia'` or `'sk-SK'`.  

> **Note:** always include the encoding in the name (`de_DE.UTF-8`, not just  
> `de_DE`). On many systems, the short name is not available.  

## Formatting numbers

The decimal point and the thousands separator differ from country to country.  
The `format_string` function formats a number according to the current locale.  

```python
import locale

vals = [12_345, 234.345, 12.56]

for loc in ['en_US.UTF-8', 'fr_FR.UTF-8', 'de_DE.UTF-8']:

    locale.setlocale(locale.LC_ALL, loc)
    print(loc)

    for val in vals:
        print('  ', locale.format_string('%.2f', val, grouping=True))
```

The `%.2f` format means a floating-point number with two decimal places. The  
`grouping=True` option turns on the thousands separator; without it, the  
number would be printed as `12345.00`.  

> **Note:** Python lets us write `12_345` in source code. The underscore is  
> only a visual aid for the programmer; the value is 12345.  

```
$ ./format_numbers.py
en_US.UTF-8
   12,345.00
   234.34
   12.56
fr_FR.UTF-8
   12 345,00
   234,34
   12,56
de_DE.UTF-8
   12.345,00
   234,34
   12,56
```

The French use a space to separate thousands and a comma for decimals; the  
Germans use a dot for thousands and a comma for decimals.  

You may wonder why 234.345 is rounded down to 234.34. Floating-point numbers  
are stored in binary, and 234.345 is actually stored as  
234.34499999999999886…, so rounding goes down. For exact decimal arithmetic,  
for instance with money, use the `decimal` module.  

There is also a shortcut: the `n` format specifier in f-strings uses the  
locale's thousands separator, while the `,` specifier always uses a comma.  

```python
import locale

locale.setlocale(locale.LC_ALL, 'de_DE.UTF-8')

print(f'{1234567:n}')
print(f'{1234567:,}')
```

```
$ ./format_n.py
1.234.567
1,234,567
```

Be careful with `n` for floats: it behaves like the `g` format and switches to  
scientific notation for large numbers. For floats, `format_string` is the  
safer choice.  

## Parsing numbers

The opposite task is reading numbers that users type in their own format.  
Python's built-in `float` function only understands the English format.  

```python
import locale

locale.setlocale(locale.LC_ALL, 'de_DE.UTF-8')

print(locale.atof('1.234.567,89'))
print(locale.atoi('1.234'))
print(locale.delocalize('1.234.567,89'))

locale.setlocale(locale.LC_ALL, 'en_US.UTF-8')

print(locale.atof('1,234,567.89'))
print(locale.atoi('1,234'))
```

The `atof` function converts a localized string to a float, `atoi` to an  
integer. The `delocalize` function only converts the string into the standard  
format, which is useful if we want to pass it to `Decimal`.  

```
$ ./parse_numbers.py
1234567.89
1234
1234567.89
1234567.89
1234
```

The program must parse a number with the same locale that the user used to  
write it. Otherwise, we get a wrong value, and no error tells us about it.  

```python
import locale

locale.setlocale(locale.LC_ALL, 'de_DE.UTF-8')
print(locale.atof('1,234.5'))

try:
    print(float('1.234,5'))
except ValueError as e:
    print('Error:', e)
```

In German, the comma is the decimal point, so the English number `1,234.5` is  
read as one-point-something.  

```
$ ./parse_wrong.py
1.2345
Error: could not convert string to float: '1.234,5'
```

## Formatting currency

The `currency` function formats an amount of money with the local currency  
symbol.  

```python
import locale

val = 156_245.99

for loc in ['en_US.UTF-8', 'sk_SK.UTF-8', 'ru_RU.UTF-8', 'ja_JP.UTF-8']:

    locale.setlocale(locale.LC_ALL, loc)

    print(loc)
    print('  ', locale.currency(val, grouping=True))
    print('  ', locale.currency(val, grouping=True, international=True))
```

With `international=True`, the function uses the three-letter ISO 4217 code  
instead of the symbol.  

```
$ ./currency.py
en_US.UTF-8
   $156,245.99
   USD 156,245.99
sk_SK.UTF-8
   156 245,99 €
   156 245,99 EUR
ru_RU.UTF-8
   156 245,99 ₽
   156 245,99 RUB
ja_JP.UTF-8
   ￥156,246
   JPY 156,246
```

Notice three differences: the symbol stands before or after the amount; there  
may be a space between them; and the Japanese yen has no decimal places, so  
the amount is rounded.  

> **Important:** the `currency` function does not convert money. It only  
> formats the number with the symbol of the current locale. 156,245.99 dollars  
> are not 156,245.99 euros. If your program works with a fixed currency, use  
> Babel's `format_currency`, which lets you choose the currency independently  
> of the locale.  

## Formatting dates

The names of months and days, and the usual date formats, come from the  
`LC_TIME` category. The `strftime` method uses them automatically.  

```python
import locale
from datetime import datetime

dt = datetime(2026, 12, 9, 15, 30)
fmt = '%A, %d %B %Y - %H:%M'

locales = ['en_US.UTF-8', 'de_DE.UTF-8', 'sk_SK.UTF-8', 'ru_RU.UTF-8',
           'hu_HU.UTF-8']

for loc in locales:

    locale.setlocale(locale.LC_ALL, loc)
    print(f'{loc:12} {dt.strftime(fmt)}')
```

We use a fixed date so that the output is the same on every run. `%A` is the  
full name of the day, `%d` the day of the month, `%B` the full name of the  
month, `%Y` the year, and `%H:%M` the hours and minutes.  

```
$ ./dates.py
en_US.UTF-8  Wednesday, 09 December 2026 - 15:30
de_DE.UTF-8  Mittwoch, 09 Dezember 2026 - 15:30
sk_SK.UTF-8  Streda, 09 december 2026 - 15:30
ru_RU.UTF-8  Среда, 09 декабря 2026 - 15:30
hu_HU.UTF-8  szerda, 09 december 2026 - 15:30
```

The names are translated, but the order of the parts is still ours. A German  
writes `9. Dezember 2026`, a Hungarian `2026. december 9.` Instead of building  
the format ourselves, we can ask for the locale's own date and time formats  
with `%x` and `%X`.  

```python
import locale
from datetime import datetime

dt = datetime(2026, 12, 9, 15, 30)

for loc in ['en_US.UTF-8', 'de_DE.UTF-8', 'sk_SK.UTF-8', 'hu_HU.UTF-8']:

    locale.setlocale(locale.LC_ALL, loc)
    print(f'{loc:12} {dt.strftime("%x"):12} {dt.strftime("%X")}')
```

```
$ ./dates_x.py
en_US.UTF-8  12/09/2026   03:30:00 PM
de_DE.UTF-8  09.12.2026   15:30:00
sk_SK.UTF-8  09.12.2026   15:30:00
hu_HU.UTF-8  2026-12-09   15:30:00
```

Now each locale uses its own order and its own separators. Americans also get  
the 12-hour clock.  

## Inspecting locale settings

The `localeconv` function returns a dictionary with all the numeric and  
monetary rules of the current locale.  

```python
import locale

locale.setlocale(locale.LC_ALL, 'sk_SK.UTF-8')

conv = locale.localeconv()

print('Decimal point:      ', repr(conv['decimal_point']))
print('Thousands separator:', repr(conv['thousands_sep']))
print('Grouping:           ', conv['grouping'])
print('Currency symbol:    ', repr(conv['currency_symbol']))
print('International code: ', repr(conv['int_curr_symbol']))
print('Currency decimals:  ', conv['frac_digits'])
print('Symbol before value:', bool(conv['p_cs_precedes']))
```

We print the most interesting values. We use `repr` so that invisible  
characters, such as spaces, are shown.  

```
$ ./settings.py
Decimal point:       ','
Thousands separator: ' '
Grouping:            [3, 0]
Currency symbol:     '€'
International code:  'EUR '
Currency decimals:   2
Symbol before value: False
```

The thousands separator is not an ordinary space but ` `, a narrow no-break  
space. It prevents a number from being split across two lines. This is also  
why comparing a formatted number with a string typed by hand, such as  
`'1 234'`, often fails.  

The grouping `[3, 0]` means groups of three digits, repeated. To see all the  
keys, we can loop over the dictionary.  

```python
import locale

locale.setlocale(locale.LC_ALL, 'sk_SK.UTF-8')

for key, value in sorted(locale.localeconv().items()):
    print(f'{key:20} {value!r}')
```

```
$ ./settings_all.py
currency_symbol      '€'
decimal_point        ','
frac_digits          2
grouping             [3, 0]
int_curr_symbol      'EUR '
int_frac_digits      2
mon_decimal_point    ','
mon_grouping         [3, 0]
mon_thousands_sep    ' '
n_cs_precedes        0
n_sep_by_space       1
n_sign_posn          1
negative_sign        '-'
p_cs_precedes        0
p_sep_by_space       1
p_sign_posn          1
positive_sign        ''
thousands_sep        ' '
```

The keys starting with `p_` describe positive amounts, those with `n_`  
negative amounts. For example, `p_sign_posn` tells where the sign goes: 0  
means the amount is in parentheses, 1 before the value and symbol, 2 after  
them, 3 right before the value, and 4 right after it.  

## Switching the locale temporarily

The locale is a global setting. When one part of a program changes it, every  
other part is affected. A context manager lets us switch the locale for a  
block of code and safely restore it afterwards.  

```python
import contextlib
import locale


@contextlib.contextmanager
def temporary_locale(name):

    saved = locale.setlocale(locale.LC_ALL)
    try:
        yield locale.setlocale(locale.LC_ALL, name)
    finally:
        locale.setlocale(locale.LC_ALL, saved)


val = 156_245.99

print('Before:', locale.getlocale(locale.LC_MONETARY))

with temporary_locale('ru_RU.UTF-8'):
    print(locale.currency(val, grouping=True))

with temporary_locale('sk_SK.UTF-8'):
    print(locale.currency(val, grouping=True))

print('After: ', locale.getlocale(locale.LC_MONETARY))
```

Let us look at the function step by step.  

```python
saved = locale.setlocale(locale.LC_ALL)
```

Called with only the category, `setlocale` does not change anything; it  
returns the current setting. We save it.  

```python
yield locale.setlocale(locale.LC_ALL, name)
```

We switch to the new locale and hand control over to the body of the `with`  
block.  

```python
finally:
    locale.setlocale(locale.LC_ALL, saved)
```

The `finally` clause runs even if the block raises an exception, so the  
original locale is always restored.  

```
$ ./temp_locale.py
Before: (None, None)
156 245,99 ₽
156 245,99 €
After:  (None, None)
```

`(None, None)` stands for the default `C` locale.  

> **Warning:** `setlocale` is not thread-safe. In multi-threaded programs and  
> web applications, where each user may need a different language, use Babel  
> instead.  

## Sorting strings

Locales also define alphabetical order. Python's default sort compares  
character codes, so all accented letters end up at the end. The `strxfrm`  
function fixes that.  

```python
import locale

words = ['čaj', 'cesta', 'chlieb', 'hora', 'zima', 'šach', 'auto']

print(sorted(words))

locale.setlocale(locale.LC_COLLATE, 'sk_SK.UTF-8')
print(sorted(words, key=locale.strxfrm))
```

Here we set only the `LC_COLLATE` category, because sorting is all we need.  

```
$ ./collate.py
['auto', 'cesta', 'chlieb', 'hora', 'zima', 'čaj', 'šach']
['auto', 'cesta', 'čaj', 'hora', 'chlieb', 'šach', 'zima']
```

In Slovak, *č* follows *c*, *š* follows *s*, and *ch* is a separate letter  
which comes after *h*. The second list respects all of these rules.  

# Part 2: the Babel library

Babel is installed with pip:  

```
$ pip install babel
```

Babel does not depend on the locales installed in the system. All examples in  
this part work on any computer.  

## Locale information

The `Locale` class gives us information about a locale and names of languages,  
countries, and currencies in that locale's language.  

```python
from babel import Locale

sk = Locale.parse('sk_SK')

print(sk.get_display_name())
print(sk.get_display_name('en'))
print(sk.get_language_name())
print(sk.get_territory_name())
print(sk.currencies['EUR'])
print(sk.currency_symbols['EUR'])

print(Locale('de').languages['sk'])
print(Locale('sk').territories['DE'])
```

The `parse` method creates a locale from a string. Note that Babel uses names  
without the encoding.  

```python
print(sk.get_display_name('en'))
```

By default, a locale describes itself in its own language. We can pass another  
locale to get the name in, say, English.  

```python
print(Locale('de').languages['sk'])
print(Locale('sk').territories['DE'])
```

The `languages` and `territories` dictionaries translate language and country  
codes. What is Slovak called in German? What is Germany called in Slovak?  

```
$ ./babel_locale.py
slovenčina (Slovensko)
Slovak (Slovakia)
slovenčina
Slovensko
euro
€
Slowakisch
Nemecko
```

This is handy for building a language selection menu: each language can be  
shown in its own name.  

## Formatting numbers, percentages, and currency

The `babel.numbers` module formats numbers. The locale is passed as an  
argument, so we can mix several locales in one line.  

```python
from babel.numbers import format_decimal, format_percent, format_currency

val = 1_234_567.891

for loc in ['en_US', 'sk_SK', 'de_CH', 'hi_IN', 'fa_IR']:

    print(f'{loc:6}',
          format_decimal(val, locale=loc), '|',
          format_percent(0.45, locale=loc), '|',
          format_currency(val, 'EUR', locale=loc))
```

The `format_percent` function multiplies the value by 100. The  
`format_currency` function takes the currency code as its second argument; the  
currency does not depend on the locale.  

```
$ ./babel_numbers.py
en_US  1,234,567.891 | 45% | €1,234,567.89
sk_SK  1 234 567,891 | 45 % | 1 234 567,89 €
de_CH  1’234’567.891 | 45% | EUR 1’234’567.89
hi_IN  12,34,567.891 | 45% | €12,34,567.89
fa_IR  1,234,567.891 | 45% | ‎€ 1,234,567.89
```

There are some surprises. The Swiss use an apostrophe as the thousands  
separator. In India, digits are grouped differently: the first group has three  
digits and the following groups two (12,34,567 is twelve lakh, thirty-four  
thousand, five hundred sixty-seven). Slovak puts a space before the percent  
sign.  

Some languages have their own digits. Babel uses Latin digits by default, but  
we can ask for the native ones.  

```python
from babel.numbers import format_decimal

val = 1_234_567.891

print(format_decimal(val, locale='fa_IR'))
print(format_decimal(val, locale='fa_IR', numbering_system='arabext'))
```

The `arabext` numbering system stands for Extended Arabic-Indic digits, which  
are used in Persian.  

```
$ ./babel_digits.py
1,234,567.891
1٬234٬567٫891
```

## Compact numbers

Social networks and dashboards show large numbers in a short form: 1.5K  
followers, 3.4M views. Babel can do this in many languages.  

```python
from babel.numbers import format_compact_decimal

for val in [999, 1_500, 25_000, 3_400_000, 7_800_000_000]:

    en = format_compact_decimal(val, locale='en', fraction_digits=1)
    en_long = format_compact_decimal(val, format_type='long', locale='en',
                                     fraction_digits=1)
    sk = format_compact_decimal(val, format_type='long', locale='sk',
                                fraction_digits=1)

    print(f'{val:>13,}  {en:6}  {en_long:14}  {sk}')
```

The `short` format type (the default) uses abbreviations; `long` uses words.  

```
$ ./babel_compact.py
          999  999     999             999
        1,500  1.5K    1.5 thousand    1,5 tisíca
       25,000  25K     25 thousand     25 tisíc
    3,400,000  3.4M    3.4 million     3,4 milióna
7,800,000,000  7.8B    7.8 billion     7,8 miliardy
```

Notice that the Slovak words change their form: *tisíca*, *tisíc*. Babel knows  
the grammar rules of each language. Also note that the English *billion* (10⁹)  
is *miliarda* in Slovak.  

## Parsing numbers

The `parse_decimal` function reads a localized number and returns a `Decimal`.  

```python
from babel.numbers import parse_decimal, NumberFormatError

print(parse_decimal('3.229,45', locale='de'))
print(parse_decimal('3,229.45', locale='en'))
print(parse_decimal('3 229,45', locale='sk'))

try:
    parse_decimal('3,229.45', locale='de', strict=True)
except NumberFormatError as e:
    print('Error:', e)
```

With `strict=True`, Babel refuses numbers that do not look right in the given  
locale, instead of silently returning a wrong value.  

```
$ ./babel_parse.py
3229.45
3229.45
3229.45
Error: '3,229.45' is not a properly formatted decimal number. Did you mean '3,22945'? Or maybe '3.229,45'?
```

The error message even suggests what the user probably meant.  

## Formatting dates and times

The `babel.dates` module has four predefined format lengths: `short`,  
`medium`, `long`, and `full`. Each locale defines what they look like.  

```python
from datetime import date, datetime

from babel.dates import format_date, format_datetime, format_time

d = date(2026, 3, 10)

for fmt in ['short', 'medium', 'long', 'full']:
    print(f'{fmt:7}', format_date(d, format=fmt, locale='sk'))

print(format_date(d, 'EEEE, d. M. yyyy', locale='sk'))

print('-' * 30)

dt = datetime(2026, 3, 10, 15, 30)

for loc in ['en_US', 'en_GB', 'sk', 'ru', 'ja']:
    print(f'{loc:6}', format_datetime(dt, format='medium', locale=loc))

print('-' * 30)

print(format_time(dt, format='short', locale='en_US'))
print(format_time(dt, format='short', locale='sk'))
```

Instead of a predefined length, we can also give our own pattern.  

```python
print(format_date(d, 'EEEE, d. M. yyyy', locale='sk'))
```

Babel patterns differ from `strftime` codes: `EEEE` is the full day name, `d`  
the day, `M` the month number, `MMMM` the month name, and `yyyy` the year.  

```
$ ./babel_dates.py
short   10. 3. 2026
medium  10. 3. 2026
long    10. marca 2026
full    utorok 10. marca 2026
utorok, 10. 3. 2026
------------------------------
en_US  Mar 10, 2026, 3:30:00 PM
en_GB  10 Mar 2026, 15:30:00
sk     10. 3. 2026, 15:30:00
ru     10 мар. 2026 г., 15:30:00
ja     2026/03/10 15:30:00
------------------------------
3:30 PM
15:30
```

Compare the Slovak `long` format with the earlier `strftime` output. Babel  
writes *10. marca*, with the month in the correct grammatical case, while  
`strftime` gave us *09 december*. In Slovak, as in many other languages, the  
month name changes its form when it follows a day number.  

## Relative time

Messages such as "posted 3 hours ago" or "expires in 2 days" are common in  
user interfaces. They are surprisingly hard to translate by hand, because the  
grammar differs between languages. The `format_timedelta` function handles it.  

```python
from datetime import timedelta

from babel.dates import format_timedelta

deltas = [timedelta(seconds=40), timedelta(minutes=5), timedelta(hours=3),
          timedelta(days=1), timedelta(days=3), timedelta(days=45)]

for delta in deltas:

    en = format_timedelta(delta, add_direction=True, locale='en')
    sk = format_timedelta(delta, add_direction=True, locale='sk')
    print(f'{en:15} {sk}')

print(format_timedelta(timedelta(days=-2), add_direction=True, locale='sk'))
```

With `add_direction=True`, a positive time delta means the future ("in …") and  
a negative one the past ("… ago").  

```
$ ./babel_timedelta.py
in 40 seconds   o 40 sekúnd
in 5 minutes    o 5 minút
in 3 hours      o 3 hodiny
in 1 day        o 1 deň
in 3 days       o 3 dni
in 2 months     o 2 mesiace
pred 2 dňami
```

Babel rounds the value to a sensible unit: 45 days become 2 months. In Slovak,  
the word for *day* takes three different forms here: *deň*, *dni*, *dňami*.  

## Formatting units

The `format_unit` function formats a value with a unit of measurement.  

```python
from babel.units import format_unit

for loc in ['en', 'sk', 'ru', 'hu', 'fr', 'fa']:
    print(f'{loc:3}', format_unit(16, 'length-meter', locale=loc), '|',
          format_unit(2.5, 'mass-kilogram', locale=loc, length='short'))
```

Units are identified by names such as `length-meter`, `mass-kilogram`, or  
`duration-hour`. The `length` option chooses between `long` (the default),  
`short`, and `narrow`.  

```
$ ./babel_units.py
en  16 meters | 2.5 kg
sk  16 metrov | 2,5 kg
ru  16 метров | 2,5 кг
hu  16 méter | 2,5 kg
fr  16 mètres | 2,5 kg
fa  16 متر | 2.5 کیلوگرم
```

Babel does not convert units; 16 meters stay 16 meters. It only translates and  
formats them.  

## Formatting lists

Joining words with commas and "and" seems trivial, but each language does it  
differently. English uses the serial comma, Slovak does not.  

```python
from babel.lists import format_list

print(format_list(['sky', 'cloud', 'falcon'], locale='en'))
print(format_list(['obloha', 'mrak', 'sokol'], locale='sk'))
print(format_list(['Himmel', 'Wolke', 'Falke'], locale='de'))
print(format_list(['sky', 'cloud', 'falcon'], style='or', locale='en'))
print(format_list(['obloha', 'mrak', 'sokol'], style='or', locale='sk'))
```

The `style='or'` option creates a list of alternatives.  

```
$ ./babel_lists.py
sky, cloud, and falcon
obloha, mrak a sokol
Himmel, Wolke und Falke
sky, cloud, or falcon
obloha, mrak alebo sokol
```

## Names of months, days, and quarters

The `Locale` object contains the names of months, days, and quarters in  
several forms.  

```python
from babel import Locale

sk = Locale('sk')

print(list(sk.months['format']['wide'].values()))
print(list(sk.months['stand-alone']['wide'].values()))
print(list(sk.days['format']['wide'].values()))
print(list(sk.days['format']['abbreviated'].values()))
print(list(sk.quarters['format']['wide'].values()))

print(sk.first_week_day, Locale('en', 'US').first_week_day)
```

The names are stored in nested dictionaries. The first key is the context, the  
second the width.  

- `format` is the form used inside a date (*10. marca*).  
- `stand-alone` is the form used on its own, for example in a calendar header  
  (*marec*).  
- `wide` is the full name, `abbreviated` the short one.  

```
$ ./babel_names.py
['januára', 'februára', 'marca', 'apríla', 'mája', 'júna', 'júla', 'augusta', 'septembra', 'októbra', 'novembra', 'decembra']
['január', 'február', 'marec', 'apríl', 'máj', 'jún', 'júl', 'august', 'september', 'október', 'november', 'december']
['nedeľa', 'pondelok', 'utorok', 'streda', 'štvrtok', 'piatok', 'sobota']
['ne', 'po', 'ut', 'st', 'št', 'pi', 'so']
['1. štvrťrok', '2. štvrťrok', '3. štvrťrok', '4. štvrťrok']
0 6
```

The two month lists show the difference between the contexts clearly. The last  
line shows the first day of the week: 0 is Monday, 6 is Sunday. In Slovakia,  
the week starts on Monday; in the US, on Sunday. This matters when you draw a  
calendar.  

## Eras

The `eras` property contains the names of eras: before and after Christ.  

```python
from babel import Locale

for loc in [Locale('en', 'US'), Locale('sk', 'SK')]:
    print(loc, loc.eras['abbreviated'][0], loc.eras['abbreviated'][1], '|',
          loc.eras['wide'][0], '|', loc.eras['wide'][1])
```

Index 0 is the era before Christ, index 1 the era after Christ.  

```
$ ./babel_eras.py
en_US BC AD | Before Christ | Anno Domini
sk_SK pred Kr. po Kr. | pred Kristom | po Kristovi
```

## Official languages

The `languages` module knows which languages are official in each country.  

```python
from babel import languages

print(languages.get_official_languages('ch'))
print(languages.get_official_languages('sk'))
print(languages.get_official_languages('be'))

print(languages.get_official_languages('us'))
print(languages.get_official_languages('us', de_facto=True))
```

Switzerland has three official languages at the national level (Romansh is  
official only in part of the country), and Belgium too.  

```
$ ./babel_languages.py
('de', 'fr', 'it')
('sk',)
('nl', 'fr', 'de')
()
('en',)
```

The United States has no official language at the federal level. With  
`de_facto=True`, we also get languages that are official in practice.  

## Plural forms

English has two forms of a noun: one *message*, two *messages*. Many languages  
have more. The rules that decide which form to use are called *plural rules*,  
and Babel knows them for every language.  

```python
from babel import Locale

for loc in ['en', 'sk', 'ru', 'ja']:

    plural = Locale(loc).plural_form
    print(f'{loc:3}', [f'{n}:{plural(n)}' for n in [0, 1, 2, 5, 21, 22]])
```

The `plural_form` function returns the plural category for a number. The  
category names are standardized: `zero`, `one`, `two`, `few`, `many`, and  
`other`.  

```
$ ./babel_plurals.py
en  ['0:other', '1:one', '2:other', '5:other', '21:other', '22:other']
sk  ['0:other', '1:one', '2:few', '5:other', '21:other', '22:other']
ru  ['0:many', '1:one', '2:few', '5:many', '21:one', '22:few']
ja  ['0:other', '1:other', '2:other', '5:other', '21:other', '22:other']
```

English has two forms. Slovak has three: *1 správa*, *2 správy*, *5 správ*.  
Russian also has three, but with different rules: 21 uses the same form as 1.  
Japanese nouns do not change at all. This is why code like  
`f'{n} message' + ('s' if n != 1 else '')` cannot be translated. In the next  
section, we see how to do it properly.  

# Part 3: translating text

## How translation works

Translating a program has four steps:  

1. Mark the texts to translate in the source code.  
2. Extract them into a template file (`.pot`).  
3. Create a translation file (`.po`) for each language and let a translator  
   fill it in.  
4. Compile the `.po` files into fast binary `.mo` files, which the program  
   loads at runtime.  

Python's standard `gettext` module does the loading; Babel's `pybabel`  
command-line tool does the extracting and compiling.  

## Marking texts

By convention, translatable texts are wrapped in a function called `_` (an  
underscore). The short name keeps the code readable.  

```python
import gettext
import sys

lang = sys.argv[1] if len(sys.argv) > 1 else 'en'

trans = gettext.translation('messages', 'locales', languages=[lang],
                            fallback=True)
_ = trans.gettext
ngettext = trans.ngettext

print(_('Python programming language'))
print(_('Today is Monday'))

for n in [1, 2, 5]:
    print(ngettext('{n} new message', '{n} new messages', n).format(n=n))
```

The program takes the language code from the command line.  

```python
trans = gettext.translation('messages', 'locales', languages=[lang],
                            fallback=True)
```

The `translation` function loads the `messages.mo` file for the given language  
from the `locales` directory. With `fallback=True`, a missing translation is  
not an error; the original English texts are used instead.  

```python
_ = trans.gettext
```

The `gettext` method returns the translated text. We assign it to `_`.  

```python
print(ngettext('{n} new message', '{n} new messages', n).format(n=n))
```

The `ngettext` method handles plurals. We give it the English singular, the  
English plural, and the number; it returns the right form for the current  
language, however many forms the language has. Note that we fill in the number  
with `format` *after* the translation; the translator must see the `{n}`  
placeholder.  

## Extracting texts

First, we create the `locales` directory and extract all marked texts into a  
template.  

```
$ mkdir locales
$ pybabel extract -o locales/messages.pot .
```

The `extract` command scans the Python files in the current directory and  
finds the calls to `_` and `ngettext`. The template contains the original  
texts with empty translations:  

```
#: main.py:10
msgid "Python programming language"
msgstr ""

#: main.py:11
msgid "Today is Monday"
msgstr ""
```

The `#:` comments tell the translator where each text is used.  

## Creating translations

Next, we create a translation file for Slovak.  

```
$ pybabel init -l sk -i locales/messages.pot -d locales
```

This creates the `locales/sk/LC_MESSAGES/messages.po` file. Babel  
automatically fills in the plural rule for Slovak in its header:  

```
"Plural-Forms: nplurals=3; plural=((n==1) ? 0 : (n>=2 && n<=4) ? 1 : 2);\n"
```

Now we, or a translator, fill in the `msgstr` lines. The `.po` file is plain  
text and can be edited in any text editor, or in a specialized tool such as  
Poedit.  

```
#: main.py:10
msgid "Python programming language"
msgstr "Programovací jazyk Python"

#: main.py:11
msgid "Today is Monday"
msgstr "Dnes je pondelok"

#: main.py:14
#, python-brace-format
msgid "{n} new message"
msgid_plural "{n} new messages"
msgstr[0] "{n} nová správa"
msgstr[1] "{n} nové správy"
msgstr[2] "{n} nových správ"
```

The plural text gets three translations, because Slovak has three plural  
forms. A German file would have two.  

## Compiling and running

Finally, we compile the `.po` files into `.mo` files.  

```
$ pybabel compile -d locales
compiling catalog locales/sk/LC_MESSAGES/messages.po to locales/sk/LC_MESSAGES/messages.mo
```

The directory structure now looks like this:  

```
locales/
├── messages.pot
└── sk/
    └── LC_MESSAGES/
        ├── messages.mo
        └── messages.po
```

We run the program in English and in Slovak.  

```
$ python main.py
Python programming language
Today is Monday
1 new message
2 new messages
5 new messages
$ python main.py sk
Programovací jazyk Python
Dnes je pondelok
1 nová správa
2 nové správy
5 nových správ
```

## Updating translations

Programs change, and new texts appear. We do not create the `.po` files from  
scratch again; that would throw away the existing translations. Instead, we  
extract a fresh template and merge it into the existing files.  

```
$ pybabel extract -o locales/messages.pot .
$ pybabel update -i locales/messages.pot -d locales
```

The `update` command keeps the existing translations and adds the new texts  
with empty `msgstr` lines. After translating them, we compile again.  

> **Tip:** do not commit the `.mo` files to version control; they can always  
> be generated from the `.po` files with `pybabel compile`.  

## Summary

| Task                       | locale module                          | Babel                                     |
|----------------------------|----------------------------------------|-------------------------------------------|
| Format a number            | `locale.format_string('%.2f', x, grouping=True)` | `format_decimal(x, locale='sk')` |
| Parse a number             | `locale.atof(s)`                       | `parse_decimal(s, locale='sk')`           |
| Format money               | `locale.currency(x, grouping=True)`    | `format_currency(x, 'EUR', locale='sk')`  |
| Format a date              | `dt.strftime('%x')`                    | `format_date(d, 'long', locale='sk')`     |
| Relative time              | —                                      | `format_timedelta(td, locale='sk')`       |
| Units, lists, plurals      | —                                      | `format_unit`, `format_list`, `plural_form` |
| Sort strings               | `sorted(words, key=locale.strxfrm)`    | —                                         |
| Needs installed locales    | yes                                    | no                                        |
| Safe with threads          | no (global setting)                    | yes                                       |

In this article we have formatted numbers, currencies, dates, and units for  
different languages and regions, and we have translated a Python program with  
`gettext` and Babel. For simple scripts on your own machine, the `locale`  
module is enough. For applications used by people in different countries,  
Babel is the better choice.
