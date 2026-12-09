# Date and time

Almost every program works with dates and times: an invoice has a due date,  
a log line has a timestamp, a website shows when an article was published, a  
game measures how long a round took. In this lesson, we learn how to work  
with dates and times in Python with the built-in `datetime` module, and a few  
helpers around it. We go step by step. Each step has a small, complete  
program that you can run and change.

**What you will learn**

- how to get the current date and time  
- how to create a date and read its parts  
- how to format dates as text, also in Slovak  
- how to read dates from text  
- how to compute with dates: differences, adding days, ages  
- what Unix time and ISO 8601 are  
- how to work with time zones  
- how to use the `dateutil` library for harder tasks

**What you should already know**

- strings, f-strings, lists, tuples, and dictionaries  
- `for` loops and `if` statements  
- functions and `try` / `except`

Most of the lesson uses only the standard library. For Steps 7 and 12, we  
install `python-dateutil`, and for Slovak month names optionally `babel`.


## The building blocks

The `datetime` module has several types. These are the ones you will use:

| Type | Stores | Example |
|------|--------|---------|
| `date` | a calendar date: year, month, day | 9 December 2026 |
| `time` | a time of day: hour, minute, second, microsecond | 14:30:00 |
| `datetime` | a date **and** a time | 9 December 2026, 14:30:00 |
| `timedelta` | a **duration**: a difference between two dates or times | 3 days, 4 hours |
| `timezone` | a fixed offset from UTC, e.g. UTC itself | +00:00 |

> **Watch out:** The module is called `datetime`, and one of the types in it  
> is called `datetime` too. This confuses everybody at first:  
>  
> ```python  
> import datetime  
> datetime.datetime.now()          # module.type.method  
>  
> from datetime import datetime  
> datetime.now()                   # type.method  
> ```  
>  
> Both work. In this lesson, we always import the types we need:  
> `from datetime import date, datetime, timedelta`. Then the names are short  
> and clear.


## Step 1: Today and now

```python
from datetime import date, datetime

today = date.today()
now = datetime.now()

print(today)
print(now)
print()

print('Year:  ', today.year)
print('Month: ', today.month)
print('Day:   ', today.day)
print()

print('Hour:  ', now.hour)
print('Minute:', now.minute)
print('Second:', now.second)
print('Micro: ', now.microsecond)
print()

print('Date part:', now.date())
print('Time part:', now.time())
```

```
$ python today.py
2026-12-09
2026-12-09 22:10:47.312845

Year:   2026
Month:  12
Day:    9

Hour:   22
Minute: 10
Second: 47
Micro:  312845

Date part: 2026-12-09
Time part: 22:10:47.312845
```

Your output shows your current date and time, of course.

- `date.today()` returns today's date.  
- `datetime.now()` returns the current date **and** time, down to the  
  **microsecond** (a millionth of a second).  
- The parts are **attributes**: `today.year`, `now.hour`, and so on. They  
  are numbers (`int`), so you can compute with them.  
- `now.date()` and `now.time()` split a `datetime` into its two parts.

When you print a date, Python uses the international format  
**year-month-day**. We learn other formats in Step 3.

### The day of the week

```python
from datetime import date

today = date.today()

DAYS = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

print(today.weekday())
print(DAYS[today.weekday()])
print(today.isoweekday())

if today.weekday() >= 5:
    print('It is the weekend!')
else:
    print('It is a working day.')
```

```
2
Wednesday
3
It is a working day.
```

- `weekday()` returns a number: **0 = Monday**, 1 = Tuesday, ...,  
  6 = Sunday. Because it starts at 0, it works as an index into a list of  
  day names.  
- `isoweekday()` is the same, but counts from **1 = Monday** to  
  7 = Sunday, as the international standard does.  
- Saturday and Sunday are 5 and 6, so `weekday() >= 5` means the weekend.

**Try it:** Make a list of the Slovak day names (`pondelok`, `utorok`,  
...) and print today's day in Slovak.


## Step 2: A specific date

To create a date or a datetime ourselves, we give the parts as arguments:

```python
from datetime import date, datetime, time

birthday = date(2003, 5, 17)
meeting = datetime(2026, 12, 15, 9, 30)
lunch = time(12, 15)

print(birthday)
print(meeting)
print(lunch)
print()

print(datetime.combine(birthday, lunch))
print(meeting.replace(hour=14, minute=0))
print(birthday.replace(year=2027))
```

```
$ python create.py
2003-05-17
2026-12-15 09:30:00
12:15:00

2003-05-17 12:15:00
2026-12-15 14:00:00
2027-05-17
```

- `date(year, month, day)` — the order is always **year, month, day**.  
- `datetime(year, month, day, hour, minute, second)` — the time parts are  
  optional and default to 0.  
- `datetime.combine(date, time)` joins a date and a time.  
- `replace(...)` returns a **copy** with some parts changed. Dates cannot be  
  changed in place, just like strings.

Python checks that the date exists:

```python
from datetime import date

try:
    d = date(2026, 2, 30)
except ValueError as e:
    print('Error:', e)
```

```
Error: day is out of range for month
```

There is no 30 February, so we get a `ValueError`. The same happens for  
month 13 or hour 25.

