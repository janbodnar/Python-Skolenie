# Working with XML in Python

In this lesson we learn how to read, search, change, and create XML files  
with Python. We go step by step. Each step has a small, complete program  
that you can run and change.

**What you will learn**

- what XML is and how an XML document is built  
- how to read an XML file with the `ElementTree` module  
- how to find elements, read their text and attributes  
- how to turn text into numbers and compute with it  
- how to change an XML file and save it  
- how to create a new XML file from Python data  
- what `minidom` and SAX are, and when to use them

**What you should already know**

- lists, dictionaries, and tuples  
- `for` loops and `if` statements  
- functions  
- reading files and the `with` statement

You do not need to install anything for the main part of the lesson.  
Everything comes with Python.


## What is XML?

**XML** (eXtensible Markup Language) is a text format for storing and  
exchanging data. It uses **tags** to describe what each piece of data means.  
Here is a small example:

```xml
<product>
    <name>Product 1</name>
    <price>10.99</price>
</product>
```

Even without knowing XML, you can guess what this means: a product called  
*Product 1* that costs *10.99*. XML is easy to read for people and also  
easy to process for programs. That is why it is used in many places:  
configuration files, office documents (a `.docx` file is a zip of XML files),  
RSS news feeds, bank and invoice exchange formats, and many more.

### The parts of an XML document

```xml
<price currency="EUR">10.99</price>
```

| Part | Example | Meaning |
|------|---------|---------|
| **start tag** | `<price currency="EUR">` | where the element begins |
| **end tag** | `</price>` | where the element ends; note the `/` |
| **element** | the whole line | start tag + content + end tag |
| **text** | `10.99` | the content between the tags |
| **attribute** | `currency="EUR"` | extra information inside the start tag, as `name="value"` |

Elements can contain other elements. This is called **nesting**. The  
outer element is the **parent**, the inner ones are its **children**.

### XML is a tree

Because elements are nested, an XML document forms a **tree**. Our data  
file looks like this as a tree:

```
products                  <- the root element
├── product
│   ├── id        1
│   ├── name      Product 1
│   ├── price     10.99
│   └── quantity  30
├── product
│   ├── id        2
│   ...
```

The top element, which contains everything else, is called the **root**.

### Rules of correct XML

An XML document that follows the rules is called **well-formed**.  
If it breaks a rule, Python refuses to read it.

1. There is exactly **one root** element.  
2. Every start tag has an **end tag**: `<name>...</name>`.  
   An empty element can be written short: `<discount/>`.  
3. Elements must be **properly nested**: `<a><b></b></a>` is correct,  
   `<a><b></a></b>` is wrong.  
4. Tag names are **case-sensitive**: `<Name>` and `<name>` are different.  
5. Attribute values must be in **quotes**: `id="1"`.  
6. Some characters have a special meaning. In text, write `&lt;` instead of  
   `<` and `&amp;` instead of `&`.

The first line of a file is often the **XML declaration**. It says that  
this is XML and which encoding it uses:

```xml
<?xml version="1.0" encoding="UTF-8"?>
```


## Our data files

Save the following two files into the `data` folder. Run all programs from  
the course folder, so that the path `data/products.xml` is correct.

**`data/products.xml`** — each product stores its data in child elements:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<products>
    <product>
        <id>1</id>
        <name>Product 1</name>
        <price>10.99</price>
        <quantity>30</quantity>
    </product>
    <product>
        <id>2</id>
        <name>Product 2</name>
        <price>20.99</price>
        <quantity>130</quantity>
    </product>
    <product>
        <id>4</id>
        <name>Product 4</name>
        <price>24.59</price>
        <quantity>350</quantity>
    </product>
    <product>
        <id>5</id>
        <name>Product 5</name>
        <price>9.9</price>
        <quantity>650</quantity>
    </product>
    <product>
        <id>6</id>
        <name>Product 6</name>
        <price>45</price>
        <quantity>290</quantity>
    </product>
