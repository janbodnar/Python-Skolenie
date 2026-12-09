# Interactive apps and dashboards with Panel

In the Flask lesson, we built web applications with routes, HTML templates,  
and forms. For many tasks, especially working with data, that is a lot of  
work: to show a slider that changes a chart, we would need HTML, JavaScript,  
and an API. **Panel** lets us build such interactive web applications  
**entirely in Python**. We write no HTML and no JavaScript. We go step by  
step. Each step has a small, complete program that you can run and change.

**What you will learn**

- how to run a Panel application in the browser  
- how to show text, HTML, data, and pictures with **panes**  
- how to arrange things with **layouts**: rows, columns, tabs, cards  
- how to take input with **widgets**: sliders, text fields, buttons, lists  
- how to make the page react to the widgets with `pn.bind`  
- how to show tables and charts  
- how to load data from the internet  
- how to put everything together into a dashboard

**What you should already know**

- functions, lists, and dictionaries  
- the JSON lesson and the `requests` lesson  
- it helps if you have seen a little Markdown (`# heading`, `**bold**`)

We also use **pandas** for tables and **Matplotlib** for charts. You do not  
need to know them; we explain the few parts we use. You will learn them  
properly in the data analysis course.


## What is Panel?

Panel is an open-source library for building **dashboards** and **data  
apps** in Python. It is part of **HoloViz**, a group of Python tools for  
exploring and visualizing data.

Typical uses:

- **dashboards** that show the key numbers and charts of some data  
- **tools** for exploring a dataset: filters, tables, charts  
- **calculators** and small apps with a user interface  
- **interactive reports**, where the reader can change the inputs  
- **monitoring** pages that show live data

Every Panel application is made of three kinds of building blocks:

| Building block | What it does | Examples |
|----------------|--------------|----------|
| **pane** | **shows** something | text, Markdown, HTML, a table, a chart, an image |
| **widget** | **takes input** from the user | slider, text field, button, select list |
| **layout** | **arranges** other components | `Row`, `Column`, `Tabs`, `Card` |


## Installing Panel

As in the Flask lesson, work in a virtual environment:

```
$ python -m venv .venv
$ source .venv/bin/activate          # Linux, macOS
> .venv\Scripts\activate             # Windows
(.venv) $ pip install panel pandas matplotlib requests
```

Check the installation:

```
(.venv) $ panel --version
1.11.2
```

Your version may be newer. This lesson needs Panel 1.0 or newer. Many  
examples on the internet were written for the old versions 0.x and do not  
work in the same way.


## Three ways to run a Panel application

### 1. `panel serve` (recommended)

This is the main way. We mark the parts of the page with `.servable()`, and  
start the **Panel server**:

```
(.venv) $ panel serve app.py --show --dev
```

- `--show` opens the application in your browser.  
- `--dev` reloads the page automatically whenever you save the file, just  
  like `--debug` in Flask.

The application runs at `http://localhost:5006/app`. Stop the server with  
`Ctrl+C`.

### 2. `.show()` from Python

Calling `.show()` on any component starts a small server and opens the  
browser right away. Then we run the file as a normal program:

```
(.venv) $ python app.py
```

This is handy for a quick look, but there is no automatic reload.

### 3. Jupyter notebooks

In a Jupyter notebook, a Panel component is shown directly below the cell,  
like any other output. This is very popular for data analysis.

### `.servable()` versus `.show()`

| | `.servable()` | `.show()` |
|---|---|---|
| Meaning | *"this belongs on the page"* | *"open this in a browser now"* |
| Run with | `panel serve app.py` | `python app.py` |
| Automatic reload | yes, with `--dev` | no |
| For | real apps, sharing, deployment | quick previews |

In this lesson, we use `.servable()` and `panel serve` for everything.

> **Watch out:** Running a file with `.servable()` as `python app.py` does  
> **nothing**: it runs the code and ends. `.servable()` only has an effect  
> under `panel serve` (and in notebooks).


## Step 1: Your first application

**File: `hello.py`**

```python
import panel as pn

pn.extension()

pn.pane.Markdown('# Ahoj, Panel!').servable()
pn.pane.Markdown('This is my first **Panel** application.').servable()
pn.pane.Markdown('Panel turns Python objects into web pages.').servable()
```

```
(.venv) $ panel serve hello.py --show --dev
```

The browser shows a heading and two lines of text.

```python
import panel as pn
```

Everybody imports Panel as `pn`.

```python
pn.extension()
```

This line **initializes** Panel and loads what the browser needs. Always  
call it once, near the top of the file, before you create anything.

```python
pn.pane.Markdown('# Ahoj, Panel!').servable()
```

We create a **Markdown pane** and mark it as servable. Each servable  
component is added to the page, from top to bottom.