**Try it:** Is 29 February 2028 a valid date? And 29 February 2100? (In the  
Gregorian calendar, a year divisible by 100 is a leap year only if it is  
also divisible by 400.)


## Step 3: Formatting dates as text

`2026-12-09` is fine for computers, but people in Slovakia write  
`9. 12. 2026`, and in a letter `9. decembra 2026`. To turn a date into text  
in any format, we use `strftime` (*string format time*) with **format  
codes**.

```python
from datetime import datetime

dt = datetime(2026, 12, 9, 14, 5, 7)

print(dt.strftime('%d.%m.%Y'))
print(dt.strftime('%d.%m.%Y %H:%M'))
print(dt.strftime('%A, %d %B %Y'))
print(dt.strftime('%I:%M %p'))
print(dt.strftime('Day %j of the year, week %W'))
print()

print(f'{dt:%d.%m.%Y}')
print(f'{dt.day}. {dt.month}. {dt.year}')
```

```
$ python format.py
09.12.2026
09.12.2026 14:05
Wednesday, 09 December 2026
02:05 PM
Day 343 of the year, week 49

09.12.2026
9. 12. 2026
```

The most useful format codes:

| Code | Meaning | Example |
|------|---------|---------|
| `%d` | day of the month, 01–31 | `09` |
| `%m` | month as a number, 01–12 | `12` |
| `%Y` | year with century | `2026` |
| `%y` | year without century, 00–99 | `26` |
| `%H` | hour, 24-hour clock, 00–23 | `14` |
| `%I` | hour, 12-hour clock, 01–12 | `02` |
| `%p` | AM or PM | `PM` |
| `%M` | minute, 00–59 | `05` |
| `%S` | second, 00–59 | `07` |
| `%f` | microsecond, 000000–999999 | `000000` |
| `%A` | weekday name | `Wednesday` |
| `%a` | weekday name, short | `Wed` |
| `%B` | month name | `December` |
| `%b` | month name, short | `Dec` |
| `%j` | day of the year, 001–366 | `343` |
| `%U` | week of the year, weeks start on Sunday, 00–53 | `49` |
| `%W` | week of the year, weeks start on Monday, 00–53 | `49` |
| `%z` | UTC offset (for time-zone-aware times, Step 10) | `+0100` |
| `%Z` | time zone name (for aware times) | `CET` |
| `%%` | a `%` character | `%` |

Notice the difference between **`%m` (month)** and **`%M` (minute)**. Mixing  
them up is a very common mistake.

```python
print(f'{dt:%d.%m.%Y}')
```

In f-strings, a date can be formatted directly with the same codes after a  
colon. This is often the shortest way.

```python
print(f'{dt.day}. {dt.month}. {dt.year}')
```

`%d` and `%m` always add a leading zero (`09`). The Slovak style is usually  
without zeros and with spaces: `9. 12. 2026`. The easiest way to get it is  
to use the parts directly.

### Dates in Slovak

`%A` and `%B` give English names. There are three ways to get Slovak ones.

**1. Your own lists.** Simple, and works everywhere:

```python
from datetime import date

DAYS_SK = ['pondelok', 'utorok', 'streda', 'štvrtok', 'piatok', 'sobota', 'nedeľa']
MONTHS_SK = ['januára', 'februára', 'marca', 'apríla', 'mája', 'júna',
             'júla', 'augusta', 'septembra', 'októbra', 'novembra', 'decembra']


def format_sk(d):
    return f'{DAYS_SK[d.weekday()]} {d.day}. {MONTHS_SK[d.month - 1]} {d.year}'


print(format_sk(date(2026, 12, 9)))
print(format_sk(date(2027, 1, 1)))
```

```
streda 9. decembra 2026
piatok 1. januára 2027
```

The month names are in the form used in dates (*9. decembra*, not  
*9. december*). Months are numbered from 1, but list indexes from 0, so we  
use `d.month - 1`.

**2. The Babel library** knows the date formats of hundreds of languages:

```
$ pip install babel
```

```python
from datetime import date
from babel.dates import format_date

d = date(2026, 12, 9)

print(format_date(d, format='full', locale='sk'))
print(format_date(d, format='long', locale='sk'))
print(format_date(d, format='short', locale='sk'))
print(format_date(d, format='full', locale='cs'))
print(format_date(d, format='full', locale='de'))
```

```
streda 9. decembra 2026
9. decembra 2026
9. 12. 2026
středa 9. prosince 2026
Mittwoch, 9. Dezember 2026
```

**3. The `locale` module** can switch the language of `%A` and `%B`:

```python
import locale
locale.setlocale(locale.LC_TIME, 'sk_SK.UTF-8')     # Linux, macOS
```

But the name of the locale is different on each system (on Windows, for  
example `'Slovak'`), the language must be installed in the operating system  
(if not, you get `locale.Error: unsupported locale setting`), and the  
setting changes the whole program. That is why Babel or your own lists are  
usually the better choice.

**Try it:** Write a function that formats a `datetime` as  
`streda 9. decembra 2026 o 14:05`.


## Step 4: Reading dates from text

Dates often come as text: from the user, a file, or a web service. The  
opposite of `strftime` is `strptime` (*string parse time*). We give it the  
text and the format it is in.