</products>
```

**`data/products2.xml`** — the same products, but the `id` is stored as an  
**attribute** of `<product>`, and the price has a `currency` attribute:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<products>
    <product id="1">
        <name>Product 1</name>
        <price currency="EUR">10.99</price>
        <quantity>30</quantity>
    </product>
    <product id="2">
        <name>Product 2</name>
        <price currency="EUR">20.99</price>
        <quantity>130</quantity>
    </product>
    <product id="4">
        <name>Product 4</name>
        <price currency="EUR">24.59</price>
        <quantity>350</quantity>
    </product>
    <product id="5">
        <name>Product 5</name>
        <price currency="EUR">9.9</price>
        <quantity>650</quantity>
    </product>
    <product id="6">
        <name>Product 6</name>
        <price currency="EUR">45</price>
        <quantity>290</quantity>
    </product>
</products>
```

Both ways of storing data are common. You will meet both in real files.


## Python tools for XML

Python has several ways to work with XML. Here is an overview, so you know  
what the names mean when you meet them.

| Tool | Comes with Python? | How it works | Use it for |
|------|--------------------|--------------|------------|
| `xml.etree.ElementTree` | yes | loads the whole file as a tree of elements | **most tasks — start here** |
| `xml.dom.minidom` | yes | loads the whole file as a *DOM* tree (a standard used in many languages, also in JavaScript) | code similar to other languages; pretty printing |
| `xml.sax` | yes | reads the file piece by piece and calls your functions | very large files |
| `lxml` | no, `pip install lxml` | like ElementTree, but faster and with more features | advanced and professional work |
| `xmltodict` | no, `pip install xmltodict` | turns XML into Python dictionaries | quick scripts |
| `BeautifulSoup` | no, `pip install beautifulsoup4` | forgiving parser, mainly for HTML web pages | web scraping |

**DOM** (Document Object Model) is not a separate tool. It is a standard  
way of representing a document as a tree, and `minidom` is Python's small  
implementation of it.

Most of this lesson uses **ElementTree**. It is simple, fast, and part of  
the standard library.


## Step 1: Load an XML file

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products.xml')
root = tree.getroot()

print(root.tag)
print(len(root))
```

```
$ python load.py
products
5
```

Let us go through it.

```python
import xml.etree.ElementTree as ET
```

The module has a long name, so everyone imports it as `ET`. This is a  
common convention and you will see it everywhere.

```python
tree = ET.parse('data/products.xml')
```

`ET.parse` reads the file and builds the tree. The word **parse** means  
*read a text and understand its structure*. A program that does this is a  
**parser**.

```python
root = tree.getroot()
```

`getroot` gives us the root element, `<products>`.

```python
print(root.tag)
print(len(root))
```

Every element has a `tag`: its name. `len(root)` is the number of  
children: we have five `<product>` elements.

**Try it:** Remove the `</products>` line at the end of the file and run  
the program. Read the error message. It tells you the line and column where  
the problem is. Put the line back.


## Step 2: Go through the elements

An element behaves like a list of its children, so we can loop over it.

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products.xml')
root = tree.getroot()

for product in root:
    print(product.tag)

    for child in product:
        print(f'    {child.tag}: {child.text}')
```

```
$ python children.py
product
    id: 1
    name: Product 1
    price: 10.99
    quantity: 30
product
    id: 2
    name: Product 2
...
```

- The outer loop visits each `<product>`.  
- The inner loop visits the children of one product.  
- `child.text` is the text inside the element.

We can also use indexes, like with a list. `root[0]` is the first product,  
and `root[0][1]` is the second child of the first product:

```python
print(root[0][1].text)    # Product 1
```


## Step 3: Find elements by name

Looping over all children is fine, but usually we want a specific element.  
ElementTree has three methods for this:

| Method | Returns |
|--------|---------|
| `find('name')` | the **first** child called `name`, or `None` |
| `findall('name')` | a **list** of all children called `name` |
| `findtext('name')` | the **text** of the first child called `name` |

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products.xml')
root = tree.getroot()

for product in root.findall('product'):

    product_id = product.find('id').text
    name = product.findtext('name')

    print(f'ID: {product_id}, Name: {name}')
