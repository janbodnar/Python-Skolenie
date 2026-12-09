# Cryptocurrency data with the Binance API

In this lesson we learn how to get live cryptocurrency prices from Binance,  
one of the biggest cryptocurrency exchanges in the world. We go step by  
step. Each step has a small, complete program that you can run and change.  
We start with one simple request, then look at prices, statistics, the  
order book, and price history. At the end we build a few useful tools: a  
wallet value calculator, a price alert, and a chart.

**What you will learn**

- what an API is and how to call it from Python with `requests`  
- what JSON is and how to read it  
- what a trading pair like `BTCUSDT` means  
- how to get current prices and 24-hour statistics  
- how to read the order book and the latest trades  
- how to download price history (candlesticks) and draw a chart  
- how to handle errors  
- how to use the `python-binance` library and the test network

**What you should already know**

- variables, lists, and dictionaries, including lists of dictionaries  
- `for` and `while` loops  
- functions  
- `try` / `except`  
- f-strings, including formats like `{price:.2f}`

> **Important:** This lesson is about programming, not about investing.  
> Nothing here is financial advice. Cryptocurrency prices go up and down  
> very fast, and people lose real money. In this lesson we only **read**  
> data and never trade with real money. The prices in the examples are from  
> the day the lesson was written; you will get different numbers.


## Some words first

### What is a cryptocurrency exchange?

A **cryptocurrency** is digital money, like Bitcoin or Ether. An  
**exchange** is a market where people buy and sell it. Binance is one of  
the largest such markets. Millions of people trade there every day, and  
the prices change every second.

### Trading pairs

On an exchange, you always exchange one thing for another. So prices are  
given for **pairs**. Binance writes a pair as one word, a **symbol**:

| Symbol | Meaning |
|--------|---------|
| `BTCUSDT` | the price of 1 Bitcoin (BTC) in Tether (USDT) |
| `ETHUSDT` | the price of 1 Ether (ETH) in USDT |
| `ETHBTC` | the price of 1 Ether in Bitcoin |
| `BTCEUR` | the price of 1 Bitcoin in euros |

The first coin is the one we buy or sell, called the **base asset**. The  
second one is what we pay with, called the **quote asset**.

**USDT** (Tether) is a so-called **stablecoin**. Its value is kept close to  
one US dollar. On Binance, most coins are traded against USDT, so you can  
read "USDT" simply as "dollars".

### What is an API?

When you open the Binance website, you see prices in a nice design. But a  
program does not need the design, only the data. For this, Binance offers  
an **API** (Application Programming Interface): special web addresses that  
return pure data instead of web pages.

Our program sends a **request** to such an address, and Binance sends back  
a **response**. It is like visiting a web page, but the answer is meant  
for a program, not for a person.

Most of the Binance API is **public**: prices and market data are free and  
need no account and no password. Only things that touch your own money,  
like your balance or buying and selling, need a key. We work with public  
data until Step 15.

> **Note:** Binance is not available in every country. If the programs in  
> this lesson fail to connect, replace `https://api.binance.com` with  
> `https://data-api.binance.vision`. This address offers the same public  
> market data.

### Try it in the browser

Before we write any Python, open this address in your web browser:

```
https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT
```

You will see something like this:

```
{"symbol":"BTCUSDT","price":"50279.04000000"}
```

That is the current price of one Bitcoin. This text format is called  
**JSON** (JavaScript Object Notation). It looks almost exactly like a  
Python dictionary. Your program will do the same thing the browser just  
did.


## Installing the libraries

To send requests from Python, we use the `requests` library. We also need  
pandas and matplotlib for tables and charts later in the lesson.

```
$ pip install requests pandas matplotlib
```

At the end of the lesson we also use `python-binance`. You can install it  
now or later:

```
$ pip install python-binance
```

Check that `requests` works:

```python
import requests
print(requests.__version__)
```


## Step 1: The first request

Let us ask Binance what time it is. This is the simplest request there is.

```python
import requests

response = requests.get('https://api.binance.com/api/v3/time', timeout=10)

print(response.status_code)
print(response.text)
```

```
$ python first.py
200
{"serverTime":1796851133465}
```

Let us look at each line.

```python
response = requests.get('https://api.binance.com/api/v3/time', timeout=10)
```

`requests.get` sends a request to the address and waits for the answer.  
The answer is stored in `response`.

`timeout=10` means: if Binance does not answer within 10 seconds, give up  
and raise an error. Without a timeout, a program could wait forever when  
the network has problems. Always use it.

```python
print(response.status_code)
```

Every response has a **status code**, a number that says how it went.  
`200` means *OK*. You may know `404`, which means *Not Found*. Codes in  
the 400s mean that we made a mistake, codes in the 500s that the server  
has a problem.

```python
print(response.text)
```

`response.text` is the answer as a plain string.

### From JSON to a dictionary

A string is not very useful. We want a dictionary, so we can read the  
values. The `json` method converts it for us:

```python
import requests
from datetime import datetime

response = requests.get('https://api.binance.com/api/v3/time', timeout=10)
data = response.json()

print(data)
print(type(data))

milliseconds = data['serverTime']
server_time = datetime.fromtimestamp(milliseconds / 1000)

print(f'Binance server time: {server_time}')
```