```python
from datetime import datetime

dt1 = datetime.strptime('9.12.2026', '%d.%m.%Y')
dt2 = datetime.strptime('9. 12. 2026 14:05', '%d. %m. %Y %H:%M')
dt3 = datetime.strptime('Jun 1 2018 5:33PM', '%b %d %Y %I:%M%p')
t = datetime.strptime('23:33:45', '%H:%M:%S').time()

print(dt1)
print(dt2)
print(dt3)
print(t)
print(dt1.date())
```

```
$ python parse.py
2026-12-09 00:00:00
2026-12-09 14:05:00
2018-06-01 17:33:00
23:33:45
2026-12-09
```

- The format string must match the text **exactly**, including dots and  
  spaces.  
- `%d` and `%m` also accept numbers without a leading zero, so `9.12.2026`  
  works.  
- `strptime` always returns a `datetime`. If we need only the date, we use  
  `.date()`, and for only the time, `.time()`.

When the text does not match the format, we get a `ValueError`. Let us check  
dates typed by a user:

```python
from datetime import datetime


def parse_date(text):
    try:
        return datetime.strptime(text.strip(), '%d.%m.%Y').date()
    except ValueError:
        return None


for text in ['9.12.2026', ' 31.1.2027 ', '30.2.2026', '2026-12-09', 'tomorrow']:
    d = parse_date(text)
    if d:
        print(f'{text!r:15} -> {d}')
    else:
        print(f'{text!r:15} -> not a valid date')
```

```
'9.12.2026'     -> 2026-12-09
' 31.1.2027 '   -> 2027-01-31
'30.2.2026'     -> not a valid date
'2026-12-09'    -> not a valid date
'tomorrow'      -> not a valid date
```

`strptime` also rejects dates that do not exist, like 30 February.

### The ISO format: `fromisoformat`

For dates in the international format `2026-12-09`, there is a simpler  
method. We learn more about this format in Step 9.

```python
from datetime import date, datetime

print(date.fromisoformat('2026-12-09'))
print(datetime.fromisoformat('2026-12-09 14:05:00'))
print(datetime.fromisoformat('2026-12-09T14:05:00'))
```

```
2026-12-09
2026-12-09 14:05:00
2026-12-09 14:05:00
```

**Try it:** Change `parse_date` so that it accepts both `9.12.2026` and  
`2026-12-09`. Hint: try one format, and if it fails, the other.


## Step 5: Computing with dates

### The difference between two dates

Subtracting two dates gives a `timedelta`: a duration.

```python
from datetime import date, datetime

start = date(2026, 9, 1)
end = date(2027, 6, 30)

delta = end - start

print(delta)
print(type(delta))
print(delta.days)
print(f'{delta.days // 7} weeks and {delta.days % 7} days')
print()

t1 = datetime(2026, 12, 9, 8, 15)
t2 = datetime(2026, 12, 9, 16, 45)

work = t2 - t1

print(work)
print(work.total_seconds())
print(work.total_seconds() / 3600, 'hours')
```

```
$ python difference.py
302 days, 0:00:00
<class 'datetime.timedelta'>
302
43 weeks and 1 days

8:30:00
30600.0
8.5 hours
```

- `delta.days` is the number of whole days.  
- `total_seconds()` gives the whole duration in seconds. Divide by 60 for  
  minutes, by 3600 for hours.

> **Watch out:** A `timedelta` has the attributes `days`, `seconds`, and  
> `microseconds`, but `seconds` is only the **rest** after the days. For the  
> whole duration, always use `total_seconds()`.

### Adding and subtracting time

We can add a `timedelta` to a date or a datetime:

```python
from datetime import date, datetime, timedelta

today = date(2026, 12, 9)

print('Tomorrow:      ', today + timedelta(days=1))
print('Yesterday:     ', today - timedelta(days=1))
print('In two weeks:  ', today + timedelta(weeks=2))
print('100 days later:', today + timedelta(days=100))
print()

now = datetime(2026, 12, 9, 22, 30)
print('In 90 minutes: ', now + timedelta(minutes=90))
print('Due in 14 days:', (now + timedelta(days=14)).strftime('%d.%m.%Y'))
```

```
Tomorrow:       2026-12-10
Yesterday:      2026-12-08
In two weeks:   2026-12-23
100 days later: 2027-03-19
In 90 minutes:  2026-12-10 00:00:00
Due in 14 days: 23.12.2026
```

Python takes care of the different lengths of months, of leap years, and of  
crossing midnight or a new year.

`timedelta` accepts `weeks`, `days`, `hours`, `minutes`, `seconds`,  
`milliseconds`, and `microseconds`. Notice what is **missing**: months and  
years. They do not have a fixed length (a month has 28 to 31 days), so  
`timedelta` cannot handle them. Step 7 shows how.

### How many days until Christmas?

```python
from datetime import date

today = date.today()
christmas = date(today.year, 12, 24)

if today > christmas:
    christmas = date(today.year + 1, 12, 24)

days = (christmas - today).days

if days == 0:
    print('Merry Christmas! 🎄')
else:
    print(f'{days} days until Christmas Eve')
```

In Slovakia, Christmas Eve (24 December) is the main day, so we count to it.  
If this year's Christmas Eve is already past, we count to next year's.