```

```
$ python find.py
ID: 1, Name: Product 1
ID: 2, Name: Product 2
ID: 4, Name: Product 4
ID: 5, Name: Product 5
ID: 6, Name: Product 6
```

`product.find('id').text` and `product.findtext('id')` give the same  
result. There is one difference: if the element does not exist, `find`  
returns `None`, and `None.text` crashes the program. `findtext` just  
returns `None`, and we can also give it a default value:

```python
discount = product.findtext('discount', default='0')
```

> **Note:** We use the variable name `product_id`, not `id`. `id` is the  
> name of a built-in Python function, and it is better not to hide it.

**Try it:** Ask for an element that does not exist, for example  
`product.find('color').text`. Read the error. Then do the same with  
`findtext`.


## Step 4: Text is always a string

Everything we read from XML is **text** (a `str`), even if it looks like a  
number. Watch what happens:

```python
price = product.findtext('price')    # '10.99'
print(price * 2)                     # '10.9910.99' - not what we wanted!
```

To compute with the values, we must convert them with `int()` or `float()`.  
Let us compute the value of the whole stock: price × quantity for each  
product, and the total.

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products.xml')
root = tree.getroot()

total = 0

for product in root.findall('product'):

    name = product.findtext('name')
    price = float(product.findtext('price'))
    quantity = int(product.findtext('quantity'))

    value = price * quantity
    total += value

    print(f'{name:<10} {price:>7.2f} x {quantity:>4} = {value:>9.2f}')

print(f'{"Total":<27} {total:>9.2f}')
```

```
$ python stock_value.py
Product 1    10.99 x   30 =    329.70
Product 2    20.99 x  130 =   2728.70
Product 4    24.59 x  350 =   8606.50
Product 5     9.90 x  650 =   6435.00
Product 6    45.00 x  290 =  13050.00
Total                        31149.90
```

- `price` can have decimals, so we use `float`. `quantity` is a whole  
  number, so we use `int`.  
- In the f-strings, `:<10` means *left-aligned, 10 characters wide*,  
  `:>7.2f` means *right-aligned, 7 wide, 2 decimal places*. This lines up  
  the columns nicely.

**Try it:** Also print the average price and the name of the product with  
the highest quantity.


## Step 5: Load the data into a list of dictionaries

XML is good for exchanging data, but inside our program it is often easier  
to work with normal Python data. A common pattern is to read the XML once  
into a **list of dictionaries**.

```python
import xml.etree.ElementTree as ET


def load_products(path):

    tree = ET.parse(path)
    root = tree.getroot()

    products = []

    for product in root.findall('product'):
        products.append({
            'id': int(product.findtext('id')),
            'name': product.findtext('name'),
            'price': float(product.findtext('price')),
            'quantity': int(product.findtext('quantity')),
        })

    return products


products = load_products('data/products.xml')

print(products[0])
print()

cheap = [p for p in products if p['price'] < 20]
print('Cheaper than 20:')
for p in cheap:
    print(f"  {p['name']} - {p['price']}")
print()

by_price = sorted(products, key=lambda p: p['price'], reverse=True)
print('Most expensive first:')
for p in by_price:
    print(f"  {p['name']} - {p['price']}")
```

```
$ python load_dicts.py
{'id': 1, 'name': 'Product 1', 'price': 10.99, 'quantity': 30}

Cheaper than 20:
  Product 1 - 10.99
  Product 5 - 9.9

Most expensive first:
  Product 6 - 45.0
  Product 4 - 24.59
  Product 2 - 20.99
  Product 1 - 10.99
  Product 5 - 9.9
```

Once the data is in a list, we can use everything we know about lists:  
list comprehensions for filtering and `sorted` for sorting.  
`key=lambda p: p['price']` tells `sorted` to compare products by their  
price.


## Step 6: Read attributes

Now we use `products2.xml`, where the `id` is an attribute:  
`<product id="1">`. We read attributes with `get`.

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products2.xml')
root = tree.getroot()

for product in root.findall('product'):

    product_id = product.get('id')
    name = product.findtext('name')

    price_element = product.find('price')
    price = price_element.text
    currency = price_element.get('currency')

    print(f'{product_id}: {name}, {price} {currency}')
```

```
$ python attributes.py
1: Product 1, 10.99 EUR
2: Product 2, 20.99 EUR
4: Product 4, 24.59 EUR
5: Product 5, 9.9 EUR
6: Product 6, 45 EUR
```

- `product.get('id')` returns the value of the `id` attribute, as a string.  
- If the attribute does not exist, `get` returns `None`. You can give a  
  default: `product.get('color', 'none')`.  
- `element.attrib` is a dictionary with **all** attributes of an element:

```python
print(root[0].attrib)    # {'id': '1'}
```

**Try it:** Print the `attrib` dictionary of the first `<price>` element.


## Step 7: Search with paths

`find` and `findall` accept more than a simple tag name. They understand  
a small search language called **XPath**. Here are the most useful forms:

| Path | Finds |
|------|-------|
| `product` | `<product>` children of the current element |
| `product/name` | `<name>` elements inside `<product>` children |
| `.//price` | `<price>` elements **anywhere** below the current element |
| `product[@id='4']` | `<product>` with the attribute `id="4"` |
| `product[name='Product 2']` | `<product>` that has a child `<name>` with this text |
| `product[1]` | the **first** `<product>` (counting starts at **1** here, not 0!) |