```
$ python server_time.py
{'serverTime': 1796851133465}
<class 'dict'>
Binance server time: 2026-12-09 22:18:53.465000
```

The time is a big number: the count of **milliseconds** since 1 January  
1970. Computers often store time like this. It is called a **timestamp**.

`datetime.fromtimestamp` turns a timestamp into a readable date and time.  
It expects **seconds**, so we divide the milliseconds by 1000 first. Binance  
gives all times in milliseconds, so we will do this often.

**Try it:** Print only the time, without the date. Hint: a `datetime` can  
be formatted in an f-string: `f'{server_time:%H:%M:%S}'`.


## Step 2: The price of one coin

Now the question we all want to ask: how much is a Bitcoin?

```python
import requests

url = 'https://api.binance.com/api/v3/ticker/price'
params = {'symbol': 'BTCUSDT'}

response = requests.get(url, params=params, timeout=10)
data = response.json()

print(response.url)
print(data)

price = float(data['price'])
print(f'1 BTC = {price:,.2f} USDT')
```

```
$ python price.py
https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT
{'symbol': 'BTCUSDT', 'price': '50279.04000000'}
1 BTC = 50,279.04 USDT
```

```python
params = {'symbol': 'BTCUSDT'}
response = requests.get(url, params=params, timeout=10)
```

Many API addresses need extra information, called **parameters**. We put  
them in a dictionary and pass it as `params`. `requests` adds them to the  
address for us. Look at `response.url`: it is exactly the address we  
opened in the browser.

```python
price = float(data['price'])
```

Look carefully at the dictionary: the price is `'50279.04000000'`, in  
quotes. It is a **string**, not a number! Binance sends prices as strings,  
so that no precision is lost. Before we can calculate with a price, we  
must convert it with `float()`.

`:,.2f` prints the number with a comma between thousands and two decimal  
places.

**Try it:** Get the price of Ether (`ETHUSDT`) and of Bitcoin in euros  
(`BTCEUR`).


## Step 3: A function for prices

We will need prices again and again. Instead of copying the same lines,  
we write a function.

```python
import requests

BASE_URL = 'https://api.binance.com'


def get_price(symbol):

    url = f'{BASE_URL}/api/v3/ticker/price'
    response = requests.get(url, params={'symbol': symbol}, timeout=10)
    data = response.json()

    return float(data['price'])


coins = ['BTC', 'ETH', 'BNB', 'SOL', 'XRP', 'DOGE']

for coin in coins:
    price = get_price(coin + 'USDT')
    print(f'{coin:<5} {price:>12,.4f} USDT')
```

```
$ python prices.py
BTC    50,279.0400 USDT
ETH     1,510.6800 USDT
BNB       456.7800 USDT
SOL        62.0800 USDT
XRP         0.8158 USDT
DOGE        0.0491 USDT
```

- `BASE_URL` is written in capital letters. This is a Python custom for  
  values that never change (**constants**). If you need the other address  
  from the note at the beginning, you change it in one place only.  
- `coin + 'USDT'` builds the symbol: `'BTC'` becomes `'BTCUSDT'`.  
- `{coin:<5}` aligns the name to the left in 5 characters, and  
  `{price:>12,.4f}` aligns the price to the right in 12 characters, with  
  4 decimal places. Some coins cost less than one cent, so two decimal  
  places are not enough.

**Try it:** Add `ADA`, `LTC`, and `TRX` to the list.


## Step 4: All prices at once

When we call the same address **without** the `symbol` parameter, we get  
the prices of all trading pairs on Binance. The answer is a **list of  
dictionaries**.

```python
import requests

url = 'https://api.binance.com/api/v3/ticker/price'
prices = requests.get(url, timeout=10).json()

print(f'Number of trading pairs: {len(prices)}')
print(prices[0])

usdt_pairs = []

for item in prices:
    if item['symbol'].endswith('USDT'):
        usdt_pairs.append(item)

print(f'Pairs with USDT: {len(usdt_pairs)}')

for item in usdt_pairs[:5]:
    print(item['symbol'], item['price'])
```

```
$ python all_prices.py
Number of trading pairs: 3769
{'symbol': 'ETHBTC', 'price': '0.03005000'}
Pairs with USDT: 797
BTCUSDT 50279.03000000
ETHUSDT 1510.69000000
BNBUSDT 456.78000000
BCCUSDT 0.00000000
NEOUSDT 1.39700000
```

- `requests.get(url, timeout=10).json()` does two things in one line: it  
  sends the request and converts the answer. This is called **method  
  chaining**.  
- `prices` is a list with thousands of small dictionaries. Each one has a  
  `symbol` and a `price`.  
- `endswith('USDT')` is a string method. It is `True` when the text ends  
  with `USDT`. We keep only those pairs.  
- `usdt_pairs[:5]` is a slice: the first five items.

Notice `BCCUSDT` with a price of zero. Some old pairs are no longer  
traded, but they are still in the list.

**Try it:** Count how many pairs end with `EUR`. Then print all pairs  
that **start** with `BTC` (`startswith`).


## Step 5: When something goes wrong

What happens when we ask for a symbol that does not exist?

```python
import requests

url = 'https://api.binance.com/api/v3/ticker/price'
response = requests.get(url, params={'symbol': 'BITCOIN'}, timeout=10)

print(response.status_code)
print(response.json())
```