**Try it:** With the server still running, add a fourth line and save the  
file. Thanks to `--dev`, the browser reloads by itself.


## Step 2: Panes — showing content

There are panes for many kinds of content. Let us try several.

**File: `panes.py`**

```python
import panel as pn

pn.extension()

markdown = pn.pane.Markdown('''
# Panes

Panes **show** content. Markdown supports *italics*, **bold**,
[links](https://panel.holoviz.org), and lists:

- one
- two
''')

html = pn.pane.HTML('<p style="color: teal; font-size: 20px;">A paragraph written in <b>HTML</b>.</p>')

text = pn.pane.Str('Plain text, shown exactly as written:    x = 1')

alert = pn.pane.Alert('Panes show content. Widgets take input.', alert_type='info')

data = pn.pane.JSON({'name': 'Anna', 'age': 22, 'skills': ['python', 'sql']},
                    depth=2, name='JSON')

auto = pn.panel('Text given to **pn.panel** becomes Markdown.')

pn.Column(markdown, html, text, alert, data, auto).servable()
```

```
(.venv) $ panel serve panes.py --show --dev
```

| Pane | Shows |
|------|-------|
| `pn.pane.Markdown` | Markdown text: headings, bold, links, lists |
| `pn.pane.HTML` | HTML code |
| `pn.pane.Str` | plain text, without any formatting |
| `pn.pane.Alert` | a colored message box: `info`, `success`, `warning`, `danger` |
| `pn.pane.JSON` | a dictionary or list as a tree you can open and close |

```python
auto = pn.panel('Text given to **pn.panel** becomes Markdown.')
```

`pn.panel(...)` is a helper that **chooses the right pane automatically**:  
a string becomes Markdown, a dictionary becomes JSON, a pandas table becomes  
a table pane, a Matplotlib figure becomes a chart. We could even write just  
`pn.Column('# Title', ...)`: the strings are turned into Markdown panes.

```python
pn.Column(markdown, html, text, alert, data, auto).servable()
```

Instead of making each pane servable, we put them all into one `Column`  
(we learn layouts in the next step) and make the column servable.

**Try it:** Change the `alert_type` to `'warning'`, then to `'danger'`.


## Step 3: Layouts — arranging components

Layouts arrange other components. The most important ones are `Row` and  
`Column`.

**File: `layouts.py`**

```python
import panel as pn

pn.extension()

box_style = {'background': '#e8f0fe', 'padding': '10px', 'border-radius': '8px'}

row = pn.Row(
    pn.pane.Markdown('### Left', styles=box_style),
    pn.pane.Markdown('### Middle', styles=box_style),
    pn.pane.Markdown('### Right', styles=box_style),
)

column = pn.Column(
    pn.pane.Markdown('### Top', styles=box_style),
    pn.pane.Markdown('### Bottom', styles=box_style),
)

wind = pn.pane.Markdown('''
## Wind turbine

A wind turbine converts the kinetic energy of wind into
[electrical energy](https://en.wikipedia.org/wiki/Electrical_energy).

Read more [on Wikipedia](https://en.wikipedia.org/wiki/Wind_turbine).
''')

card = pn.Card(wind, title='Read more', collapsed=False, width=400)

tabs = pn.Tabs(
    ('Row', row),
    ('Column', column),
    ('Card', card),
)

pn.Column('# Layouts', tabs).servable()
```

Click the tabs and the arrow on the card.

| Layout | Arranges |
|--------|----------|
| `pn.Row(a, b, c)` | side by side, from left to right |
| `pn.Column(a, b, c)` | below each other, from top to bottom |
| `pn.Tabs(('Name', a), ...)` | in tabs; one is visible at a time |
| `pn.Card(a, title='...')` | in a box with a title, which can be collapsed |

Layouts can be **nested**: a column inside a row inside a tab, as deep as  
needed. Most pages are built this way.

```python
box_style = {'background': '#e8f0fe', 'padding': '10px', 'border-radius': '8px'}
...
pn.pane.Markdown('### Left', styles=box_style)
```

The `styles` parameter takes a dictionary of CSS properties for the box  
around a component. We use it here only to make the boxes visible. Styling  
is described in more detail in Step 11.

A layout works like a list: you can add and remove components later.

```python
column.append(pn.pane.Markdown('### Added later'))
```

### Sizes

By default, components are only as wide as their content. Two common  
options:

```python
pn.pane.Markdown('...', width=300)                        # exactly 300 pixels
pn.pane.Markdown('...', sizing_mode='stretch_width')      # as wide as possible
```

**Try it:** Put the `row` and the `column` together in another `Row`, so  
that the column is on the right side of the three boxes.


## Step 4: Widgets — taking input

Widgets let the user enter values. Every widget has a **value**.

