# Stock market data with yfinance

In this lesson we learn how to download stock prices with Python. We go  
step by step. Each step has a small, complete program that you can run and  
change. We start with a single price, then work with whole tables of  
prices, draw charts, and at the end we build a few useful tools: an  
investment calculator, a list of the best and worst days, and a small  
portfolio tracker.

**What you will learn**

- what a stock, a ticker symbol, and a price history are  
- how to get the current price and information about a company  
- how to download prices for a day, a month, or many years  
- how to work with a table of prices (a pandas DataFrame)  
- how to compute minimum, maximum, average, and change in percent  
- how to save data to a CSV file  
- how to draw price charts with matplotlib  
- how to compare several stocks

**What you should already know**

- variables, lists, and dictionaries  
- `for` loops  
- functions  
- f-strings, including formats like `{price:.2f}`  
- a little matplotlib is helpful, but not required

> **Important:** This lesson is about programming, not about investing.  
> Nothing here is financial advice. The prices in the examples are from  
> the day the lesson was written. When you run the programs, you will get  
> different numbers.


## Some words first

### What is a stock?

A company can be split into many small pieces called **shares** (or  
**stocks**). If you own one share of Apple, you own a tiny part of Apple.  
Shares are bought and sold on a **stock exchange**, for example the New  
York Stock Exchange or the Frankfurt Stock Exchange.

The **price** of a share changes all the time. When many people want to  
buy, the price goes up. When many people want to sell, it goes down.

### Ticker symbols

Every stock has a short name called a **ticker symbol**. We use it to tell  
the computer which stock we want.

| Company | Ticker |
|---------|--------|
| Apple | `AAPL` |
| Microsoft | `MSFT` |
| Alphabet (Google) | `GOOGL` |
| Tesla | `TSLA` |
| Coca-Cola | `KO` |

Stocks from other countries have an ending that says where they are  
traded. For example `VOW3.DE` is Volkswagen in Germany, and `NOKIA.HE` is  
Nokia in Helsinki. If you do not know a ticker, search for the company on  
the Yahoo Finance website. The ticker is shown next to the name.

### One day of prices

For each trading day, we get five numbers. They are often called  
**OHLCV**:

| Name | Meaning |
|------|---------|
| **Open** | the price at the start of the day |
| **High** | the highest price during the day |
| **Low** | the lowest price during the day |
| **Close** | the price at the end of the day |
| **Volume** | how many shares were traded that day |

The **Close** price is the one people use most often. When someone says  
"Apple went up 2 % yesterday", they compare yesterday's close with the  
close of the day before.

Stock exchanges are closed on weekends and holidays, so there is no data  
for those days.


## Installing yfinance

**Yahoo Finance** is a website with prices of stocks, currencies, and much  
more. **yfinance** is a Python library that downloads this data for us.

```
$ pip install yfinance matplotlib
```

This also installs **pandas**, a library for working with tables. yfinance  
gives us its data as pandas tables, so we will learn a little pandas too.

We import yfinance under the short name `yf`. Everybody does it this way:

```python
import yfinance as yf
```

Check that it works:

```python
import yfinance as yf
print(yf.__version__)
```

yfinance needs an internet connection. It is a free, unofficial library.  
It is great for learning and personal projects, but Yahoo may change  
things or limit how often you can download. If you get errors, wait a few  
minutes and update the library with `pip install --upgrade yfinance`.


## Step 1: The current price

Let us start with the simplest question: how much does one Apple share  
cost right now?

```python
import yfinance as yf

apple = yf.Ticker('AAPL')
price = apple.fast_info['lastPrice']

print(f'Apple: {price:.2f} USD')
```

```
$ python price.py
Apple: 352.27 USD
```

Let us look at each line.

```python
apple = yf.Ticker('AAPL')
```

`yf.Ticker` creates an object that stands for one stock. We give it the  
ticker symbol. Nothing is downloaded yet. The object only remembers which  
stock we want.

```python
price = apple.fast_info['lastPrice']
```

`fast_info` is a small collection of basic facts about the stock. We read  
it like a dictionary. `'lastPrice'` is the latest known price. Now yfinance  
connects to the internet and downloads it.

```python
print(f'Apple: {price:.2f} USD')
```

The price is a float like `352.269989013671`. With `:.2f` we print it  
with two decimal places.

When the stock exchange is closed (at night, on weekends), you get the  
last price from when it was open.