```
$ python wrong.py
400
{'code': -1121, 'msg': 'Invalid symbol.'}
```

The status code is `400` (*Bad Request*), and the answer is not a price  
but an error message. Our `get_price` function from Step 3 would crash  
here with a `KeyError`, because there is no `'price'` key.

There is a second kind of problem: no internet connection, or Binance  
does not answer. Then `requests.get` itself raises an exception.

A careful function handles both cases:

```python
import requests

BASE_URL = 'https://api.binance.com'


def get_price(symbol):

    url = f'{BASE_URL}/api/v3/ticker/price'

    try:
        response = requests.get(url, params={'symbol': symbol}, timeout=10)
    except requests.exceptions.RequestException:
        print('Cannot connect to Binance. Check your internet connection.')
        return None

    data = response.json()

    if response.status_code != 200:
        print(f"Error for {symbol}: {data['msg']}")
        return None

    return float(data['price'])


for symbol in ['BTCUSDT', 'BITCOIN', 'ETHUSDT']:

    price = get_price(symbol)

    if price is not None:
        print(f'{symbol}: {price:,.2f}')
```

```
$ python safe_price.py
BTCUSDT: 50,279.05
Error for BITCOIN: Invalid symbol.
ETHUSDT: 1,510.71
```

- `requests.exceptions.RequestException` catches all network problems:  
  no connection, a timeout, and so on.  
- When the status code is not `200`, we print the message from Binance.  
  The f-string uses double quotes, because there are single quotes inside.  
- In both cases the function returns `None`, a special value meaning  
  *nothing*. The caller checks for it with `is not None`.

Now one wrong symbol does not stop the whole program.

### Do not ask too often

Binance limits how many requests one computer may send per minute. If a  
program sends too many, Binance answers with status code `429` (*Too Many  
Requests*) and may block it for a while. For learning, this is no  
problem, just do not put requests into a fast loop without a pause. We  
will see how to pause in Step 13.

**Try it:** Turn off your Wi-Fi and run the program. What happens?


## Step 6: 24-hour statistics

The `ticker/24hr` address gives us much more than the price: how the  
price changed in the last 24 hours, the highest and lowest price, and how  
much was traded.

```python
import requests

url = 'https://api.binance.com/api/v3/ticker/24hr'
data = requests.get(url, params={'symbol': 'ETHUSDT'}, timeout=10).json()

last = float(data['lastPrice'])
change = float(data['priceChangePercent'])
high = float(data['highPrice'])
low = float(data['lowPrice'])
volume = float(data['volume'])
quote_volume = float(data['quoteVolume'])

print('ETH in the last 24 hours')
print(f'Price now:  {last:,.2f} USDT')
print(f'Change:     {change:+.2f} %')
print(f'Highest:    {high:,.2f}')
print(f'Lowest:     {low:,.2f}')
print(f'Traded:     {volume:,.0f} ETH')
print(f'Traded:     {quote_volume:,.0f} USDT')
```

```
$ python stats.py
ETH in the last 24 hours
Price now:  1,510.74 USDT
Change:     +5.34 %
Highest:    1,541.74
Lowest:     1,402.65
Traded:     524,375 ETH
Traded:     772,849,419 USDT
```

- `priceChangePercent` is the change against the price 24 hours ago.  
  `:+.2f` always shows the sign, so we see `+5.34` or `-2.10`.  
- `volume` is how many ETH were traded. `quoteVolume` is the same amount  
  in USDT. Here, ETH worth about 773 million dollars changed hands in one  
  day.

To see all the keys of the answer, print `data`. There are about 20 of  
them.

**Try it:** Write a function `show_stats(symbol)` with the code above and  
call it for three different coins. Use the symbol in the first line of  
the output instead of the fixed text `ETH`.


## Step 7: Top gainers and losers

Which coins went up the most today, and which fell the most? When we call  
`ticker/24hr` without a symbol, we get the statistics of all pairs. Then we  
sort them.

```python
import requests

url = 'https://api.binance.com/api/v3/ticker/24hr'
tickers = requests.get(url, timeout=10).json()

active = []

for t in tickers:
    if t['symbol'].endswith('USDT') and float(t['quoteVolume']) > 10_000_000:
        active.append(t)


def change_of(ticker):
    return float(ticker['priceChangePercent'])


active.sort(key=change_of, reverse=True)

print(f'Active USDT pairs: {len(active)}')

print('\nTop 5 gainers')
for t in active[:5]:
    print(f"{t['symbol']:<12} {change_of(t):+7.2f} %")

print('\nTop 5 losers')
for t in active[-5:]:
    print(f"{t['symbol']:<12} {change_of(t):+7.2f} %")
```

```
$ python movers.py
Active USDT pairs: 42

Top 5 gainers
IOTXUSDT     +139.71 %
ALLOUSDT      +54.63 %
EDENUSDT      +30.75 %
SOXLBUSDT     +12.25 %
MUBUSDT       +11.49 %

Top 5 losers
ALGOUSDT       -3.26 %
PEPEUSDT       -3.45 %
NEARUSDT       -7.23 %
ENAUSDT       -10.68 %
STRKUSDT      -11.67 %
```

Let us go through it.

```python
if t['symbol'].endswith('USDT') and float(t['quoteVolume']) > 10_000_000:
```