**File: `widgets.py`**

```python
import panel as pn

pn.extension()

name = pn.widgets.TextInput(name='Your name', placeholder='Type your name...')
age = pn.widgets.IntSlider(name='Age', start=0, end=100, value=25)
height = pn.widgets.FloatSlider(name='Height (m)', start=1.0, end=2.2, step=0.01, value=1.75)
city = pn.widgets.Select(name='City', options=['Bratislava', 'Košice', 'Žilina', 'Nitra'])
level = pn.widgets.RadioButtonGroup(name='Python level', options=['beginner', 'intermediate', 'expert'])
newsletter = pn.widgets.Checkbox(name='Send me news')
button = pn.widgets.Button(name='Save', button_type='primary')

print('Starting values:', name.value, age.value, height.value, city.value,
      level.value, newsletter.value)

pn.Column('# Widgets', name, age, height, city, level, newsletter, button).servable()
```

```
(.venv) $ panel serve widgets.py --show --dev
Starting values:  25 1.75 Bratislava beginner False
```

(The `print` output appears in the **terminal**, not in the browser. The  
name is empty at the start.)

| Widget | For | Value type |
|--------|-----|------------|
| `TextInput` | a line of text | `str` |
| `IntSlider` | a whole number in a range | `int` |
| `FloatSlider` | a decimal number in a range | `float` |
| `Select` | one item from a drop-down list | the chosen item |
| `RadioButtonGroup` | one item from a few buttons | the chosen item |
| `Checkbox` | yes / no | `bool` |
| `Button` | an action | (see Step 7) |

Every widget has a `name` (the label shown above it) and a `value` (what the  
user entered). `widget.value` always contains the **current** value.

The page looks nice, but nothing happens when you move the sliders. The  
widgets are not connected to anything yet. That is the next step.

**Try it:** Look up `pn.widgets.DatePicker` and `pn.widgets.ColorPicker` in  
the Panel documentation and add them to the page.


## Step 5: Reactivity with `pn.bind`

The heart of Panel: we write a normal Python function, and **bind** it to  
widgets. Whenever a widget changes, Panel calls the function again with the  
new value and updates the page.

**File: `converter.py`**

```python
import panel as pn

pn.extension()

celsius = pn.widgets.FloatSlider(name='Celsius', start=-30, end=50, step=0.5, value=20)


def to_fahrenheit(c):

    f = c * 9 / 5 + 32

    if c < 0:
        comment = 'Freezing! ❄️'
    elif c < 25:
        comment = 'Pleasant.'
    else:
        comment = 'Hot! ☀️'

    return f'## {c:.1f} °C = {f:.1f} °F\n\n{comment}'


result = pn.bind(to_fahrenheit, celsius)

pn.Column('# Temperature converter', celsius, result).servable()
```

Move the slider: the text changes immediately.

```python
def to_fahrenheit(c):
    ...
    return f'## {c:.1f} °C = {f:.1f} °F\n\n{comment}'
```

This is an ordinary function. It does not know anything about Panel or  
widgets: it takes a number and returns a string. You can test it on its own:  
`to_fahrenheit(100)` returns `'## 100.0 °C = 212.0 °F\n\nHot! ☀️'`.

```python
result = pn.bind(to_fahrenheit, celsius)
```

`pn.bind` connects the function to the widget. It says: *call  
`to_fahrenheit` with the **value** of `celsius`, and call it again every  
time the value changes*. Note that we pass the **widget** `celsius`, not  
`celsius.value`.

```python
pn.Column('# Temperature converter', celsius, result).servable()
```

We put the bound function into the layout like any other component. Panel  
shows what the function returns, using `pn.panel`: here a string, so  
Markdown.

> **Watch out:** `pn.bind(to_fahrenheit, celsius.value)` would **not** be  
> reactive. `celsius.value` is just the number `20` at the moment of the  
> call; Panel would never know that it should watch the slider.

**Try it:** Add a second slider and a function that converts kilometers to  
miles (1 km = 0.621371 miles).


## Step 6: Several widgets — a savings calculator

A function can be bound to several widgets at once. Each widget gives one  
argument. Let us build a calculator: how much money do we save if we put a  
fixed amount into a savings account every month?

**File: `savings.py`**