```python
import xml.etree.ElementTree as ET

root = ET.parse('data/products2.xml').getroot()

names = [e.text for e in root.findall('product/name')]
print(names)

prices = [float(e.text) for e in root.findall('.//price')]
print(f'Sum of prices: {sum(prices):.2f}')

product = root.find("product[@id='4']")
print(product.findtext('name'))

product = root.find("product[name='Product 2']")
print(product.get('id'))
```

```
$ python xpath.py
['Product 1', 'Product 2', 'Product 4', 'Product 5', 'Product 6']
Sum of prices: 111.47
Product 4
2
```

Notice that the path strings use **double quotes** outside and **single  
quotes** inside: `"product[@id='4']"`.

There is also `root.iter('price')`, which goes through all `<price>`  
elements at any depth, like `.//price`.

> **Note:** ElementTree supports only a part of XPath. For example, you  
> cannot compare numbers like `product[price > 20]`. Read the values and  
> compare them in Python, as in Step 5.

**Try it:** Find the product with `id="7"`. What does `find` return?  
Write an `if` that prints `Not found` in this case.


## Step 8: Read XML from a string

Sometimes XML does not come from a file, but as a string, for example from  
a web service. Then we use `ET.fromstring`. It returns the root element  
directly.

```python
import xml.etree.ElementTree as ET

data = '''
<weather city="Bratislava">
    <temperature unit="C">4.5</temperature>
    <condition>cloudy</condition>
</weather>
'''

root = ET.fromstring(data)

city = root.get('city')
temp = float(root.findtext('temperature'))
unit = root.find('temperature').get('unit')
condition = root.findtext('condition')

print(f'{city}: {temp} °{unit}, {condition}')
```

```
$ python from_string.py
Bratislava: 4.5 °C, cloudy
```

Note the difference:

- `ET.parse(file)` returns a **tree**; we call `getroot()` on it.  
- `ET.fromstring(text)` returns the **root element** right away.


## Step 9: Change the data and save it

We can change the tree and write it back to a file. Let us:

1. raise all prices by 10 %,  
2. add a new element `<instock>` to every product,  
3. remove products with fewer than 100 pieces,  
4. save the result to a new file.

```python
import xml.etree.ElementTree as ET

tree = ET.parse('data/products.xml')
root = tree.getroot()

for product in root.findall('product'):

    price_element = product.find('price')
    new_price = float(price_element.text) * 1.10
    price_element.text = f'{new_price:.2f}'

    quantity = int(product.findtext('quantity'))

    instock = ET.SubElement(product, 'instock')
    instock.text = 'yes' if quantity > 0 else 'no'

    if quantity < 100:
        root.remove(product)

ET.indent(tree, space='    ')
tree.write('products_new.xml', encoding='utf-8', xml_declaration=True)

print('Saved products_new.xml')
```

The new parts:

```python
price_element.text = f'{new_price:.2f}'
```

We change an element by assigning to its `text`. It must be a **string**,  
so we format the number first.

```python
instock = ET.SubElement(product, 'instock')
```

`ET.SubElement(parent, tag)` creates a new element and adds it as the last  
child of `parent`.

```python
root.remove(product)
```

`remove` deletes a child from its parent. Notice that we loop over  
`root.findall('product')`, which is a separate list. Removing elements  
from `root` while looping directly over `root` itself would skip some  
elements, the same problem as removing items from a list while looping  
over it.

```python
ET.indent(tree, space='    ')
tree.write('products_new.xml', encoding='utf-8', xml_declaration=True)
```

`ET.indent` adds line breaks and indentation, so the file is nice to read.  
`tree.write` saves the tree. With `xml_declaration=True`, the  
`<?xml ...?>` line is written at the top.

Open `products_new.xml`. It has four products, new prices, and an  
`<instock>` element in each one:

```xml
<?xml version='1.0' encoding='utf-8'?>
<products>
    <product>
        <id>2</id>
        <name>Product 2</name>
        <price>23.09</price>
        <quantity>130</quantity>
        <instock>yes</instock>
    </product>
    ...
```

To change an **attribute**, use `set`:

```python
product.set('id', '10')
```

> **Watch out:** Always write to a **new** file while you are testing.  
> If your program has a bug, you still have the original data.


## Step 10: Create XML from Python data

Now the other direction: we have data in Python and want to produce an XML  
file. Let us use the cities from the SQLite lesson.

```python
import xml.etree.ElementTree as ET

cities = [
    ('Bratislava', 'Slovakia', 432000),
    ('Budapest', 'Hungary', 1759000),
    ('Prague', 'Czechia', 1280000),
    ('Warsaw', 'Poland', 1748000),
    ('Berlin', 'Germany', 3671000),
]

root = ET.Element('cities')

for i, (name, country, population) in enumerate(cities, start=1):

    city = ET.SubElement(root, 'city', id=str(i))

    ET.SubElement(city, 'name').text = name
    ET.SubElement(city, 'country').text = country
    ET.SubElement(city, 'population').text = str(population)

tree = ET.ElementTree(root)
ET.indent(tree, space='    ')
tree.write('cities.xml', encoding='utf-8', xml_declaration=True)

print(ET.tostring(root, encoding='unicode'))
```

Step by step:

- `ET.Element('cities')` creates the root element. It has no parent,  
  so we use `Element`, not `SubElement`.  
- `ET.SubElement(root, 'city', id=str(i))` creates a child and gives it  
  an attribute `id`. Attribute values must be strings, so we use `str(i)`.  
- `ET.SubElement(city, 'name').text = name` creates an element and sets  
  its text in one line.  
- `ET.ElementTree(root)` wraps the root in a tree, so we can `write` it  
  to a file.  
- `ET.tostring` gives us the XML as a string, which is handy for printing.

The file `cities.xml` starts like this:

```xml
<?xml version='1.0' encoding='utf-8'?>
<cities>
    <city id="1">
        <name>Bratislava</name>
        <country>Slovakia</country>
        <population>432000</population>
    </city>
    ...
```

ElementTree also takes care of special characters. If a name contains `&`  
or `<`, it is written as `&amp;` or `&lt;` automatically.

**Try it:** Add a city named `Rock & Roll Town` and look at the file.


## Step 11: Convert XML to CSV and JSON

A very common real-world task is converting data from one format to  
another. CSV opens in Excel, JSON is used by most web services. Python can  
write both with its standard library.

```python
import csv
import json
import xml.etree.ElementTree as ET

root = ET.parse('data/products2.xml').getroot()

products = []

for product in root.findall('product'):
    products.append({
        'id': int(product.get('id')),
        'name': product.findtext('name'),
        'price': float(product.findtext('price')),
        'quantity': int(product.findtext('quantity')),
    })

with open('products.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.DictWriter(f, fieldnames=['id', 'name', 'price', 'quantity'])
    writer.writeheader()
    writer.writerows(products)

with open('products.json', 'w', encoding='utf-8') as f:
    json.dump(products, f, indent=4)

print(f'Converted {len(products)} products')
```

`products.csv`:

```
id,name,price,quantity
1,Product 1,10.99,30
2,Product 2,20.99,130
4,Product 4,24.59,350
5,Product 5,9.9,650
6,Product 6,45.0,290
```

`products.json` (beginning):

```json
[
    {
        "id": 1,
        "name": "Product 1",
        "price": 10.99,
        "quantity": 30
    },
```

The pattern is always the same: **XML → list of dictionaries → any other  
format**. Once your data is in plain Python, the hard part is done.


## Step 12: The minidom module

`minidom` reads XML into a **DOM** tree. The DOM is a standard, so the  
method names are the same as in other languages. If you ever write  
JavaScript for a web page, `getElementsByTagName` will look familiar.

```python
from xml.dom import minidom

doc = minidom.parse('data/products2.xml')
root = doc.documentElement

for product in root.getElementsByTagName('product'):

    product_id = product.getAttribute('id')
    name = product.getElementsByTagName('name')[0].firstChild.data
    price = product.getElementsByTagName('price')[0].firstChild.data
    quantity = product.getElementsByTagName('quantity')[0].firstChild.data

    print(product_id, name, price, quantity)
```