We keep only USDT pairs where more than 10 million dollars were traded in  
24 hours. Small coins with almost no trading can jump by hundreds of  
percent, and that would not be very interesting. The underscores in  
`10_000_000` are allowed in Python numbers, to make them easier to read.

```python
def change_of(ticker):
    return float(ticker['priceChangePercent'])

active.sort(key=change_of, reverse=True)
```

Python cannot sort dictionaries by itself: which one is "bigger"? We must  
tell it what to compare. The `key` parameter takes a **function**. Python  
calls this function for every item and sorts by the returned value. Our  
function returns the change in percent. `reverse=True` puts the biggest  
numbers first.

Note that we write `key=change_of` without parentheses. We do not call  
the function, we give it to `sort`, and `sort` calls it.

- `active[:5]` are the first five items: the biggest gainers.  
- `active[-5:]` are the last five items: the biggest losers.

**Try it:** Sort the pairs by `quoteVolume` instead, to find the five most  
traded coins of the day.


## Step 8: The order book

How is the price made? On an exchange, people place **orders**:

- **buyers** say "I will buy 0.5 BTC if the price is 50,000 or less"  
- **sellers** say "I will sell 0.2 BTC if the price is 50,010 or more"

All the waiting orders together form the **order book**. Buy orders are  
called **bids**, sell orders are called **asks**. A trade happens when a  
buyer and a seller agree on a price.

```python
import requests

url = 'https://api.binance.com/api/v3/depth'
params = {'symbol': 'BTCUSDT', 'limit': 5}

book = requests.get(url, params=params, timeout=10).json()

print('Sellers (asks):')
for price, amount in reversed(book['asks']):
    print(f'  {float(price):>10,.2f}  {float(amount):10.5f} BTC')

print('Buyers (bids):')
for price, amount in book['bids']:
    print(f'  {float(price):>10,.2f}  {float(amount):10.5f} BTC')

best_ask = float(book['asks'][0][0])
best_bid = float(book['bids'][0][0])

print(f'Spread: {best_ask - best_bid:.2f} USDT')
```

```
$ python order_book.py
Sellers (asks):
   50,279.04     0.14708 BTC
   50,279.03     0.00022 BTC
   50,275.61     0.00020 BTC
   50,275.32     0.00022 BTC
   50,275.31     0.30153 BTC
Buyers (bids):
   50,275.30     3.07969 BTC
   50,274.48     0.00022 BTC
   50,274.47     0.19291 BTC
   50,274.46     0.64552 BTC
   50,274.23     0.00011 BTC
Spread: 0.01 USDT
```

- `limit=5` asks for the 5 best orders on each side.  
- `book` is a dictionary with two lists, `'bids'` and `'asks'`. Each item  
  is a small list `[price, amount]`, for example  
  `['50275.30000000', '3.07969000']`.  
- `for price, amount in ...` unpacks each small list into two variables.  
- The best ask is the cheapest seller, and it is the first in its list.  
  We print the asks in `reversed` order, so the cheapest seller is right  
  above the buyers. This is how exchanges show the order book.  
- `book['asks'][0][0]` means: the first item of the asks, and in it the  
  first value, the price.

The difference between the cheapest seller and the highest buyer is  
called the **spread**. For Bitcoin, it is usually just one cent, because  
so many people trade it.

**Try it:** Ask for 100 orders on each side and compute the total amount  
of BTC that buyers want to buy. Do buyers or sellers want more?


## Step 9: The latest trades

The order book shows what people **want** to do. The list of trades shows  
what really **happened**.

```python
import requests
from datetime import datetime

url = 'https://api.binance.com/api/v3/trades'
params = {'symbol': 'BTCUSDT', 'limit': 10}

trades = requests.get(url, params=params, timeout=10).json()

for trade in trades:

    time = datetime.fromtimestamp(trade['time'] / 1000)
    price = float(trade['price'])
    amount = float(trade['qty'])

    if trade['isBuyerMaker']:
        side = 'sell'
    else:
        side = 'buy'

    print(f'{time:%H:%M:%S}  {side:<4}  {amount:.5f} BTC at {price:,.2f}')
```

```
$ python trades.py
22:19:14  buy   0.00011 BTC at 50,272.02
22:19:14  buy   0.00020 BTC at 50,272.31
22:19:14  buy   0.00020 BTC at 50,275.31
22:19:14  buy   0.00011 BTC at 50,276.69
22:19:14  buy   0.00011 BTC at 50,276.69
22:19:14  buy   0.00011 BTC at 50,275.31
22:19:14  buy   0.00011 BTC at 50,275.31
22:19:14  buy   0.00011 BTC at 50,275.31
22:19:14  buy   0.00258 BTC at 50,275.31
22:19:15  sell  0.00026 BTC at 50,275.30
```

- `trades` is a list of dictionaries, the oldest trade first.  
- `{time:%H:%M:%S}` prints only hours, minutes, and seconds.  
- `isBuyerMaker` is `True` when the buyer's order was waiting in the order  
  book and a seller came and sold to it. We call this a *sell*. When it is  
  `False`, a buyer came and bought from a waiting seller: a *buy*.

Look at the times: ten trades in about one second. Most of them are very  
small, a few dollars each.

**Try it:** Ask for the last 500 trades. Count the buys and the sells, and  
add up the amount of BTC for each side.