**Try it:** Print the current price of Microsoft (`MSFT`) and Tesla  
(`TSLA`).


## Step 2: Information about a company

A `Ticker` knows much more than the price. The `info` attribute is a big  
dictionary with information about the company.

```python
import yfinance as yf

apple = yf.Ticker('AAPL')
info = apple.info

print(info['longName'])
print(info['sector'])
print(info['industry'])
print(info['country'])
print(info['website'])
print(info['fullTimeEmployees'])
print(info['currency'])
print(info['marketCap'])
```

```
$ python info.py
Apple Inc.
Technology
Consumer Electronics
United States
https://www.apple.com
167000
USD
5119251841024
```

- `longName` is the full name of the company.  
- `sector` and `industry` tell us what the company does.  
- `currency` is the currency of the price. Apple is traded in US dollars.  
- `marketCap` (market capitalization) is the price of one share times the  
  number of all shares. It is what the whole company is worth on the  
  stock market. Here it is about 5 trillion dollars.

The `info` dictionary has more than 150 keys. To see all of them, print  
the keys:

```python
for key in sorted(info):
    print(key)
```

**Try it:** Find the key with the long text that describes the business  
of the company. (Hint: its name contains the word *Summary*.)

### When a key is missing

Not every company has every key. A small company may have no  
`fullTimeEmployees`. With square brackets, a missing key causes a  
`KeyError`, and the program stops. The dictionary method `get` is safer:  
it returns a default value instead.

```python
import yfinance as yf

symbols = ['AAPL', 'MSFT', 'TSLA', 'NOKIA.HE', 'VOW3.DE']

for symbol in symbols:

    info = yf.Ticker(symbol).info

    name = info.get('longName', 'unknown')
    price = info.get('currentPrice', 'unknown')
    currency = info.get('currency', '')

    print(f'{symbol:<10} {name:<25} {price} {currency}')
```

```
$ python companies.py
AAPL       Apple Inc.                352.27 USD
MSFT       Microsoft Corporation     457.89 USD
TSLA       Tesla, Inc.               349.02 USD
NOKIA.HE   Nokia Oyj                 7.334 EUR
VOW3.DE    Volkswagen AG             64.58 EUR
```

`{symbol:<10}` prints the text left-aligned in a column 10 characters  
wide. This makes a neat table.

Notice that Nokia and Volkswagen are priced in euros. Always check the  
currency before you compare prices.

**Try it:** Add the ticker `XYZXYZ`, which does not exist. What does the  
program print for it?


## Step 3: Price history

The current price is just one number. Much more interesting is how the  
price changed over time. The `history` method downloads the prices for  
many days at once.

```python
import yfinance as yf

apple = yf.Ticker('AAPL')
data = apple.history(period='1mo')

print(data)
```

```
$ python history.py
                                 Open        High  ...  Dividends  Stock Splits
Date                                               ...
2026-11-10 00:00:00-05:00  351.083232  353.601307  ...       0.00           0.0
2026-11-11 00:00:00-05:00  349.284585  355.639772  ...       0.00           0.0
2026-11-12 00:00:00-05:00  357.809998  359.369995  ...       0.27           0.0
...
2026-12-08 00:00:00-05:00  350.630005  354.700012  ...       0.00           0.0
2026-12-09 00:00:00-05:00  353.559998  353.844604  ...       0.00           0.0

[21 rows x 7 columns]
```

`period='1mo'` means *the last month*. We got a **table**: one row for each  
trading day. A month has about 21 trading days, because there is no  
trading on weekends.

The table is too wide for the screen, so the middle columns are hidden and  
replaced with `...`. We fix this in a moment.

### What is a DataFrame?

The table that `history` returns is a **DataFrame**. It is the main data  
type of the pandas library. You can imagine it as a spreadsheet in Python:

- it has **columns** with names: `Open`, `High`, `Low`, `Close`,  
  `Volume`, `Dividends`, `Stock Splits`  
- it has **rows**, and each row has a label called the **index**; here the  
  index is the date

The date is printed as `2026-11-10 00:00:00-05:00`: the day, the time, and  
the time zone of New York (5 hours behind UTC). For daily data, the time  
is always midnight, so only the day matters.

### Looking at the table

A DataFrame has a few handy tools for a first look:

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='1mo')

print(data.shape)
print(data.columns)