We use `date`, not `datetime`. With `datetime.now()`, the time of day would  
be part of the difference: at 10 in the morning on 23 December, the  
difference to midnight of the 24th is only 14 hours, so `days` would be 0,  
and the program would wish *Merry Christmas* a day early.

### Counting working days

A loop over the days in a range is easy with `timedelta(days=1)`. Let us  
count the working days in December 2026:

```python
from datetime import date, timedelta

HOLIDAYS = {date(2026, 12, 24), date(2026, 12, 25), date(2026, 12, 26)}

start = date(2026, 12, 1)
end = date(2026, 12, 31)

working_days = 0
day = start

while day <= end:
    if day.weekday() < 5 and day not in HOLIDAYS:
        working_days += 1
    day += timedelta(days=1)

print(f'Working days: {working_days}')
```

```
Working days: 21
```

- `day += timedelta(days=1)` moves to the next day.  
- `day.weekday() < 5` is Monday to Friday.  
- Dates can be stored in a **set**, so `day not in HOLIDAYS` is a quick  
  check. (Add all the public holidays of the year to this set if you need  
  exact numbers.)

**Try it:** Count how many Fridays the 13th there are in the years 2026 to  
2030.


## Step 6: Comparing and sorting dates

Dates can be compared with `<`, `>`, `==`, and so on. An **earlier** date is  
**smaller**.

```python
from datetime import date

users = [
    ('John Doe', date(1985, 8, 21)),
    ('Roger Roe', date(1998, 2, 11)),
    ('Paul Anka', date(1977, 9, 5)),
    ('Lucia Smith', date(2001, 2, 2)),
    ('Jane Miller', date(1967, 5, 15)),
]

oldest = min(users, key=lambda user: user[1])
youngest = max(users, key=lambda user: user[1])

print('Oldest:  ', oldest[0], oldest[1])
print('Youngest:', youngest[0], youngest[1])
print()

for name, born in sorted(users, key=lambda user: user[1]):
    print(f'{born:%d.%m.%Y}  {name}')
print()

nineties = [name for name, born in users
            if date(1990, 1, 1) <= born < date(2000, 1, 1)]
print('Born in the 1990s:', nineties)
```

```
$ python compare.py
Oldest:   Jane Miller 1967-05-15
Youngest: Lucia Smith 2001-02-02

15.05.1967  Jane Miller
05.09.1977  Paul Anka
21.08.1985  John Doe
11.02.1998  Roger Roe
02.02.2001  Lucia Smith

Born in the 1990s: ['Roger Roe']
```

- The oldest person has the **smallest** (earliest) birth date, so we use  
  `min`.  
- `key=lambda user: user[1]` tells `min`, `max`, and `sorted` to compare the  
  users by their birth date.  
- `date(1990, 1, 1) <= born < date(2000, 1, 1)` checks a range, like with  
  numbers.

> **Note:** You cannot compare a `date` with a `datetime`; Python raises a  
> `TypeError`. Convert one of them first, for example with `dt.date()`.


## Step 7: Months, years, and ages

### Calculating an age

How old is somebody born on 8 November 1987? Subtracting the years is not  
enough: before their birthday this year, they are one year younger.

```python
from datetime import date


def age(born, today):
    years = today.year - born.year
    if (today.month, today.day) < (born.month, born.day):
        years -= 1
    return years


born = date(1987, 11, 8)

print(age(born, date(2026, 11, 7)))
print(age(born, date(2026, 11, 8)))
print(age(born, date.today()))
```

```
$ python age.py
38
39
39
```

`(today.month, today.day) < (born.month, born.day)` compares two **tuples**.  
Python compares tuples item by item: first the months, and if they are  
equal, the days. So the condition is true when this year's birthday has not  
come yet.

### Months and years with `relativedelta`

The **dateutil** library adds what `timedelta` lacks. Install it:

```
$ pip install python-dateutil
```

```python
from datetime import date
from dateutil.relativedelta import relativedelta

d = date(2026, 1, 31)

print(d + relativedelta(months=1))
print(d + relativedelta(months=2))
print(d + relativedelta(years=1, months=-1))
print()

born = date(1987, 11, 8)
today = date(2026, 12, 9)

diff = relativedelta(today, born)

print(diff)
print(f'{diff.years} years, {diff.months} months, and {diff.days} days')
```

```
$ python months.py
2026-02-28
2026-03-31
2026-12-31

relativedelta(years=+39, months=+1, days=+1)
39 years, 1 months, and 1 days
```

- `relativedelta(months=1)` adds one **calendar** month. From 31 January,  
  that would be 31 February, which does not exist, so it uses the last day  
  of February.  
- `relativedelta(today, born)` computes the difference in years, months,  
  and days. `diff.years` is the age.

**Try it:** A subscription starts on 15 March 2026 and is paid every month.  
Print the dates of the first 12 payments.


## Step 8: Unix time and timestamps

Computers often store time as a single number: the number of seconds since  
**1 January 1970, 00:00 UTC**. This moment is called the **Unix epoch**, and  
the number is **Unix time** or a **timestamp**. Many systems, files,  
databases, and APIs use it.