## Step 10: Candlesticks

To see how the price changed over a longer time, we use **candlesticks**  
(Binance calls them *klines*). One candlestick sums up a period of time,  
for example one day, with four prices:

| Name | Meaning |
|------|---------|
| **Open** | the price at the start of the period |
| **High** | the highest price in the period |
| **Low** | the lowest price in the period |
| **Close** | the price at the end of the period |

They are called candlesticks because they are drawn as a small box (the  
candle) with a thin line (the wick) above and below it.

Let us look at the raw data first:

```python
import requests

url = 'https://api.binance.com/api/v3/klines'
params = {'symbol': 'BTCUSDT', 'interval': '1d', 'limit': 3}

candles = requests.get(url, params=params, timeout=10).json()

for candle in candles:
    print(candle)
```

```
$ python candles_raw.py
[1796601600000, '46428.48000000', '48766.96000000', '45867.57000000',
'47428.06000000', '47593.23317000', 1796687999999, '2260444858.97611300',
5505288, '21488.07291000', '1020577159.59851260', '0']
...
```

(We split the long line, so that it fits on the page.)

This time each candle is not a dictionary but a **list** of 12 values,  
without any names. We have to know what each position means. The  
important ones are:

| Index | Meaning |
|-------|---------|
| `0` | the open time, a timestamp in milliseconds |
| `1` | open price |
| `2` | high price |
| `3` | low price |
| `4` | close price |
| `5` | volume (the amount of BTC traded) |

The parameters of the request:

- `interval` is the length of one candle. Common values are `'1m'` (one  
  minute), `'5m'`, `'15m'`, `'1h'`, `'4h'`, `'1d'` (one day), `'1w'`,  
  and `'1M'` (one month).  
- `limit` is the number of candles, at most 1000. We get the newest ones.

### A readable table

Now we pick the values we need and print a nice table of the last week:

```python
import requests
from datetime import datetime, timezone

url = 'https://api.binance.com/api/v3/klines'
params = {'symbol': 'BTCUSDT', 'interval': '1d', 'limit': 7}

candles = requests.get(url, params=params, timeout=10).json()

print(f"{'Date':<10} {'Open':>10} {'High':>10} {'Low':>10} {'Close':>10}")

for candle in candles:

    seconds = candle[0] / 1000
    day = datetime.fromtimestamp(seconds, timezone.utc).date()

    open_price = float(candle[1])
    high = float(candle[2])
    low = float(candle[3])
    close = float(candle[4])

    print(f'{day} {open_price:10.2f} {high:10.2f} {low:10.2f} {close:10.2f}')
```

```
$ python week.py
Date             Open       High        Low      Close
2026-12-03   58934.83   59639.82   50855.00   52853.16
2026-12-04   52853.16   53637.54   42000.00   45500.00
2026-12-05   45500.00   45937.50   40832.87   43078.71
2026-12-06   43077.93   47314.31   42938.99   46428.74
2026-12-07   46428.48   48766.96   45867.57   47428.06
2026-12-08   47427.88   48168.00   46191.05   47328.08
2026-12-09   47328.09   51100.24   46830.64   50270.10
```

On Binance, a day starts at midnight **UTC** (London winter time). We  
pass `timezone.utc` to `fromtimestamp`, so that the date is the same as on  
Binance, wherever you live.

The last candle is today. It is not finished yet, so its close is simply  
the current price.

Look at 4 December: Bitcoin opened at 52,853 and fell as low as 42,000  
during the day. That is a drop of more than 20 % in a few hours. Crypto  
can be wild.

**Try it:** Print hourly candles (`'1h'`) for the last 24 hours. Show the  
time instead of the date.


## Step 11: Candlesticks in a table and a file

For more serious work, we put the candles into a pandas **DataFrame**. A  
DataFrame is a table: it has named columns and labeled rows, like a  
spreadsheet in Python.

```python
import requests
import pandas as pd

url = 'https://api.binance.com/api/v3/klines'
params = {'symbol': 'BTCUSDT', 'interval': '1d', 'limit': 365}

candles = requests.get(url, params=params, timeout=10).json()

rows = []

for candle in candles:
    rows.append({
        'Date': pd.to_datetime(candle[0], unit='ms'),
        'Open': float(candle[1]),
        'High': float(candle[2]),
        'Low': float(candle[3]),
        'Close': float(candle[4]),
        'Volume': float(candle[5]),
    })

data = pd.DataFrame(rows)
data = data.set_index('Date')

print(data.tail())
print(data.shape)

data.to_csv('btc_daily.csv')
```

```
$ python to_table.py
                Open      High       Low     Close        Volume
Date
2026-12-05  45500.00  45937.50  40832.87  43078.71  130651.80642
2026-12-06  43077.93  47314.31  42938.99  46428.74   44661.41339
2026-12-07  46428.48  48766.96  45867.57  47428.06   47593.23317
2026-12-08  47427.88  48168.00  46191.05  47328.08   25943.58618
2026-12-09  47328.09  51100.24  46830.64  50265.29   38069.50996
(365, 5)
```

Step by step:

1. We download the daily candles of the last 365 days.  
2. For every candle we make a dictionary with nice names, and add it to  
   the list `rows`. Now we have a list of dictionaries, one per day.  