print(data.head(3))
print(data.tail(3))
```

- `data.shape` is a tuple `(rows, columns)`, here `(21, 7)`.  
- `data.columns` lists the names of the columns.  
- `data.head(3)` returns the first 3 rows, `data.tail(3)` the last 3.  
  Without a number, you get 5 rows.

### Choosing columns

We can choose only the columns we need. We put their names in a list  
inside square brackets. And `round(2)` rounds all numbers to two decimal  
places. Now the table fits on the screen:

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='5d')

table = data[['Open', 'High', 'Low', 'Close', 'Volume']].round(2)
print(table)
```

```
$ python table.py
                             Open    High     Low   Close    Volume
Date
2026-12-03 00:00:00-05:00  349.49  349.49  343.72  346.85  33543900
2026-12-04 00:00:00-05:00  349.76  350.92  344.27  345.87  34402400
2026-12-07 00:00:00-05:00  348.84  352.16  345.33  349.46  30014900
2026-12-08 00:00:00-05:00  350.63  354.70  348.16  354.05  38081400
2026-12-09 00:00:00-05:00  353.56  353.84  348.14  352.27  25446078
```

Look at the double square brackets: `data[['Open', 'High']]`. The outer  
brackets select from the table, the inner brackets are a Python list of  
column names.

On 8 December the price opened at 350.63, went as high as 354.70 and as  
low as 348.16, and closed at 354.05. About 38 million shares were traded.

**Try it:** Print only the `Close` and `Volume` columns for the last  
10 days (`period='10d'`).


## Step 4: Choosing the time range

The `period` parameter accepts these values:

| Period | Meaning |
|--------|---------|
| `'1d'`, `'5d'` | 1 day, 5 days |
| `'1mo'`, `'3mo'`, `'6mo'` | 1, 3, 6 months |
| `'1y'`, `'2y'`, `'5y'`, `'10y'` | 1, 2, 5, 10 years |
| `'ytd'` | from 1 January of this year until today (*year to date*) |
| `'max'` | everything that is available |

Instead of a period, we can give exact dates with `start` and `end`. The  
dates are strings in the form `'YYYY-MM-DD'`:

```python
data = apple.history(start='2025-01-01', end='2025-02-01')
```

This gives us the trading days of January 2025. Watch out: the `end` day  
itself is **not** included, just like the end of `range()`.

### Shorter steps: intervals

By default, we get one row per day. The `interval` parameter changes this:

```python
data = apple.history(period='5d', interval='1h')
```

Now we get one row for every hour of trading. Common intervals are `'1m'`  
(one minute), `'5m'`, `'15m'`, `'1h'`, `'1d'` (the default), `'1wk'`, and  
`'1mo'`.

Yahoo does not keep very detailed data for long. Minute data is only  
available for the last few days, and hourly data for about two years.

**Try it:** Download Apple's prices for the whole year 2020 with one row  
per week. How many rows do you get?


## Step 5: Working with one column

Usually we need only one column, most often `Close`. We take it out of the  
table with its name in square brackets:

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='1mo')

close = data['Close']
print(close)
```

```
$ python close.py
Date
2026-11-10 00:00:00-05:00    348.245392
2026-11-11 00:00:00-05:00    355.359985
2026-11-12 00:00:00-05:00    354.880005
...
2026-12-08 00:00:00-05:00    354.049988
2026-12-09 00:00:00-05:00    352.269989
Name: Close, dtype: float64
```

One column of a DataFrame is called a **Series**. It is like a list of  
numbers, where each number has a label (here, the date).

A Series can do calculations for us. We do not have to write any loops:

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='1y')
close = data['Close']

print(f'Days:    {len(close)}')
print(f'Lowest:  {close.min():.2f}')
print(f'Highest: {close.max():.2f}')
print(f'Average: {close.mean():.2f}')

best_day = close.idxmax()
print(f'Highest close was on {best_day.date()}')
```

```
$ python stats.py
Days:    251
Lowest:  245.84
Highest: 358.54
Average: 299.20
Highest close was on 2026-11-27
```

- `len(close)` is the number of values: 251 trading days in one year.  
- `min()`, `max()`, and `mean()` give the lowest, highest, and average  
  value. (*Mean* is the mathematical word for average.)  
- `idxmax()` does not give the highest value, but its **label**: the date  
  when the price was highest. There is also `idxmin()`.  
- The label is a date and time. `.date()` keeps only the date, so it  
  prints nicely.

**Try it:** Find the day with the highest **trading volume** in the last  
year. Use the `Volume` column.