```python
import time
from datetime import datetime, timezone

print(time.time())
print(int(time.time()))
print()

ts = 1568576278
print(datetime.fromtimestamp(ts))
print(datetime.fromtimestamp(ts, timezone.utc))
print()

dt = datetime(2026, 12, 9, 22, 0, tzinfo=timezone.utc)
print(dt.timestamp())
```

```
$ python unix.py
1796850647.402591
1796850647

2019-09-15 21:37:58
2019-09-15 19:37:58+00:00

1796853600.0
```

(The first two numbers depend on when you run the program. The third line  
depends on your time zone; it is shown here for Central European Summer  
Time.)

- `time.time()` returns the current Unix time, with a fraction of a second.  
- `datetime.fromtimestamp(ts)` turns a timestamp into a datetime in your  
  **local** time. With `timezone.utc`, you get the time in UTC.  
- `dt.timestamp()` goes the other way.

A timestamp is the same in the whole world: it counts seconds from one fixed  
moment. Only its display depends on the time zone.

### Measuring how long something takes

To measure the running time of a piece of code, use `time.perf_counter()`.  
It is the most precise clock in Python, made exactly for this:

```python
import time

start = time.perf_counter()

total = sum(i * i for i in range(5_000_000))

elapsed = time.perf_counter() - start
print(f'Result: {total}')
print(f'It took {elapsed:.3f} seconds')
```

```
Result: 41666654166667500000
It took 0.312 seconds
```

The value of `perf_counter()` itself means nothing; only the **difference**  
between two calls is useful.


## Step 9: ISO 8601 — the international format

**ISO 8601** is an international standard for writing dates and times. It  
avoids the confusion between countries: is `05/04/2026` the 5th of April  
(Europe) or the 4th of May (USA)? In ISO 8601, it is always `2026-04-05`.

Its main rules:

- the order is from the **largest** unit to the smallest: **year, month,  
  day**, then hours, minutes, seconds: `2026-12-09`  
- the time uses the **24-hour** clock: `14:05:07`  
- the date and the time are separated by a `T`: `2026-12-09T14:05:07`  
- fractions of a second follow a dot: `14:05:07.250`  
- the time zone is at the end: `Z` for UTC, or the offset from UTC like  
  `+01:00`: `2026-12-09T14:05:07+01:00`  
- there is also a week format: `2026-W50-3` means the third day (Wednesday)  
  of week 50 of 2026

Use this format whenever dates are stored or exchanged between programs: in  
files, in databases, in JSON. A big advantage: when dates in this format are  
sorted as **text**, they are also sorted correctly by **time**.

```python
from datetime import date, datetime, timezone

now = datetime(2026, 12, 9, 14, 5, 7, 250000)

print(now.isoformat())
print(now.isoformat(sep=' ', timespec='seconds'))
print(now.date().isoformat())
print()

utc = datetime(2026, 12, 9, 13, 5, 7, tzinfo=timezone.utc)
print(utc.isoformat())
print(utc.isoformat().replace('+00:00', 'Z'))
print()

texts = ['2026-12-09', '20261209', '2026-12-09T14:05:07',
         '2026-12-09 14:05:07.250', '2026-12-09T14:05:07Z',
         '2026-12-09T14:05:07+01:00', '2026-W50-3']

for text in texts:
    print(f'{text:28} -> {datetime.fromisoformat(text)!r}')
```

```
$ python iso.py
2026-12-09T14:05:07.250000
2026-12-09 14:05:07
2026-12-09

2026-12-09T13:05:07+00:00
2026-12-09T13:05:07Z

2026-12-09                   -> datetime.datetime(2026, 12, 9, 0, 0)
20261209                     -> datetime.datetime(2026, 12, 9, 0, 0)
2026-12-09T14:05:07          -> datetime.datetime(2026, 12, 9, 14, 5, 7)
2026-12-09 14:05:07.250      -> datetime.datetime(2026, 12, 9, 14, 5, 7, 250000)
2026-12-09T14:05:07Z         -> datetime.datetime(2026, 12, 9, 14, 5, 7, tzinfo=datetime.timezone.utc)
2026-12-09T14:05:07+01:00    -> datetime.datetime(2026, 12, 9, 14, 5, 7, tzinfo=datetime.timezone(datetime.timedelta(seconds=3600)))
2026-W50-3                   -> datetime.datetime(2026, 12, 9, 0, 0)
```

- `isoformat()` writes a date or datetime in ISO 8601. With `sep=' '` it  
  uses a space instead of `T`, and `timespec='seconds'` drops the fractions.  
- `fromisoformat()` reads it back. Since Python 3.11, it understands almost  
  all common ISO 8601 forms, including `Z` and week dates. (Older Python  
  versions accept only the forms that `isoformat()` writes.)  
- `!r` in the f-string prints the `repr` of the object, which shows exactly  
  what was read, including the time zone.

### RFC 3339 and the `Z`

Web services often use **RFC 3339**, a stricter version of ISO 8601 for the  
internet: always a full date and time, and always a time zone, for example  
`2026-12-09T13:05:07Z`. The `Z` (*Zulu time*) means UTC.

> **Watch out:** Many examples on the internet create such a string with  
> `datetime.now().isoformat() + 'Z'`. **This is wrong.** `datetime.now()`  
> is your **local** time, but `Z` says *UTC*, so the time is off by one or  
> two hours (in Slovakia). Take the current time in UTC first:  
> `datetime.now(timezone.utc)`, as in the example above. We look at time  
> zones in Step 10.