3. `pd.to_datetime(candle[0], unit='ms')` turns the timestamp into a date.  
   `unit='ms'` tells pandas that the number is in milliseconds.  
4. `pd.DataFrame(rows)` makes a table from the list. The keys of the  
   dictionaries become the column names.  
5. `set_index('Date')` makes the date the label of each row.  
6. `data.tail()` shows the last five rows, and `data.shape` the number of  
   rows and columns.  
7. `to_csv` saves the table to a **CSV** file. You can open it in Excel or  
   LibreOffice.

Saving the data to a file is a good habit. Now we can work with it without  
asking Binance again and again.

**Try it:** Change the program to download Ether (`ETHUSDT`) with weekly  
candles (`'1w'`), and save it to `eth_weekly.csv`.


## Step 12: Draw a price chart

Let us load the file from the last step and draw it with matplotlib.

```python
import pandas as pd
import matplotlib.pyplot as plt

data = pd.read_csv('btc_daily.csv', index_col='Date', parse_dates=True)
close = data['Close']

print(f'Lowest:  {close.min():,.2f} on {close.idxmin().date()}')
print(f'Highest: {close.max():,.2f} on {close.idxmax().date()}')

average = close.rolling(30).mean()

plt.plot(close.index, close, label='Close')
plt.plot(average.index, average, label='30-day average')

plt.title('Bitcoin price in USDT')
plt.ylabel('USDT')
plt.legend()
plt.grid(True)

plt.savefig('btc.png')
plt.show()
```

```
$ python chart.py
Lowest:  43,078.71 on 2026-12-05
Highest: 96,951.78 on 2026-01-14
```

- `pd.read_csv` loads the table. `index_col='Date'` makes the `Date`  
  column the row labels again, and `parse_dates=True` turns the text in  
  it back into real dates.  
- `data['Close']` takes one column out of the table. One column is called  
  a **Series**.  
- `min()` and `max()` give the lowest and highest value. `idxmin()` and  
  `idxmax()` give the **label** of that value: the date.  
- `close.rolling(30).mean()` is the **moving average**: for every day, the  
  average of the last 30 closing prices. It is a smooth line that shows  
  the general direction, without the daily jumps. The first 29 days have  
  no average yet, so the orange line starts a bit later.  
- `plt.plot(x, y, label=...)` draws a line. `plt.legend()` shows the  
  labels in a little box.  
- `savefig` saves the chart as an image, and `show` opens it in a window.  
  Always call `savefig` first: after the window is closed, the chart is  
  gone.

**Try it:** Add a second moving average with 90 days. When the short  
average crosses the long one, traders say the trend has changed. Can you  
see such crossings in your chart?


## Step 13: How much is my wallet worth?

Imagine you own a few different coins. How much are they worth together,  
in dollars and in euros?

```python
import requests

BASE_URL = 'https://api.binance.com'


def get_price(symbol):

    url = f'{BASE_URL}/api/v3/ticker/price'
    response = requests.get(url, params={'symbol': symbol}, timeout=10)

    return float(response.json()['price'])


wallet = {
    'BTC': 0.05,
    'ETH': 1.2,
    'SOL': 15,
    'USDT': 250,
}

total = 0

for coin, amount in wallet.items():

    if coin == 'USDT':
        value = amount
    else:
        value = amount * get_price(coin + 'USDT')

    total += value
    print(f'{coin:<5} {amount:>10} {value:>12,.2f} USDT')

eur_price = get_price('EURUSDT')

print(f'Total: {total:,.2f} USDT')
print(f'Total: {total / eur_price:,.2f} EUR')
```

```
$ python wallet.py
BTC         0.05     2,512.21 USDT
ETH          1.2     1,812.20 USDT
SOL           15       930.75 USDT
USDT         250       250.00 USDT
Total: 5,505.16 USDT
Total: 5,055.25 EUR
```

- The wallet is a dictionary: the coin is the key, the amount we own is  
  the value.  
- For each coin we ask for its price in USDT and multiply it by the  
  amount.  
- There is no pair `USDTUSDT`, so USDT needs special care: its value is  
  just the amount.  
- `EURUSDT` is the price of one euro in USDT, about 1.09. To convert  
  dollars to euros, we **divide** by it.

**Try it:** Print the share of each coin in the wallet in percent. Hint:  
first compute all the values and the total, then go through the values  
again and divide each one by the total.


## Step 14: A price alert

Let us write a program that watches the price and tells us when it goes  
above a limit that we choose. It asks Binance for the price every  
10 seconds.

```python
import time
import requests

BASE_URL = 'https://api.binance.com'


def get_price(symbol):

    url = f'{BASE_URL}/api/v3/ticker/price'
    response = requests.get(url, params={'symbol': symbol}, timeout=10)

    return float(response.json()['price'])


symbol = 'BTCUSDT'
limit = float(input(f'Alert me when {symbol} is above: '))

while True:

    price = get_price(symbol)
    now = time.strftime('%H:%M:%S')

    print(f'{now}  {price:,.2f}')

    if price > limit:
        print(f'ALERT! {symbol} is above {limit:,.2f}!')
        break

    time.sleep(10)
```

```
$ python alert.py
Alert me when BTCUSDT is above: 50250
22:19:34  50,246.27
22:19:44  50,248.48
22:19:54  50,253.10
ALERT! BTCUSDT is above 50,250.00!
```