## Step 6: How much did the price change?

A typical question: how much did a stock go up or down in the last year?  
We need the first and the last price.

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='1y')
close = data['Close']

first = close.iloc[0]
last = close.iloc[-1]

change = (last - first) / first * 100

print(f'One year ago: {first:.2f}')
print(f'Today:        {last:.2f}')
print(f'Change:       {change:+.1f} %')
```

```
$ python change.py
One year ago: 277.81
Today:        352.27
Change:       +26.8 %
```

```python
first = close.iloc[0]
last = close.iloc[-1]
```

`iloc` means *integer location*. It picks a value by its **position**, just  
like the index of a list: `0` is the first value, `-1` is the last one.

```python
change = (last - first) / first * 100
```

This is the usual formula for a change in percent: the difference divided  
by the starting value, times 100. If the price goes from 100 to 120, the  
change is `(120 - 100) / 100 * 100 = 20` percent.

In the f-string, `:+.1f` prints one decimal place and always shows the  
sign, so we see `+26.8` or `-4.3`.

**Try it:** Turn this code into a function `yearly_change(symbol)` that  
returns the change in percent. Call it for five different stocks.


## Step 7: Going through the rows with a loop

Sometimes we want to go through the table row by row, like through a  
list. The `iterrows` method gives us each row together with its date.

```python
import yfinance as yf

data = yf.Ticker('AAPL').history(period='5d')

for date, row in data.iterrows():

    open_price = row['Open']
    close_price = row['Close']

    if close_price > open_price:
        direction = 'up'
    else:
        direction = 'down'

    day = date.date()
    print(f'{day}  {open_price:7.2f} -> {close_price:7.2f}  {direction}')
```

```
$ python days.py
2026-12-03   349.49 ->  346.85  down
2026-12-04   349.76 ->  345.87  down
2026-12-07   348.84 ->  349.46  up
2026-12-08   350.63 ->  354.05  up
2026-12-09   353.56 ->  352.27  down
```

- In each pass of the loop, `date` is the label of the row and `row` is the  
  row itself.  
- We read the values from `row` by the column name, like from a  
  dictionary.  
- We compare the close with the open to see if the price went up during  
  the day.  
- `date.date()` keeps only the day from the date and time.

Loops over rows are easy to understand, but they are slow for big tables.  
For a few hundred rows, it does not matter.

**Try it:** Count how many days in the last year the price went up during  
the day, and how many days it went down.


## Step 8: Not only stocks

Yahoo Finance has much more than company stocks. The tickers just look a  
bit different:

| What | Example ticker | Meaning |
|------|----------------|---------|
| stock index | `^GSPC` | S&P 500, the 500 biggest US companies together |
| stock index | `^GDAXI` | DAX, the 40 biggest German companies |
| currency | `EURUSD=X` | how many US dollars one euro costs |
| cryptocurrency | `BTC-USD` | Bitcoin in US dollars |
| commodity | `GC=F` | gold, price for one ounce |

Everything works the same way as with stocks:

```python
import yfinance as yf

symbols = ['^GSPC', 'EURUSD=X', 'BTC-USD', 'GC=F']

for symbol in symbols:

    ticker = yf.Ticker(symbol)

    name = ticker.info.get('shortName', symbol)
    price = ticker.fast_info['lastPrice']

    print(f'{symbol:<10} {name:<20} {price:12,.2f}')
```

```
$ python markets.py
^GSPC      S&P 500                  7,258.07
EURUSD=X   EUR/USD                      1.09
BTC-USD    Bitcoin USD             50,189.08
GC=F       Gold Feb 27              3,871.00
```

The format `:12,.2f` means: 12 characters wide, a comma between  
thousands, and two decimal places. The numbers are right-aligned, so the  
decimal points line up.

Unlike stock exchanges, cryptocurrencies are traded every day, also on  
weekends. So `BTC-USD` has about 365 rows per year, not 251.

**Try it:** Find out how many Czech crowns one euro costs. The ticker is  
`EURCZK=X`.


## Step 9: Many stocks at once with `download`

When we need several stocks, the function `yf.download` gets them all in  
one go.

```python
import yfinance as yf

data = yf.download(['AAPL', 'MSFT', 'GOOGL'], period='5d', progress=False)
close = data['Close'].round(2)