```python
import panel as pn

pn.extension()

deposit = pn.widgets.IntSlider(name='Monthly deposit (€)', start=10, end=1000, step=10, value=100)
years = pn.widgets.IntSlider(name='Years', start=1, end=40, value=10)
rate = pn.widgets.FloatSlider(name='Yearly interest (%)', start=0, end=10, step=0.1, value=3)


def savings(deposit, years, rate):

    balance = 0
    monthly_rate = rate / 100 / 12

    for month in range(years * 12):
        balance = balance * (1 + monthly_rate) + deposit

    paid = deposit * years * 12
    interest = balance - paid

    return pn.Row(
        pn.indicators.Number(name='Paid in', value=paid, format='{value:,.0f} €'),
        pn.indicators.Number(name='Balance', value=balance, format='{value:,.0f} €'),
        pn.indicators.Number(name='Interest earned', value=interest, format='{value:,.0f} €',
                             colors=[(1, 'black'), (10**9, 'green')]),
    )


result = pn.bind(savings, deposit, years, rate)

pn.Column(
    '# Savings calculator',
    pn.Row(deposit, years, rate),
    result,
).servable()
```

Try different values. With 100 € a month, 3 % interest, and 10 years, you  
pay in 12,000 € and have about 13,974 € at the end.

```python
result = pn.bind(savings, deposit, years, rate)
```

The widgets are given in the same order as the parameters of the function:  
the value of `deposit` goes to the first parameter, `years` to the second,  
`rate` to the third. When **any** of them changes, the function runs again.

```python
    for month in range(years * 12):
        balance = balance * (1 + monthly_rate) + deposit
```

Each month, the bank adds interest to the balance, and we add our deposit.  
This is plain Python: no Panel here at all.

```python
    return pn.Row(
        pn.indicators.Number(name='Paid in', value=paid, format='{value:,.0f} €'),
        ...
```

A bound function can return **any** Panel component, not only a string.  
Here it returns a row of **indicators**. `pn.indicators.Number` shows one  
big number with a label. In `format`, `{value:,.0f}` works like in an  
f-string: thousands separators and no decimal places. `colors` says which  
color to use up to which value: black for an interest below 1, green  
above it.

**Try it:** Add a `pn.indicators.Gauge` that shows what percentage of the  
balance is interest.


## Step 7: Buttons and callbacks

A slider changes the page continuously. Some actions should happen only on  
a **click**, for example loading data or saving. For this, we give a button  
a **callback**: a function that is called when the button is clicked.

**File: `buttons.py`**

```python
import random
import panel as pn

pn.extension()

count = 0

counter = pn.pane.Markdown('## Clicks: 0')
add_button = pn.widgets.Button(name='Click me', button_type='primary')
reset_button = pn.widgets.Button(name='Reset', button_type='warning')


def add(event):
    global count
    count += 1
    counter.object = f'## Clicks: {count}'


def reset(event):
    global count
    count = 0
    counter.object = '## Clicks: 0'


add_button.on_click(add)
reset_button.on_click(reset)


dice = pn.pane.Markdown('# 🎲 ?')
roll_button = pn.widgets.Button(name='Roll the dice', button_type='success')


def roll(event):
    dice.object = f'# 🎲 {random.randint(1, 6)}'


roll_button.on_click(roll)

pn.Column(
    pn.Row(add_button, reset_button), counter,
    pn.layout.Divider(),
    roll_button, dice,
).servable()
```

```python
add_button.on_click(add)
```

`on_click` registers the function `add` as the callback of the button.  
Every click calls `add(event)`. The `event` argument contains information  
about the click; we do not need it here, but the function must accept it.

```python
    counter.object = f'## Clicks: {count}'
```

Every pane has an `object`: the thing it shows. When we change it, the page  
updates. This is the second way to make a page interactive:

| Way | How | When |
|-----|-----|------|
| `pn.bind` | Panel calls our function and shows the result | the output depends on the current widget values |
| callbacks | our function changes a pane's `object` (or a widget's `value`) | actions: clicks, loading, saving |

```python
count = 0
...
    global count
```

The number of clicks is kept in a global variable. `global count` allows  
the function to change it. (When several people open the app, each one gets  
their own copy of the script's variables: `panel serve` runs the script  
separately for every browser tab.)

**Try it:** Add a button *Roll two dice* that shows two numbers and their  
sum.


## Step 8: Tables with Tabulator

Now we work with data. We use the products from the JSON lesson  
(`data/products.json`) and show them in a **Tabulator** table: a widget for  
tables with sorting, paging, and editing.

Tables in Python are usually stored in a **pandas DataFrame**. A DataFrame  
is a table with named columns. We need only a few operations:

| Code | Meaning |
|------|---------|
| `pd.read_json('file.json')` | read a JSON list of objects as a table |
| `df['price']` | the column `price` |
| `df['value'] = df['price'] * df['quantity']` | a new column computed for every row |
| `df[df['price'] <= 20]` | only the rows where the condition is true |
| `df['name'].str.contains('1')` | for each row: does the name contain `'1'`? |

**File: `products_table.py`**