- `input` reads the limit from the user. It returns a string, so we  
  convert it with `float`.  
- `while True` repeats forever. The loop ends only with `break`, when the  
  price is above the limit.  
- `time.strftime('%H:%M:%S')` gives the current time as text.  
- `time.sleep(10)` pauses the program for 10 seconds. This is very  
  important: without it, the program would send hundreds of requests per  
  second, and Binance would block it.

To stop the program before the alert, press **Ctrl+C**.

Choose a limit just a little above the current price, so you do not have  
to wait long.

**Try it:** Add a second limit for when the price falls **below** a  
value. The program should stop on whichever happens first.


## Step 15: The python-binance library

So far we built every request ourselves with `requests`. This is the best  
way to understand how an API works. But there is also a library that does  
this work for us: **python-binance**.

```
$ pip install python-binance
```

```python
from binance.client import Client

client = Client()

ticker = client.get_symbol_ticker(symbol='BTCUSDT')
print(ticker)

stats = client.get_ticker(symbol='ETHUSDT')
print(f"ETH change: {stats['priceChangePercent']} %")

book = client.get_order_book(symbol='BTCUSDT', limit=5)
print(f"Best bid: {book['bids'][0]}")
print(f"Best ask: {book['asks'][0]}")

candles = client.get_klines(
    symbol='BTCUSDT',
    interval=Client.KLINE_INTERVAL_1HOUR,
    limit=3,
)

for candle in candles:
    print(candle[0], candle[4])
```

```
$ python library.py
{'symbol': 'BTCUSDT', 'price': '50236.30000000'}
ETH change: 5.244 %
Best bid: ['50236.29000000', '0.71325000']
Best ask: ['50236.30000000', '1.83614000']
1796842800000 49916.86000000
1796846400000 50153.78000000
1796850000000 50236.30000000
```

- `Client()` without any arguments is enough for public data.  
- Every API address has its own method: `get_symbol_ticker` for the  
  price, `get_ticker` for the 24-hour statistics, `get_order_book` for the  
  order book, and `get_klines` for candlesticks.  
- The answers are the same dictionaries and lists that we saw before. The  
  prices are still strings. For each candle we print the open time and the  
  close price.  
- `Client.KLINE_INTERVAL_1HOUR` is a constant with the value `'1h'`. Using  
  the constant protects us from typing mistakes.

When something goes wrong, the library raises a `BinanceAPIException`:

```python
from binance.client import Client
from binance.exceptions import BinanceAPIException

client = Client()

try:
    client.get_symbol_ticker(symbol='BITCOIN')
except BinanceAPIException as e:
    print(f'Binance says: {e.message}')
```

```
Binance says: Invalid symbol.
```

### More than 1000 candles

`get_klines` returns at most 1000 candles, just like the API. The method  
`get_historical_klines` downloads as many as we need, piece by piece:

```python
from binance.client import Client

client = Client()

candles = client.get_historical_klines(
    'BTCUSDT',
    Client.KLINE_INTERVAL_1DAY,
    '1 Jan 2024',
    '1 Jan 2025',
)

print(len(candles))
```

```
367
```

The start and end can be given as text, like `'1 Jan 2024'`.

**Try it:** Download the hourly candles of Bitcoin for the whole of  
January 2025. How many are there? Is it what you expected?


## Step 16: Your account on the test network

Everything until now was public data. To see your **balance** or to  
**trade**, you need an account and an **API key**.

We will **not** use a real account. Binance has a **test network**  
(testnet): a copy of the exchange with fake money. It works exactly like  
the real one, but nothing you do there costs anything. This is the right  
place to learn.

### Getting test keys

1. Go to `https://testnet.binance.vision`.  
2. Log in with your GitHub account.  
3. Click **Generate HMAC_SHA256 Key**, type any description, and confirm.  
4. You will see two long strings: the **API Key** and the **Secret Key**.  
   Copy both. The secret is shown only once.

An API key works like a username and the secret key like a password.  
Never put them directly into your program, and never share them. If you  
upload such a program to the internet, anyone could use your keys.

### Keeping the keys outside the program

We store the keys in **environment variables**. These are values that the  
operating system keeps for your terminal, outside of any file. Run these  
commands in the terminal before you start Python:

```
$ export BINANCE_API_KEY='paste your API key here'
$ export BINANCE_API_SECRET='paste your secret key here'
```

On Windows, in PowerShell, use this instead:

```
> $env:BINANCE_API_KEY = 'paste your API key here'
> $env:BINANCE_API_SECRET = 'paste your secret key here'
```

The variables are lost when you close the terminal, and you have to set  
them again.

### Reading the balance

```python
import os
from binance.client import Client

api_key = os.environ['BINANCE_API_KEY']
api_secret = os.environ['BINANCE_API_SECRET']

client = Client(api_key, api_secret, testnet=True)

account = client.get_account()

for balance in account['balances']:

    free = float(balance['free'])

    if free > 0:
        print(f"{balance['asset']:<6} {free:>15,.4f}")
```

```
$ python balance.py
ETH            1.0000
BTC            1.0000
LTC            5.0000
BNB            1.0000
USDT      10,000.0000
...
```

Your list will be different: the test network gives every new account  
some fake coins.

- `os.environ` is a dictionary with the environment variables. This is  
  how the program gets the keys without having them in the code.  