print(close)
```

```
$ python download.py
Ticker        AAPL   GOOGL    MSFT
Date
2026-12-03  346.85  291.49  467.11
2026-12-04  345.87  285.17  450.00
2026-12-07  349.46  287.75  458.57
2026-12-08  354.05  284.55  476.88
2026-12-09  352.27  282.54  457.89
```

- `yf.download` takes a list of tickers and the same `period`, `start`,  
  `end`, and `interval` parameters as `history`.  
- `progress=False` turns off the progress bar that yfinance prints  
  otherwise.  
- `data['Close']` is a table with the closing prices: one column for  
  each stock.

Now one column is one stock. To get the prices of Microsoft only, we  
write `close['MSFT']`.

**Try it:** Download the closing prices of five companies for the last  
month. Which one had the highest price at the end of the month?


## Step 10: Save the data to a file

Downloading takes time, and Yahoo does not like it when we download the  
same data again and again. It is a good idea to save the data to a file  
and work with the file.

The most common format for tables is **CSV** (comma-separated values). It  
is a plain text file that you can open in Excel or LibreOffice.

```python
import yfinance as yf

data = yf.Ticker('MSFT').history(period='1y')

data.round(2).to_csv('msft.csv')
print('Saved msft.csv')
```

Open `msft.csv` in a text editor. The beginning looks like this:

```
Date,Open,High,Low,Close,Volume,Dividends,Stock Splits
2025-12-10 00:00:00-05:00,480.05,480.27,471.17,474.63,35756200,0.0,0.0
...
```

We rounded the numbers to two decimal places with `round(2)` before  
saving. Otherwise the file would be full of numbers like  
`480.05122749108295`.

The first line contains the column names. Each next line is one day, with  
the values separated by commas.

### Reading the file back

To load the table again, we use pandas directly:

```python
import pandas as pd

data = pd.read_csv('msft.csv', index_col='Date')

print(data.shape)
print(data['Close'].tail(3))
```

```
$ python load.py
(251, 7)
Date
2026-12-07 00:00:00-05:00    458.57
2026-12-08 00:00:00-05:00    476.88
2026-12-09 00:00:00-05:00    457.89
Name: Close, dtype: float64
```

- We import pandas as `pd`. This is the usual short name.  
- `index_col='Date'` says that the `Date` column should be the index  
  (the labels of the rows), just like in the original table.

The program works without an internet connection, and it is fast.

**Try it:** Save the prices of three different stocks into three files  
named after the ticker, for example `AAPL.csv`. Use a loop and an  
f-string for the file name.


## Step 11: Draw a price chart

Numbers are fine, but a chart shows the story at a glance. We use the  
matplotlib library.

```python
import yfinance as yf
import matplotlib.pyplot as plt

data = yf.Ticker('AAPL').history(period='1y')

plt.plot(data.index, data['Close'])

plt.title('Apple stock price, last year')
plt.xlabel('Date')
plt.ylabel('Price (USD)')
plt.grid(True)

plt.savefig('apple.png')
plt.show()
```

- `plt.plot(x, y)` draws a line. On the x axis we put the dates  
  (`data.index`), on the y axis the closing prices.  
- `title`, `xlabel`, and `ylabel` add text to the chart.  
- `grid(True)` draws light lines in the background, so the values are  
  easier to read.  
- `savefig` saves the chart as an image. `show` opens a window with the  
  chart. The program waits until you close the window.

Always call `savefig` **before** `show`. After the window is closed, the  
chart is gone, and you would save an empty image.

**Try it:** Draw the chart of Bitcoin (`BTC-USD`) for the last 5 years.


## Step 12: Moving averages

Daily prices jump up and down a lot. To see the general direction, people  
use a **moving average**. The 20-day moving average for a day is the  
average of the last 20 closing prices. The next day, the oldest price  
drops out and the newest one comes in: the window of 20 days *moves*.

pandas computes it with `rolling`:

```python
import yfinance as yf
import matplotlib.pyplot as plt

data = yf.Ticker('AAPL').history(period='1y')
close = data['Close']

ma20 = close.rolling(20).mean()
ma50 = close.rolling(50).mean()

plt.plot(close.index, close, label='Price')
plt.plot(ma20.index, ma20, label='20-day average')
plt.plot(ma50.index, ma50, label='50-day average')

plt.title('Apple with moving averages')
plt.legend()
plt.grid(True)