```python
from pathlib import Path

import pandas as pd
import panel as pn

pn.extension('tabulator')

DATA = Path(__file__).parent / 'data' / 'products.json'

df = pd.read_json(DATA)
df['value'] = df['price'] * df['quantity']

max_price = pn.widgets.FloatSlider(name='Maximum price', start=0, end=50, step=1, value=50)
search = pn.widgets.TextInput(name='Name contains', placeholder='e.g. 4')


def filter_products(max_price, text):

    result = df[df['price'] <= max_price]

    if text:
        result = result[result['name'].str.contains(text, case=False)]

    return result


table = pn.widgets.Tabulator(
    pn.bind(filter_products, max_price, search),
    show_index=False,
    pagination='local',
    page_size=10,
    formatters={'price': {'type': 'money', 'symbol': '€', 'symbolAfter': True}},
)

pn.Column('# Products', pn.Row(max_price, search), table).servable()
```

Move the slider, type into the search field, and click the column headings  
to sort the table.

```python
pn.extension('tabulator')
```

Some components need extra JavaScript in the browser. We name them in  
`pn.extension`, so that Panel loads them.

```python
DATA = Path(__file__).parent / 'data' / 'products.json'
```

As in the Flask lesson: the path is relative to the script, so it works no  
matter where you start `panel serve`.

```python
table = pn.widgets.Tabulator(
    pn.bind(filter_products, max_price, search),
    ...
```

Instead of a fixed table, we give Tabulator a **bound function**. When a  
widget changes, Panel calls `filter_products` again and puts the new table  
into the widget.

The other options:

- `show_index=False` hides the row numbers of the DataFrame.  
- `pagination='local'` shows the table in pages of `page_size` rows.  
- `formatters` changes how a column is displayed: here, `price` as money  
  with the `€` sign after the number.

> **Note:** Older examples use `pn.widgets.DataFrame`. It still works, but  
> `Tabulator` is the recommended table widget today. For a read-only table,  
> `pn.pane.DataFrame(df)` shows a simple HTML table.

**Try it:** Add a `Select` widget for sorting (`price`, `quantity`,  
`value`), and sort the result with  
`result.sort_values(column, ascending=False)`.


## Step 9: Charts with Matplotlib

Panel can show charts from many libraries. We use **Matplotlib**, the most  
common one, and **NumPy**, which computes with whole arrays of numbers at  
once.

**File: `sine.py`**

```python
import numpy as np
import panel as pn
from matplotlib.figure import Figure

pn.extension()

frequency = pn.widgets.FloatSlider(name='Frequency', start=0.1, end=5, step=0.1, value=1)
amplitude = pn.widgets.FloatSlider(name='Amplitude', start=0.5, end=5, step=0.5, value=1)
color = pn.widgets.Select(name='Color', options=['steelblue', 'crimson', 'seagreen', 'darkorange'])


def sine_plot(frequency, amplitude, color):

    x = np.linspace(0, 10, 500)
    y = amplitude * np.sin(frequency * x)

    fig = Figure(figsize=(8, 4))
    ax = fig.subplots()

    ax.plot(x, y, color=color, linewidth=2)
    ax.set_ylim(-5.5, 5.5)
    ax.set_title(f'y = {amplitude} · sin({frequency} · x)')
    ax.grid(True)

    return pn.pane.Matplotlib(fig, tight=True)


plot = pn.bind(sine_plot, frequency, amplitude, color)

pn.Column(
    '# Interactive sine wave',
    pn.Row(frequency, amplitude, color),
    plot,
).servable()
```

```python
    x = np.linspace(0, 10, 500)
    y = amplitude * np.sin(frequency * x)
```

`np.linspace(0, 10, 500)` creates 500 numbers evenly spread from 0 to 10.  
`np.sin(...)` computes the sine of **all** of them at once, without a loop.

```python
    fig = Figure(figsize=(8, 4))
    ax = fig.subplots()
    ax.plot(x, y, color=color, linewidth=2)
```

We create a **figure** (the picture) and an **axes** object (the chart  
area inside it), and draw a line through the points.

> **Watch out:** Many Matplotlib examples use `import matplotlib.pyplot as  
> plt` and `plt.plot(...)`. **Do not use `pyplot` in Panel apps.** `pyplot`  
> keeps every figure in memory until you close it, so an app that redraws a  
> chart on every slider move slowly fills the memory (Matplotlib then warns:  
> *More than 20 figures have been opened*). It is also not safe when several  
> users use the app at once. Creating a `Figure` directly, as here, avoids  
> both problems.

```python
    return pn.pane.Matplotlib(fig, tight=True)
```

The Matplotlib pane shows the figure. `tight=True` removes the empty space  
around it.

**Try it:** Add a checkbox *Show cosine* that also draws `np.cos(...)` in  
the same chart. Add `label=` to both `plot` calls and `ax.legend()`.


## Step 10: Loading data from the internet