```
$ python dom.py
1 Product 1 10.99 30
2 Product 2 20.99 130
4 Product 4 24.59 350
5 Product 5 9.9 650
6 Product 6 45 290
```

Compare the way we get the name:

```python
# ElementTree
name = product.findtext('name')

# minidom
name = product.getElementsByTagName('name')[0].firstChild.data
```

In the DOM, the text inside an element is a separate **node**: the first  
child of the element. That is why we need `firstChild.data`. And  
`getElementsByTagName` always returns a list, so we need `[0]`. The DOM  
code is longer, which is the main reason most Python programmers prefer  
ElementTree.

### Pretty printing

One thing `minidom` is still often used for is making ugly, one-line XML  
readable:

```python
from xml.dom import minidom

ugly = '<order><item>pen</item><item>paper</item></order>'

doc = minidom.parseString(ugly)
print(doc.toprettyxml(indent='    '))
```

```
<?xml version="1.0" ?>
<order>
    <item>pen</item>
    <item>paper</item>
</order>
```


## Step 13: SAX — reading huge files piece by piece

`ElementTree` and `minidom` load the **whole** file into memory. For a  
file of a few megabytes, that is no problem. But some XML files are huge,  
for example a full export of Wikipedia has tens of gigabytes. They do not  
fit into memory.

**SAX** (Simple API for XML) works differently. It reads the file from  
start to end and, at each important point, **calls a method that we  
write**:

| When SAX sees... | it calls |
|------------------|----------|
| a start tag `<price>` | `startElement(name, attrs)` |
| text `10.99` | `characters(content)` |
| an end tag `</price>` | `endElement(name)` |

We never have the whole tree. We only see one event at a time, so we must  
remember what we need ourselves. This style is called **event-driven**  
programming.

```python
import xml.sax


class ProductHandler(xml.sax.ContentHandler):

    def __init__(self):
        super().__init__()
        self.text = ''
        self.product = {}
        self.total_quantity = 0

    def startElement(self, name, attrs):
        self.text = ''

        if name == 'product':
            self.product = {'id': attrs.get('id')}

    def characters(self, content):
        self.text += content

    def endElement(self, name):

        if name in ('name', 'price', 'quantity'):
            self.product[name] = self.text.strip()

        elif name == 'product':
            print(f"ID: {self.product['id']}, Name: {self.product['name']}, "
                  f"Price: {self.product['price']}, Quantity: {self.product['quantity']}")
            self.total_quantity += int(self.product['quantity'])


handler = ProductHandler()
xml.sax.parse('data/products2.xml', handler)

print(f'Total quantity: {handler.total_quantity}')
```

```
$ python sax_products.py
ID: 1, Name: Product 1, Price: 10.99, Quantity: 30
ID: 2, Name: Product 2, Price: 20.99, Quantity: 130
ID: 4, Name: Product 4, Price: 24.59, Quantity: 350
ID: 5, Name: Product 5, Price: 9.9, Quantity: 650
ID: 6, Name: Product 6, Price: 45, Quantity: 290
Total quantity: 1450
```

Let us follow what happens for one product:

1. `<product id="1">` → `startElement` creates a new dictionary with the id.  
2. `<name>` → `startElement` clears `self.text`.  
3. `Product 1` → `characters` adds the text to `self.text`.  
4. `</name>` → `endElement` stores `self.text` under the key `'name'`.  
5. The same happens for `price` and `quantity`.  
6. `</product>` → `endElement` prints the product and adds its quantity  
   to the total.

Two important details:

- `characters` may be called **several times** for one piece of text  
  (for example, `Product` and ` 1` separately). That is why we **add**  
  to `self.text` with `+=` instead of replacing it, and only use the text  
  in `endElement`.  
- The spaces and line breaks between tags are also text. We remove them  
  with `strip()`.

SAX code is longer and harder to write than ElementTree code. Use it only  
when a file is really too big. (For such cases, there is also a middle way:  
`ET.iterparse`, which reads a file piece by piece but still gives you  
ElementTree elements.)

**Try it:** Change the handler so that it prints only products with a  
price above 20.


## Third-party libraries

These libraries are not part of Python and must be installed with `pip`.