plt.savefig('apple_ma.png')
plt.show()
```

```python
ma20 = close.rolling(20).mean()
```

Read it like a sentence: *take the closing prices, look at windows of 20  
values, and compute the mean of each window*. The result is a new Series  
with the same dates.

The first 19 values of `ma20` are empty, because there are not yet  
20 prices to average. pandas marks empty values as `NaN` (*not a number*).  
matplotlib simply leaves them out, so the line starts a bit later.

The `label` of each line is shown in the box that `plt.legend()` draws.

Look at the chart: the 20-day line follows the price closely, the 50-day  
line is smoother and slower. The longer the window, the smoother the line.

**Try it:** Add a 100-day moving average. Then change the period to  
`'2y'`.


## Step 13: Which stock did best?

We want to compare four stocks over the last year. But their prices are  
very different: one costs 200 dollars, another 450. If we draw them in one  
chart, we cannot compare them well.

The trick: we pretend that we put 100 dollars into each stock a year ago,  
and we draw how these 100 dollars grew.

```python
import yfinance as yf
import matplotlib.pyplot as plt

symbols = ['AAPL', 'MSFT', 'GOOGL', 'AMZN']

data = yf.download(symbols, period='1y', progress=False)
close = data['Close']

for symbol in symbols:

    prices = close[symbol]
    growth = prices / prices.iloc[0] * 100

    plt.plot(growth.index, growth, label=symbol)
    print(f'{symbol:<6} {growth.iloc[-1]:6.1f}')

plt.axhline(100, color='gray', linestyle='--')

plt.title('Value of 100 USD invested one year ago')
plt.legend()
plt.grid(True)

plt.savefig('compare.png')
plt.show()
```

```
$ python compare.py
AAPL    126.8
MSFT     96.5
GOOGL    88.5
AMZN    111.1
```

```python
growth = prices / prices.iloc[0] * 100
```

This is the key line. We divide **every** price in the Series by the  
first price, and multiply by 100. pandas does it for all values at once.  
So the first value is always exactly 100. If the stock went up by 27 %,  
the last value is 127.

`plt.axhline(100, ...)` draws a horizontal dashed line at 100. Lines above  
it made money, lines below it lost money.

In our example, 100 dollars in Apple became 126.80 dollars, while 100  
dollars in Google became only 88.50 dollars.

**Try it:** Compare stock indexes of different countries: `^GSPC` (USA),  
`^GDAXI` (Germany), `^FTSE` (United Kingdom), and `^N225` (Japan).


## Step 14: What if I had invested?

"If I had bought Tesla in 2020, I would be rich now!" Let us check such  
claims with a function.

```python
import yfinance as yf


def what_if(symbol, amount, start):

    data = yf.Ticker(symbol).history(start=start)
    close = data['Close']

    buy_price = close.iloc[0]
    sell_price = close.iloc[-1]

    units = amount / buy_price
    value = units * sell_price

    print(f'{symbol}: bought {units:.3f} units at {buy_price:.2f}')
    print(f'Today they are worth {value:,.2f}')
    print(f'Profit: {value - amount:+,.2f}')
    print()


what_if('AAPL', 1000, '2020-01-01')
what_if('TSLA', 1000, '2020-01-01')
what_if('BTC-USD', 1000, '2020-01-01')
```

```
$ python what_if.py
AAPL: bought 13.847 units at 72.22
Today they are worth 4,877.96
Profit: +3,877.96

TSLA: bought 34.863 units at 28.68
Today they are worth 12,167.76
Profit: +11,167.76

BTC-USD: bought 0.139 units at 7200.17
Today they are worth 6,962.49
Profit: +5,962.49
```

- With only `start` and no `end`, we get all prices from the start date  
  until today.  
- `amount / buy_price` is the number of shares (or coins) we could buy.  
  We allow parts of a share, to keep it simple.  
- The value today is the number of units times today's price.

Wait, Apple cost only 72 dollars in January 2020? If you read old news,  
you will find that Apple cost about 300 dollars then. The reason is a  
**stock split** in August 2020: every share was split into four cheaper  
shares. yfinance adjusts the old prices to today's shares, so that the  
prices can be compared. The profit is correct. We will see splits in the  
next step.

Remember: this is a look backwards. Nobody knew in 2020 which stock would  
do well, and many stocks lost money. It is easy to pick winners  
afterwards.

**Try it:** Add a parameter `end` to the function, so that you can ask  
"what if I had bought in 2021 and sold in 2022?"


## Step 15: Dividends and stock splits

Some companies regularly pay their shareholders a part of their profit.  
This payment is called a **dividend**. The `dividends` attribute is a  
Series with all payments, in dollars per share:

```python
import yfinance as yf