Now we combine Panel with `requests`: the user types the address of a JSON  
API and clicks a button, and the data appears in a table.

**File: `load_data.py`**

```python
import pandas as pd
import panel as pn
import requests

pn.extension('tabulator')

url_input = pn.widgets.TextInput(
    name='JSON URL', value='https://jsonplaceholder.typicode.com/users', width=450)
button = pn.widgets.Button(name='Load data', button_type='primary', align='end')
status = pn.pane.Alert('Enter an address and click *Load data*.', alert_type='info')
table = pn.widgets.Tabulator(pd.DataFrame(), show_index=False,
                             pagination='local', page_size=10, sizing_mode='stretch_width')


def load_data(event):

    button.loading = True

    try:
        response = requests.get(url_input.value, timeout=10)
        response.raise_for_status()
        data = response.json()

        if isinstance(data, dict):
            data = [data]

        if not isinstance(data, list) or not all(isinstance(row, dict) for row in data):
            status.object = 'The JSON data is not a list of objects, so it cannot be shown as a table.'
            status.alert_type = 'warning'
            return

        df = pd.json_normalize(data)

        table.value = df
        status.object = f'Loaded {len(df)} rows and {len(df.columns)} columns.'
        status.alert_type = 'success'

    except ValueError:
        status.object = 'The answer is not JSON data that can be shown as a table.'
        status.alert_type = 'danger'

    except requests.exceptions.RequestException as e:
        status.object = f'Download failed: {e}'
        status.alert_type = 'danger'

    finally:
        button.loading = False


button.on_click(load_data)

pn.Column('# JSON viewer', pn.Row(url_input, button), status, table).servable()
```

Click *Load data*. The table shows the users from JSONPlaceholder, the fake  
API from the JSON lesson. Then try a wrong address, like  
`https://jsonplaceholder.typicode.com/nothing`, or a web page that is not  
JSON, like `https://example.com`.

Some details:

```python
    button.loading = True
    ...
    finally:
        button.loading = False
```

While the data is loading, the button shows a spinning indicator, so the  
user knows that something is happening. The `finally` block turns it off  
again, whether the download worked or not.

```python
        response = requests.get(url_input.value, timeout=10)
        response.raise_for_status()
```

Exactly as in the `requests` lesson: always use a timeout, and check the  
status code.

```python
        if isinstance(data, dict):
            data = [data]

        if not isinstance(data, list) or not all(isinstance(row, dict) for row in data):
            ...
            return
```

A table needs a **list of objects**: each object becomes a row. An API may  
also answer with one object (we turn it into a list with one item) or with  
something that is not a table at all, like a single number or a list of  
words. `all(...)` returns `True` only if **every** item of the list is a  
dictionary. If the data is not a table, we show a yellow warning and end the  
function with `return`. The `finally` block still runs, so the button stops  
spinning.

```python
        df = pd.json_normalize(data)
```

The users from JSONPlaceholder are **nested**: each user has an `address`  
object with `street`, `city`, and so on. `pd.DataFrame(data)` would put the  
whole address dictionary into one cell. `pd.json_normalize` **flattens** the  
nested objects into separate columns: `address.city`, `address.street`, ...

```python
        table.value = df
```

To show new data, we set the `value` of the table widget.

```python
    except ValueError:
        ...
    except requests.exceptions.RequestException as e:
```

`ValueError` covers answers that are not JSON. `RequestException` covers all network problems and  
error status codes. In both cases, the user sees a red message instead of a  
crash.

The **order** of the two `except` blocks matters. Python uses the first  
block that fits. The error that `response.json()` raises for an answer that  
is not JSON is both a `ValueError` **and** a `RequestException`. If the  
`RequestException` block came first, it would catch this error too, and the  
user would see the misleading message *Download failed*.

**Try it:** Load `https://jsonplaceholder.typicode.com/todos`. Then add a  
checkbox *Only completed* that filters the table by the `completed` column.


## Step 11: A complete dashboard

Now we put everything together into a dashboard for our products, using a  
**template**. A template gives the application a professional frame: a  
header with a title, a **sidebar** for the controls, and a **main** area for  
the results.

**File: `dashboard.py`**