**lxml** (`pip install lxml`) has almost the same interface as  
ElementTree, so what you learned here works there too. It is much faster,  
supports full XPath, and can check whether a file follows a given  
structure (a *schema*). It is the standard choice for professional XML work.

```python
from lxml import etree

root = etree.parse('data/products.xml').getroot()

names = root.xpath('//product[price > 20]/name/text()')
print(names)    # ['Product 2', 'Product 4', 'Product 6']
```

Here, full XPath lets us compare numbers right in the search, which  
ElementTree cannot do.

**xmltodict** (`pip install xmltodict`) turns XML into nested dictionaries.  
It is convenient for quick scripts:

```python
import xmltodict

with open('data/products2.xml', encoding='utf-8') as f:
    data = xmltodict.parse(f.read())

first = data['products']['product'][0]
print(first['@id'], first['name'], first['price']['#text'])    # 1 Product 1 10.99
```

Attributes get a `@` before their name, and when an element has both  
attributes and text, the text is stored under `'#text'`.

**BeautifulSoup** (`pip install beautifulsoup4`) is made mainly for HTML  
web pages, which are often not well-formed. It can read XML too (with  
`lxml` installed), but for real XML files, ElementTree or lxml is the  
better choice.


## A note on security

XML files from **untrusted** sources (for example, uploaded by users of  
your website) can be crafted to attack the program that reads them, for  
example by making it use huge amounts of memory. For files you created  
yourself, this is not a concern. For untrusted data, use the  
`defusedxml` package (`pip install defusedxml`), which has the same  
interface but blocks these attacks:

```python
import defusedxml.ElementTree as ET
```


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ParseError: mismatched tag` | A tag is not closed, or tags are nested wrongly | Check the line and column in the message |
| `ParseError: junk after document element` | More than one root element | Wrap everything in one root element |
| `ParseError: not well-formed (invalid token)` | A `&` or `<` in text | Write `&amp;` and `&lt;` |
| `AttributeError: 'NoneType' object has no attribute 'text'` | `find` found nothing | Check the tag name (it is case-sensitive), or use `findtext` |
| `'10.99' * 2` gives `'10.9910.99'` | XML text is always a string | Convert with `float()` or `int()` |
| `TypeError: cannot serialize 10.99` | Assigning a number to `.text` or an attribute | Convert with `str()` first |
| `findall('price')` returns `[]` | `price` is not a direct child of the current element | Use `.//price` or `product/price` |
| Some elements are skipped when removing | Removing while looping over the same element | Loop over `findall(...)` instead |


## Summary

- XML stores data as a **tree** of nested elements. Elements have a tag,  
  can have text, attributes, and children. There is exactly one root.  
- `ET.parse(file).getroot()` and `ET.fromstring(text)` load XML.  
- `find`, `findall`, and `findtext` search for children; simple paths like  
  `.//price` and `product[@id='4']` search deeper.  
- `.text` gives the text, `.get('name')` gives an attribute. Both are  
  **strings**; convert them to numbers before computing.  
- Change the tree with `.text = ...`, `.set()`, `SubElement`, and  
  `remove`; save it with `ET.indent` and `tree.write`.  
- Build new XML with `Element` and `SubElement`.  
- A good pattern: XML → list of dictionaries → work in Python → any format.  
- `minidom` follows the DOM standard; SAX reads huge files event by event.


## Exercises

1. **Report.** Print a table of all products in `products.xml`, sorted by  
   quantity, from the largest. Add a line with the total quantity.  
2. **Missing id.** The ids in `products.xml` are 1, 2, 4, 5, 6. Write a  
   program that finds and prints the missing ids.  
3. **Price list.** Create a new XML file `pricelist.xml` that contains  
   only the name and price of each product, with the price as an attribute:  
   `<item price="10.99">Product 1</item>`.  
4. **From SQLite to XML.** Read all cities from the `cities.db` database  
   from the SQLite lesson and save them to an XML file.  
5. **From XML to SQLite.** Read `products2.xml` and insert all products  
   into a new SQLite table `products`. Use `executemany` and placeholders.  
6. **Sale.** Ask the user for a product id with `input()`. Reduce the price  
   of that product by 20 % and save the result to a new file. Print  
   `Not found` if there is no product with that id.  
7. **Your own format.** Design an XML file for a small library: books with  
   a title, an author, a year, and an `isbn` attribute. Write it by hand  
   with at least four books, then write a program that prints all books  
   published after 2000.