- `testnet=True` is the most important part. It sends all requests to the  
  test network, not to the real exchange.  
- `get_account()` returns a dictionary. Its key `'balances'` is a list of  
  all coins, each with a `'free'` amount (you can use it) and a  
  `'locked'` amount (it is waiting in an order).  
- Most coins have a balance of zero, so we print only those above zero.

### A test trade

Now let us buy a little Bitcoin with fake money:

```python
import os
from binance.client import Client

api_key = os.environ['BINANCE_API_KEY']
api_secret = os.environ['BINANCE_API_SECRET']

client = Client(api_key, api_secret, testnet=True)

order = client.order_market_buy(symbol='BTCUSDT', quantity=0.001)

print(f"Status: {order['status']}")
print(f"Bought: {order['executedQty']} BTC")
print(f"Paid:   {order['cummulativeQuoteQty']} USDT")

balance = client.get_asset_balance(asset='BTC')
print(f"BTC balance now: {balance['free']}")
```

```
$ python buy.py
Status: FILLED
Bought: 0.00100000 BTC
Paid:   50.24561000 USDT
BTC balance now: 1.00100000
```

- `order_market_buy` places a **market order**: buy right now, at the  
  best price that sellers offer. `quantity=0.001` is the amount of BTC.  
- `'status'` is `FILLED` when the whole order was done.  
- `'cummulativeQuoteQty'` is how much we paid in USDT. Yes, Binance  
  really spells it with two *m*'s.  
- `get_asset_balance` returns the balance of one coin.

The prices on the test network can be quite different from the real  
ones, because only a few people trade there.

> **Watch out:** Without `testnet=True`, the same program would spend  
> **real money** on a real account. Always check this line. In this  
> course, we only ever use the test network.

**Try it:** Sell the Bitcoin you just bought with  
`client.order_market_sell(symbol='BTCUSDT', quantity=0.001)`. Print your  
USDT balance before and after.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ModuleNotFoundError: No module named 'requests'` | Library not installed | `pip install requests` |
| `ModuleNotFoundError: No module named 'binance'` | python-binance not installed | `pip install python-binance` |
| `{'code': -1121, 'msg': 'Invalid symbol.'}` | The symbol does not exist | Use capital letters and no dash: `BTCUSDT`, not `btc-usdt` |
| `TypeError: can't multiply sequence by non-int of type 'float'` | The price is a string | Convert it with `float()` first |
| `KeyError: 'price'` | The answer is an error message, not a price | Check `response.status_code` first |
| `ConnectionError` or status `451` | No internet, or Binance is not available in your country | Check the connection; try `https://data-api.binance.vision` |
| Status `429` | Too many requests | Add `time.sleep()` in loops; wait a few minutes |
| `ValueError: year ... is out of range`, or all dates in 1970 | Timestamps are in milliseconds | Divide by 1000, or use `unit='ms'` in pandas |
| `KeyError: 'BINANCE_API_KEY'` | The environment variable is not set | Run the `export` command in the same terminal |
| `APIError(code=-2014)` or `APIError(code=-2015)` | A wrong key, or a real Binance key used on the testnet | Create keys on `testnet.binance.vision` |


## Summary

- An **API** gives data to programs. Binance's public market data needs  
  no account.  
- `requests.get(url, params=..., timeout=10)` sends a request.  
  `response.status_code` tells if it worked, `response.json()` gives the  
  data as Python dictionaries and lists.  
- A **symbol** like `BTCUSDT` is a trading pair: the price of one BTC in  
  USDT.  
- Prices come as **strings**. Convert them with `float()`.  
- Times come as **timestamps** in milliseconds. Divide by 1000 for  
  `datetime.fromtimestamp`.  
- `ticker/price` gives prices, `ticker/24hr` statistics, `depth` the  
  order book, `trades` the latest trades, and `klines` candlesticks.  
- Use `try` / `except` and check the status code, so one error does not  
  stop the program.  
- Use `time.sleep()` in loops, so you do not send too many requests.  
- `python-binance` wraps the API in easy methods. With `testnet=True` you  
  can practice trading with fake money.  
- Keep API keys out of your code, in environment variables.


## Exercises

1. **Price board.** Ask the user for coin names separated by commas  
   (for example `btc, eth, sol`), and print the price and the 24-hour  
   change of each. Hint: `split(',')`, `strip()`, and `upper()`.  
2. **Converter.** Write a function `convert(amount, frm, to)` that  
   converts between two coins through USDT, for example  
   `convert(2, 'ETH', 'BTC')` tells how many BTC you get for 2 ETH.  
3. **Biggest jump.** Download the daily candles of the last year and find  
   the day with the biggest difference between High and Low, in percent  
   of the Open price.  
4. **Green and red days.** A day is *green* when the close is above the  
   open, and *red* otherwise. Count the green and red days of the last  
   100 days for three different coins.  
5. **Price recorder.** Every 30 seconds, for 10 minutes, save the time and  
   the price of BTC to a CSV file. Then draw a chart from the file.  
6. **Candlestick chart.** Draw a real candlestick chart of the last  
   30 days with matplotlib. For each day draw a thin vertical line from  
   Low to High with `plt.vlines`, and a thick bar from Open to Close with  
   `plt.bar`. Color it green or red.