```python
from pathlib import Path

import pandas as pd
import panel as pn
from matplotlib.figure import Figure

pn.extension('tabulator')

DATA = Path(__file__).parent / 'data' / 'products.json'

df = pd.read_json(DATA)
df['value'] = df['price'] * df['quantity']

# --- widgets ---------------------------------------------------------------

max_price = pn.widgets.FloatSlider(name='Maximum price (€)', start=0, end=50, step=1, value=50)
min_quantity = pn.widgets.IntSlider(name='Minimum quantity', start=0, end=700, step=10, value=0)
measure = pn.widgets.RadioButtonGroup(name='Chart', options=['quantity', 'value'], value='value')


# --- functions -------------------------------------------------------------

def filtered(max_price, min_quantity):
    return df[(df['price'] <= max_price) & (df['quantity'] >= min_quantity)]


def kpis(max_price, min_quantity):

    data = filtered(max_price, min_quantity)

    return pn.Row(
        pn.indicators.Number(name='Products', value=len(data), format='{value}'),
        pn.indicators.Number(name='Pieces in stock', value=int(data['quantity'].sum()),
                             format='{value:,}'),
        pn.indicators.Number(name='Stock value', value=data['value'].sum(),
                             format='{value:,.2f} €'),
    )


def chart(max_price, min_quantity, measure):

    data = filtered(max_price, min_quantity)

    fig = Figure(figsize=(7, 3.5))
    ax = fig.subplots()

    if data.empty:
        ax.text(0.5, 0.5, 'No products match the filters',
                ha='center', va='center', transform=ax.transAxes)
    else:
        ax.bar(data['name'], data[measure], color='steelblue')

    ax.set_title(f'Products by {measure}')
    ax.grid(axis='y', alpha=0.3)

    return pn.pane.Matplotlib(fig, tight=True, sizing_mode='stretch_width')


# --- layout ----------------------------------------------------------------

table = pn.widgets.Tabulator(
    pn.bind(filtered, max_price, min_quantity),
    show_index=False,
    sizing_mode='stretch_width',
)

template = pn.template.FastListTemplate(
    title='Products dashboard',
    sidebar=[
        '## Filters',
        max_price,
        min_quantity,
        pn.layout.Divider(),
        '## Chart',
        measure,
    ],
    main=[
        pn.bind(kpis, max_price, min_quantity),
        pn.Row(
            pn.Card(pn.bind(chart, max_price, min_quantity, measure), title='Chart'),
            pn.Card(table, title='Data'),
        ),
    ],
    accent='#4a7ebb',
)

template.servable()
```

```
(.venv) $ panel serve dashboard.py --show --dev
```

This is a real dashboard: change the filters in the sidebar, and the  
numbers, the chart, and the table update together. The button in the top  
right corner switches between a light and a dark theme.

The program is longer, but it contains nothing new except the template.  
It is organized into three parts, which is a good habit for every app:

1. **widgets**: the inputs  
2. **functions**: ordinary Python functions that compute the results  
3. **layout**: how everything is arranged and bound together

Some details:

```python
def filtered(max_price, min_quantity):
    return df[(df['price'] <= max_price) & (df['quantity'] >= min_quantity)]
```

One function does the filtering, and the other functions call it. In pandas,  
two conditions are combined with `&` (and), and each condition must be in  
parentheses.

```python
template = pn.template.FastListTemplate(
    title='Products dashboard',
    sidebar=[...],
    main=[...],
    accent='#4a7ebb',
)
```

The template takes lists of components for the `sidebar` and the `main`  
area. `accent` is the main color of the header and the controls. Panel has  
several templates; `FastListTemplate` is a simple and modern one.

```python
template.servable()
```

When we use a template, we make only the **template** servable, not its  
parts.

**Try it:** Add a third option `price` to the chart selection, and a fourth  
number: the average price of the filtered products.


## Step 12: Styling

Panel components already look good. When you want to change them, there  
are three levels.

### The design and the theme

The look of all components is set in `pn.extension`:

```python
pn.extension(design='material', theme='dark')
```

Designs: `'bootstrap'`, `'material'`, `'fast'`, and `'native'`. Themes:  
`'default'` (light) and `'dark'`.

### `styles`: the box around a component

The `styles` parameter (Step 3) sets CSS properties of the **outer box** of a  
component: background, border, padding, margins.

```python
pn.pane.Markdown('## Note', styles={'background': '#fff3cd', 'padding': '10px',
                                    'border-left': '5px solid #ffc107'})
```

### `stylesheets`: the inside of a component

To change things **inside** a component, like the color of the text or of  
the headings in Markdown, use `stylesheets` with real CSS rules:

**File: `styling.py`**

```python
import panel as pn

pn.extension(design='material')

note_css = '''
h2 { color: #b45309; margin-top: 0; }
p  { font-style: italic; }
'''

note = pn.pane.Markdown(
    '## Note\n\nStyles are applied to this one component only.',
    styles={'background': '#fff3cd', 'padding': '10px', 'border-left': '5px solid #ffc107'},
    stylesheets=[note_css],
)

plain = pn.pane.Markdown('## Plain\n\nThis component keeps the normal style.')

pn.Column(note, plain).servable()
```