### Week numbers

```python
from datetime import date

d = date(2026, 12, 9)

year, week, weekday = d.isocalendar()
print(f'{year}-W{week:02d}-{weekday}')

print(date.fromisocalendar(2026, 50, 1))
```

```
2026-W50-3
2026-12-07
```

`isocalendar()` returns the ISO year, week number, and weekday (1 = Monday).  
`fromisocalendar` goes the other way: here, the Monday of week 50.

> **Note:** In ISO weeks, the week number belongs to the week's **Thursday**.  
> So 31 December 2026 is in week 53 of 2026, but 1 January 2027 might still  
> be in week 53 of 2026 too. That is why `isocalendar()` returns its own  
> year.

### Dates in JSON

JSON (see the JSON lesson) has no date type, so dates are stored as ISO  
strings:

```python
import json
from datetime import date

event = {'name': 'Python course', 'start': date(2027, 2, 1).isoformat()}

text = json.dumps(event)
print(text)

loaded = json.loads(text)
start = date.fromisoformat(loaded['start'])
print(start.strftime('%d.%m.%Y'))
```

```
{"name": "Python course", "start": "2027-02-01"}
01.02.2027
```


## Step 10: Time zones

### Why time zones?

The Earth rotates, so the Sun rises at different times in different places.  
That is why the world is divided into **time zones**, each with its own  
local time. Many countries also switch their clocks twice a year for  
**daylight saving time** (summer time).

To avoid confusion, the world uses one common reference time: **UTC**  
(Coordinated Universal Time). UTC never changes with the seasons. Every  
local time is UTC plus or minus some hours:

| Place | Winter | Summer |
|-------|--------|--------|
| Slovakia (Central European Time) | UTC+1 (CET) | UTC+2 (CEST) |
| London | UTC+0 (GMT) | UTC+1 (BST) |
| New York | UTC−5 (EST) | UTC−4 (EDT) |
| Tokyo | UTC+9 | UTC+9 (no summer time) |

### Naive and aware

So far, our datetimes did not know anything about time zones. Python calls  
them **naive**. A naive `datetime(2026, 12, 9, 14, 0)` just says *14:00*,  
not *14:00 where*. A datetime with a time zone is called **aware**.

```python
from datetime import datetime, timezone

naive = datetime.now()
aware = datetime.now(timezone.utc)

print(naive, naive.tzinfo)
print(aware, aware.tzinfo)
```

```
2026-12-09 22:10:47.312845 None
2026-12-09 21:10:47.312845+00:00 UTC
```

The aware datetime has `+00:00` at the end and its `tzinfo` is set.

### The zoneinfo module

Time zones have names like `Europe/Bratislava`, `America/New_York`, or  
`Asia/Tokyo`. The `zoneinfo` module knows them all, including the dates of  
the switches to summer time.

> **Note for Windows:** Windows has no time zone database that Python can  
> use. Install it first with `pip install tzdata`. On Linux and macOS, it is  
> already part of the system.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

CITIES = {
    'Bratislava': 'Europe/Bratislava',
    'London': 'Europe/London',
    'New York': 'America/New_York',
    'Tokyo': 'Asia/Tokyo',
    'Sydney': 'Australia/Sydney',
}

for city, zone in CITIES.items():
    now = datetime.now(ZoneInfo(zone))
    print(f'{city:<11} {now:%d.%m. %H:%M}  {now:%Z} (UTC{now:%z})')
```

```
$ python world_clock.py
Bratislava  09.12. 22:10  CET (UTC+0100)
London      09.12. 21:10  GMT (UTC+0000)
New York    09.12. 16:10  EST (UTC-0500)
Tokyo       10.12. 06:10  JST (UTC+0900)
Sydney      10.12. 08:10  AEDT (UTC+1100)
```

`datetime.now(ZoneInfo('Asia/Tokyo'))` gives the current time in Tokyo. `%Z`  
is the short name of the zone, `%z` the offset from UTC. Notice that in  
Tokyo and Sydney it is already the next day.

How many time zone names are there?

```python
from zoneinfo import available_timezones

zones = sorted(available_timezones())
print(len(zones))
print([z for z in zones if z.startswith('Europe/B')])
```

```
599
['Europe/Belfast', 'Europe/Belgrade', 'Europe/Berlin', 'Europe/Bratislava', 'Europe/Brussels', 'Europe/Bucharest', 'Europe/Budapest', 'Europe/Busingen']
```

(The exact number depends on the version of the database.)

### Converting between time zones

A video call is planned for 15:00 in Bratislava. What time is it for the  
colleagues abroad?

```python
from datetime import datetime
from zoneinfo import ZoneInfo

meeting = datetime(2026, 12, 15, 15, 0, tzinfo=ZoneInfo('Europe/Bratislava'))

for zone in ['Europe/London', 'America/New_York', 'Asia/Tokyo', 'UTC']:
    local = meeting.astimezone(ZoneInfo(zone))
    print(f'{zone:<17} {local:%d.%m.%Y %H:%M}')