coke = yf.Ticker('KO')
dividends = coke.dividends

print(dividends.tail(8))

paid_2025 = dividends[dividends.index.year == 2025]
print(f'Dividends paid in 2025: {paid_2025.sum():.2f} USD per share')
```

```
$ python dividends.py
Date
2025-03-14 09:30:00-04:00    0.51
2025-06-13 09:30:00-04:00    0.51
2025-09-15 09:30:00-04:00    0.51
2025-12-01 09:30:00-05:00    0.51
2026-03-13 09:30:00-04:00    0.53
2026-06-15 09:30:00-04:00    0.53
2026-09-15 09:30:00-04:00    0.53
2026-12-01 09:30:00-05:00    0.53
Name: Dividends, dtype: float64
Dividends paid in 2025: 2.04 USD per share
```

Coca-Cola pays a dividend four times a year.

```python
paid_2025 = dividends[dividends.index.year == 2025]
```

This line **filters** the Series. `dividends.index.year == 2025` checks  
for every row whether its year is 2025. Only the rows where the answer is  
`True` are kept. Then `sum()` adds them up.

### Stock splits

When the price of a share gets very high, a company may **split** it. In a  
2-for-1 split, every share becomes two shares, each worth half the price.  
Nobody gets richer or poorer, there are just more, cheaper pieces.

```python
import yfinance as yf

print(yf.Ticker('AAPL').splits)
```

```
Date
1987-06-16 09:30:00-04:00    2.0
2000-06-21 09:30:00-04:00    2.0
2005-02-28 09:30:00-05:00    2.0
2014-06-09 09:30:00-04:00    7.0
2020-08-31 09:30:00-04:00    4.0
Name: Stock Splits, dtype: float64
```

Apple split its shares five times. One share bought before 1987 became  
`2 * 2 * 2 * 7 * 4 = 224` shares today.

**Try it:** Which company of your choice pays the highest dividends?  
Compare a few, for example `KO`, `PEP`, `JNJ`, and `MCD`.


## Step 16: The best and worst days

How wild is a stock? Let us compute the change in percent for every day,  
and find the best and the worst day of the year.

```python
import yfinance as yf

data = yf.Ticker('TSLA').history(period='1y')

data['Change'] = data['Close'].pct_change() * 100

print(data[['Close', 'Change']].tail(5).round(2))

best = data['Change'].idxmax()
worst = data['Change'].idxmin()

print(f"Best day:  {best.date()}  {data.loc[best, 'Change']:+.2f} %")
print(f"Worst day: {worst.date()}  {data.loc[worst, 'Change']:+.2f} %")

up_days = (data['Change'] > 0).sum()
print(f'Days up: {up_days} out of {len(data)}')
```

```
$ python best_worst.py
                            Close  Change
Date
2026-12-03 00:00:00-05:00  424.76    0.04
2026-12-04 00:00:00-05:00  410.65   -3.32
2026-12-07 00:00:00-05:00  368.12  -10.36
2026-12-08 00:00:00-05:00  364.70   -0.93
2026-12-09 00:00:00-05:00  349.02   -4.30
Best day:  2026-11-23  +11.46 %
Worst day: 2026-07-23  -14.52 %
Days up: 122 out of 251
```

There are three new things here.

```python
data['Change'] = data['Close'].pct_change() * 100
```

`pct_change()` computes the change from the previous value for every row:  
`(today - yesterday) / yesterday`. We multiply by 100 to get percent.  
Assigning to `data['Change']` adds a **new column** to the table, just  
like adding a new key to a dictionary.

```python
data.loc[best, 'Change']
```

`loc` picks one value by its **labels**: the row label (a date) and the  
column name. Compare it with `iloc` from Step 6, which uses positions.

```python
up_days = (data['Change'] > 0).sum()
```

`data['Change'] > 0` gives a Series of `True` and `False` values. When  
we add them up, `True` counts as 1 and `False` as 0. So the sum is the  
number of days when the price went up.

Tesla moved more than 10 % in one day several times. That is a lot. Try  
the same program with Coca-Cola (`KO`), and you will see much calmer  
numbers.

**Try it:** Print all days when the price changed by more than 5 % up or  
down. Hint: `data[data['Change'].abs() > 5]`.


## Step 17: A portfolio tracker

A **portfolio** is the collection of all the stocks someone owns. We store  
our portfolio in a dictionary: the ticker is the key, the number of shares  
is the value. The program prints a table with the current value.

```python
import yfinance as yf