Why do the CSS rules affect only one component? Every Panel component lives  
in its own isolated part of the page (a *shadow DOM*), so CSS from outside  
does not leak in, and CSS from inside does not leak out. This keeps  
components from breaking each other, but it also means that a global style  
sheet like `* { color: white; }` does not reach inside the components. That  
is why many older examples with `pn.extension(raw_css=[...])` do not work as  
expected in Panel 1.x. Use `theme='dark'` for a dark page, and  
`stylesheets` for single components.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `panel: command not found` | Panel not installed, or the virtual environment not active | Activate `.venv`; or run `python -m panel serve app.py` |
| `python app.py` does nothing | `.servable()` works only with `panel serve` | `panel serve app.py --show`, or use `.show()` |
| The page is empty | No component is marked `.servable()` | Add `.servable()` to the main layout |
| Changes in the code have no effect | Server started without `--dev` | `panel serve app.py --show --dev` |
| The output does not change when a widget changes | `pn.bind(f, widget.value)` | Pass the widget itself: `pn.bind(f, widget)` |
| `TypeError: f() takes 1 positional argument but 2 were given` | More widgets in `pn.bind` than parameters in the function | One widget for each parameter, in the same order |
| A button does nothing | The callback is not registered, or it raised an error | `button.on_click(f)`; look for the error in the terminal |
| `TypeError: f() takes 0 positional arguments but 1 was given` | The callback has no `event` parameter | `def f(event):` |
| The table does not appear | The Tabulator extension was not loaded | `pn.extension('tabulator')` |
| *More than 20 figures have been opened* | Using `matplotlib.pyplot` in an app | Create `Figure()` directly |
| Nested data in one table cell | `pd.DataFrame` with nested JSON | `pd.json_normalize(data)` |
| The app freezes when loading data | A request without a timeout | `requests.get(url, timeout=10)` |
| `FileNotFoundError` for a data file | A path relative to the terminal folder | `Path(__file__).parent / 'data' / ...` |
| Global CSS has no effect inside components | Components are isolated (shadow DOM) | Use `theme`, `styles`, or `stylesheets` |
| `Cannot start Bokeh server, port 5006 is already in use` | Another Panel server is running | Stop it, or use `--port 5007` |


## Summary

- Panel builds interactive web apps and dashboards in pure Python.  
- Start the app with `panel serve app.py --show --dev`; mark the page  
  content with `.servable()`. Use `.show()` for quick previews.  
- Call `pn.extension()` once at the top (with `'tabulator'` for tables).  
- **Panes** show content (`Markdown`, `HTML`, `Alert`, `JSON`,  
  `Matplotlib`); `pn.panel()` chooses the pane automatically.  
- **Layouts** arrange components: `Row`, `Column`, `Tabs`, `Card`; they can be  
  nested.  
- **Widgets** take input; `widget.value` is the current value.  
- `pn.bind(function, widget1, widget2, ...)` re-runs a normal function when  
  a widget changes, and shows its result.  
- Buttons use callbacks: `button.on_click(f)`; a callback changes a pane's  
  `object` or a widget's `value`.  
- `Tabulator` shows tables; `pd.json_normalize` flattens nested JSON.  
- For Matplotlib charts, create a `Figure` directly, never use `pyplot`.  
- Templates like `FastListTemplate` give an app a header, a sidebar, and a  
  main area.  
- Organize apps into widgets, functions, and layout.


## Exercises

1. **BMI calculator.** Two sliders, weight (kg) and height (cm). Show the  
   BMI (weight / height² in meters) as a `Number` indicator and a short  
   text: underweight (< 18.5), normal (< 25), overweight (< 30), or obese.  
2. **Unit converter.** A `Select` with the conversion (km → miles, kg →  
   pounds, °C → °F), a number input (`pn.widgets.FloatInput`), and the  
   result.  
3. **Dice statistics.** A slider *Number of rolls* (10 to 10,000) and a  
   button *Roll*. After a click, roll a die that many times and show a bar  
   chart of how often each number came up.  
4. **Cities.** Read the cities from `cities.db` (the SQLite lesson) into a  
   DataFrame with `pd.read_sql('SELECT * FROM cities', con)`, and show them in  
   a Tabulator with a slider for the minimum population and a bar chart.  
5. **Weather dashboard.** A `Select` with several Slovak cities. After the  
   user chooses a city, load the 7-day forecast from Open-Meteo (see the JSON  
   lesson) and show the minimum and maximum temperatures as a line chart.  
6. **Exchange rates.** Using the Frankfurter API from the JSON lesson, build  
   a currency converter with an amount, two `Select` widgets for the  
   currencies, and a button *Convert*.  
7. **Your own dashboard.** Find a JSON dataset on the internet that interests  
   you (or use `https://jsonplaceholder.typicode.com/todos`), and build a  
   dashboard with a template, at least two filters, two numbers, a chart,  
   and a table.