```

```
$ python meeting.py
Europe/London     15.12.2026 14:00
America/New_York  15.12.2026 09:00
Asia/Tokyo        15.12.2026 23:00
UTC               15.12.2026 14:00
```

- `tzinfo=ZoneInfo('Europe/Bratislava')` creates an **aware** datetime: 15:00  
  in Bratislava.  
- `astimezone(...)` converts it to another time zone. It is the **same  
  moment**, shown as a different local time.

### Summer time traps

In 2026, Slovakia switches from summer time back to winter time on  
25 October: at 3:00, the clocks go back to 2:00. That day has 25 hours.

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

tz = ZoneInfo('Europe/Bratislava')

start = datetime(2026, 10, 24, 12, 0, tzinfo=tz)
next_day = start + timedelta(days=1)

print(start, start.tzname())
print(next_day, next_day.tzname())

real = next_day.astimezone(timezone.utc) - start.astimezone(timezone.utc)
print('Really passed:', real)
```

```
2026-10-24 12:00:00+02:00 CEST
2026-10-25 12:00:00+01:00 CET
Really passed: 1 day, 1:00:00
```

Adding one day gives *the same clock time on the next day*, but really 25  
hours have passed. For such reasons, programs follow one important rule:

> **Store and compute in UTC, show in local time.** Save times in files and  
> databases as UTC (aware, in ISO format), and convert them to the user's time  
> zone only when you display them.

> **Note:** Older code and tutorials use the `pytz` library for time zones.  
> Since Python 3.9, `zoneinfo` is part of the standard library and is the  
> recommended way; you do not need `pytz` for new code.


## Step 11: The calendar module

The built-in `calendar` module has a few handy functions for whole months  
and years.

```python
import calendar

print(calendar.month(2026, 12))

print(calendar.isleap(2028))
print(calendar.isleap(2100))
print(calendar.monthrange(2026, 2))
print(calendar.monthrange(2028, 2)[1])
```

```
$ python cal.py
   December 2026
Mo Tu We Th Fr Sa Su
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31

True
False
(calendar.SUNDAY, 28)
29
```

- `calendar.month(year, month)` returns a small text calendar.  
- `isleap(year)` checks a leap year.  
- `monthrange(year, month)` returns a tuple: the weekday of the first day,  
  and the **number of days** in the month. Use `[1]` to get just the number  
  of days. (Since Python 3.12, the weekday is shown as `calendar.SUNDAY`; it  
  still works as the number 6, with 0 = Monday. Older versions show `6`.)


## Step 12: The dateutil library

We used `relativedelta` from **dateutil** in Step 7. The library can do more.  
(Install it with `pip install python-dateutil`.)

### Reading dates in any format

`dateutil.parser.parse` guesses the format by itself:

```python
from dateutil import parser

texts = ['2026-12-09', 'December 9, 2026', '9 Dec 2026 14:05',
         'Wednesday, 9 December 2026 14:05:07', '2026-12-09T14:05:07+01:00',
         '24/12/2026']

for text in texts:
    print(f'{text:38} -> {parser.parse(text)}')

print()
print(parser.parse('05/04/2026'))
print(parser.parse('05/04/2026', dayfirst=True))
```

```
$ python dateutil_parse.py
2026-12-09                             -> 2026-12-09 00:00:00
December 9, 2026                       -> 2026-12-09 00:00:00
9 Dec 2026 14:05                       -> 2026-12-09 14:05:00
Wednesday, 9 December 2026 14:05:07    -> 2026-12-09 14:05:07
2026-12-09T14:05:07+01:00              -> 2026-12-09 14:05:07+01:00
24/12/2026                             -> 2026-12-24 00:00:00

2026-05-04 00:00:00
2026-04-05 00:00:00
```

This is convenient, but look at the last two lines. `24/12/2026` is  
clear, because there is no month 24. But in `05/04/2026`, both numbers could  
be the month. By default, `parse` assumes the **American** order, month  
first: 4 May. For European dates, use `dayfirst=True`.

> **Watch out:** Use `parser.parse` for messy data from many sources. When  
> you know the format, `strptime` is safer: it never guesses.

### Repeating events

**Recurrence rules** describe events that repeat: every Monday, every other  
week, the last Friday of every month. They come from calendar programs.

```python
from datetime import datetime
from dateutil.rrule import rrule, WEEKLY, MONTHLY, MO, FR

start = datetime(2026, 12, 7, 18, 0)

print('Every other Monday, 4 times:')
for dt in rrule(WEEKLY, interval=2, byweekday=MO, count=4, dtstart=start):
    print('   ', dt.strftime('%a %d.%m.%Y %H:%M'))

print('The last Friday of each month, until April:')
for dt in rrule(MONTHLY, byweekday=FR(-1), dtstart=start, until=datetime(2027, 5, 1)):
    print('   ', dt.strftime('%a %d.%m.%Y'))
```

```
Every other Monday, 4 times:
    Mon 07.12.2026 18:00
    Mon 21.12.2026 18:00
    Mon 04.01.2027 18:00
    Mon 18.01.2027 18:00
The last Friday of each month, until April:
    Fri 25.12.2026
    Fri 29.01.2027
    Fri 26.02.2027
    Fri 26.03.2027
    Fri 30.04.2027
```