portfolio = {
    'AAPL': 10,
    'MSFT': 5,
    'KO': 20,
}

total = 0

print(f"{'Stock':<6} {'Shares':>6} {'Price':>10} {'Value':>12}")
print('-' * 37)

for symbol, shares in portfolio.items():

    price = yf.Ticker(symbol).fast_info['lastPrice']
    value = shares * price
    total += value

    print(f'{symbol:<6} {shares:>6} {price:>10.2f} {value:>12,.2f}')

print('-' * 37)
print(f"{'Total':<6} {total:>30,.2f}")
```

```
$ python portfolio.py
Stock  Shares      Price        Value
-------------------------------------
AAPL       10     352.27     3,522.70
MSFT        5     457.89     2,289.45
KO         20      96.08     1,921.70
-------------------------------------
Total                        7,733.85
```

- `portfolio.items()` gives us pairs of the key and the value.  
- `total += value` adds the value of each stock to the total.  
- `<` aligns text to the left, `>` to the right. Numbers are usually  
  aligned to the right, so the digits line up.  
- The header uses double quotes for the f-string, because there are  
  single quotes inside it.

**Try it:** Add the price you paid for each stock. Use a dictionary like  
`{'AAPL': (10, 150.0)}` with a tuple of shares and buying price. Then  
print the profit or loss for each stock and for the whole portfolio.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ModuleNotFoundError: No module named 'yfinance'` | yfinance not installed | `pip install yfinance` |
| An empty table and `No data found, symbol may be delisted` | Wrong ticker, or no trading in that time | Check the ticker on the Yahoo Finance website |
| `KeyError` when reading `info` | The company does not have that key | Use `info.get('key', default)` |
| `KeyError: 'close'` | Column names start with a capital letter | Write `'Close'` |
| `YFRateLimitError: Too Many Requests` | Too many downloads in a short time | Wait a few minutes; save data to CSV and reuse it |
| Minute data is empty for older dates | Yahoo keeps minute data only for a few days | Use a bigger interval, like `'1h'` or `'1d'` |
| The last day of the range is missing | `end` is not included | Use the day after as `end` |
| The saved chart is empty | `savefig` was called after `show` | Call `savefig` first |
| Old prices look too low | Prices are adjusted for splits and dividends | This is correct; it makes prices comparable |


## Summary

- A stock is identified by its **ticker symbol**, like `AAPL`.  
- `yf.Ticker(symbol)` represents one stock. `fast_info['lastPrice']` is  
  the current price, `info` is a dictionary about the company.  
- `history(period=...)` or `history(start=..., end=...)` downloads the  
  prices as a pandas **DataFrame**: a table with columns `Open`, `High`,  
  `Low`, `Close`, and `Volume`, and the dates as the index.  
- One column is a **Series**. It has `min`, `max`, `mean`, `idxmax`,  
  `pct_change`, and `rolling`.  
- `iloc` picks a value by its position, `loc` by its labels.  
- `yf.download` gets several stocks at once.  
- `to_csv` saves a table, `pd.read_csv` loads it again.  
- `plt.plot(data.index, data['Close'])` draws a price chart.


## Exercises

1. **Price check.** Write a program that asks the user for a ticker with  
   `input()` and prints the company name, the current price, and the  
   currency.  
2. **52 weeks.** For a stock of your choice, print the lowest and the  
   highest price of the last 52 weeks, and how far today's price is from  
   each of them, in percent.  
3. **Monthly report.** Using `interval='1mo'` and `period='1y'`, print a  
   table with each month and the change of the closing price in percent.  
   Draw it as a bar chart with `plt.bar`.  
4. **Currency converter.** Write a function `convert(amount, frm, to)`  
   that converts money between currencies, for example  
   `convert(100, 'EUR', 'USD')`. Hint: build the ticker with an f-string,  
   `f'{frm}{to}=X'`.  
5. **Crypto vs. gold.** Draw the growth of 100 dollars in Bitcoin  
   (`BTC-USD`) and in gold (`GC=F`) over the last 5 years in one chart.  
   Note that gold is not traded on weekends, so use `dropna()` to remove  
   the empty values.  
6. **Volume chart.** Draw two charts one below the other: the price on  
   top and the volume as bars below. Look up `plt.subplots(2, 1)`.