- `rrule(WEEKLY, interval=2, ...)` means *every 2 weeks*.  
- `byweekday=MO` chooses Mondays; `FR(-1)` means *the last Friday*  
  (`FR(1)` would be the first).  
- `count=4` stops after four dates; `until=...` stops at a date.

### The next Friday

`relativedelta` can also jump to a weekday:

```python
from datetime import date
from dateutil.relativedelta import relativedelta, FR

today = date(2026, 12, 9)

print(today + relativedelta(weekday=FR))
print(today + relativedelta(months=1, day=1))
print(today + relativedelta(day=31))
```

```
2026-12-11
2027-01-01
2026-12-31
```

- `weekday=FR` — the next Friday (or today, if today is a Friday).  
- `months=1, day=1` — the first day of the next month.  
- `day=31` — the last day of this month (`relativedelta` never goes past  
  the end of the month, so `day=31` works for every month).


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `AttributeError: module 'datetime' has no attribute 'now'` | `import datetime` and then `datetime.now()` | `from datetime import datetime`, or `datetime.datetime.now()` |
| `AttributeError: type object 'datetime.datetime' has no attribute 'datetime'` | `from datetime import datetime` and then `datetime.datetime(...)` | Just `datetime(...)` |
| `ValueError: day is out of range for month` | A date that does not exist | Check the input; catch `ValueError` |
| `ValueError: time data '...' does not match format '...'` | The text and the `strptime` format differ | Make the format match exactly; dots and spaces too |
| Minutes appear where the month should be | `%M` instead of `%m` | `%m` = month, `%M` = minute |
| Wrong result from `timedelta.seconds` | `seconds` is only the rest after whole days | Use `total_seconds()` |
| `timedelta(months=1)` gives `TypeError` | `timedelta` has no months or years | Use `relativedelta` from `dateutil` |
| `TypeError: can't compare datetime.datetime to datetime.date` | Mixing `date` and `datetime` | Convert with `.date()` |
| `TypeError: can't subtract offset-naive and offset-aware datetimes` | Mixing naive and aware datetimes | Make both aware (or both naive) |
| The time is one or two hours wrong | Local time labeled as UTC, e.g. `now().isoformat() + 'Z'` | Use `datetime.now(timezone.utc)` |
| `ZoneInfoNotFoundError` on Windows | The time zone database is missing | `pip install tzdata` |
| `locale.Error: unsupported locale setting` | The language is not installed in the system | Use Babel or your own lists of names |
| `05/04/2026` read as 4 May | `dateutil` assumes month first | `parser.parse(text, dayfirst=True)` |
| A countdown is a day off | Using `datetime.now()` where only the date matters | Use `date.today()` |


## Summary

- `date` is a day, `time` is a time of day, `datetime` is both, `timedelta`  
  is a duration.  
- `date.today()` and `datetime.now()` give the current date and time.  
- Create dates with `date(year, month, day)`; the parts are attributes:  
  `d.year`, `d.month`, `d.day`; `weekday()` counts from 0 = Monday.  
- `strftime` turns a date into text, `strptime` reads text into a date; the  
  format codes like `%d.%m.%Y` must match.  
- For Slovak names, use your own lists or Babel.  
- Subtracting dates gives a `timedelta`; adding a `timedelta` moves a date.  
  Use `relativedelta` for months and years.  
- Dates compare like numbers: earlier is smaller; use `min`, `max`, and  
  `sorted`.  
- Unix time counts seconds since 1970; `time.perf_counter()` measures  
  durations.  
- Use ISO 8601 (`2026-12-09T14:05:07+01:00`) to store and exchange dates;  
  `isoformat()` and `fromisoformat()` write and read it.  
- Aware datetimes know their time zone; use `zoneinfo` for zone names and  
  `astimezone` to convert. Store in UTC, show in local time.


## Exercises

1. **Day of birth.** Ask the user for their birth date in the format  
   `d.m.yyyy`, and print on which day of the week they were born, in  
   Slovak.  
2. **Next birthday.** For the same birth date, print how many days remain  
   until the next birthday, and how old the user will be then.  
3. **Invoice.** An invoice is issued today and is due in 14 days. If the  
   due date falls on a Saturday or Sunday, move it to the next Monday. Print  
   both dates in the format `9. 12. 2026`.  
4. **Calendar of a month.** Without the `calendar` module, print a calendar  
   of a month: a header with Slovak day abbreviations (`Po Ut St Št Pi So  
   Ne`) and the days in the right columns. Hint: `monthrange` or  
   `date(year, month, 1).weekday()` tells you where the first day goes.  
5. **Log durations.** For the log in the regex lesson, read the times of all  
   lines and print how much time passed between the first and the last line,  
   and between each two neighboring lines.  
6. **Stopwatch.** Write a program that asks the user to press Enter to start  
   and again to stop, and prints the measured time in seconds with two  
   decimal places.  
7. **World meeting planner.** Ask for a meeting date and time in Bratislava,  
   and print the local times in London, New York, and Tokyo. Mark the cities  
   where the meeting falls outside of 8:00–18:00.  
8. **Recurring payments.** With `rrule`, print the dates of a monthly payment  
   on the 15th of each month for the next year. If the 15th is a weekend day,  
   print the following Monday instead.
