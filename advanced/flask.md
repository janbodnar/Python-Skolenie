# Web applications with Flask

In the web server lesson, we wrote a server with Python's built-in  
`http.server` module. It worked, but we had to do everything by hand: check  
every path with `if`, read the request body, build HTML strings, escape user  
data, and set headers. In this lesson we use **Flask**, a *web framework*  
that does all of this for us. We go step by step and build a small web  
application with pages, templates, forms, a database, and a JSON API.

**What you will learn**

- how to install Flask and run an application  
- how to connect addresses (routes) to Python functions  
- how to read parameters from the address and from forms  
- how to build HTML pages with templates  
- how to serve CSS files and images  
- how to return JSON and build a small API  
- how to use an SQLite database in a web application  
- how to structure and configure a bigger application  
- how to test an application

**What you should already know**

- functions, dictionaries, and lists  
- the web server lesson: routes, status codes, GET and POST, forms  
- the SQLite lesson, and the JSON lesson  
- a little HTML: `<h1>`, `<p>`, `<a>`, `<ul>`, `<form>`, `<input>`


## What is Flask?

**Flask** is a *micro web framework* for Python. *Micro* does not mean that  
it is a toy: big websites use it. It means that Flask itself is small. It  
gives you the essentials (routing, requests and responses, templates), and  
everything else (forms, databases, logins) is added with **extensions** only  
when you need it.

Compare the same page in both ways. With `http.server`:

```python
class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == '/hello':
            self.send_response(200)
            self.send_header('Content-Type', 'text/html; charset=utf-8')
            self.end_headers()
            self.wfile.write('<p>Hello!</p>'.encode('utf-8'))
```

With Flask:

```python
@app.route('/hello')
def hello():
    return '<p>Hello!</p>'
```

Flask does the status code, the headers, the encoding, and the routing. We  
only write what is special for our page.


## Installing Flask

### A virtual environment

Flask and its extensions are extra packages. It is good practice to install  
them into a **virtual environment**: a separate place for the packages of one  
project, so that different projects do not get in each other's way.

Create a folder for the project, open a terminal in it, and run:

```
$ python -m venv .venv
```

This creates a folder `.venv` with a private copy of Python. Now  
**activate** it:

```
$ source .venv/bin/activate          # Linux, macOS
> .venv\Scripts\activate             # Windows
```

The prompt now starts with `(.venv)`. Everything you install with `pip` goes  
into this environment. Do this every time you open a new terminal for the  
project. (VS Code and PyCharm can do it for you automatically.)

### Install Flask

```
(.venv) $ pip install flask
(.venv) $ flask --version
Python 3.13.1
Flask 3.1.3
Werkzeug 3.1.9
```

Your version numbers may be different. This lesson needs Flask 3 or newer.


## Step 1: Your first application

**File: `app.py`**

```python
from flask import Flask

app = Flask(__name__)


@app.route('/')
def index():
    return 'Ahoj, Flask!'
```

Start it in the terminal, in the project folder:

```
(.venv) $ flask run
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
```

Open `http://127.0.0.1:5000` in your browser. You see `Ahoj, Flask!`. Stop  
the server with `Ctrl+C`.

Only five lines of code. Let us look at them.

```python
from flask import Flask

app = Flask(__name__)
```

We create the **application object**. `__name__` is the name of the current  
module; Flask uses it to find the folders with templates and static files  
next to this file. Always write it like this.

```python
@app.route('/')
def index():
    return 'Ahoj, Flask!'
```

`@app.route('/')` is a **decorator**: a line starting with `@` above a  
function. It tells Flask: *when a request for the path `/` comes, call this  
function*. The function is called a **view function**. What it returns is  
sent to the browser. Flask creates the status code `200`, the headers, and  
the encoding for us.

### How Flask finds your application

The command `flask run` looks for a file called `app.py` (or `wsgi.py`) in  
the current folder. If your file has a different name, tell Flask with  
`--app`:

```
(.venv) $ flask --app hello run
```

This runs the application from `hello.py`. Note that `--app` comes  
**before** `run`.

### Debug mode

During development, always start Flask in **debug mode**:

```
(.venv) $ flask run --debug
```

Debug mode does two great things:

- **Automatic reload.** When you save a change in the code, the server  
  restarts by itself. (In the web server lesson, we had to restart it by  
  hand every time.)  
- **Error pages.** When your code crashes, the browser shows the error with  
  the full traceback, and you can even inspect the variables.

> **Watch out:** Never use debug mode on a server that other people can  
> reach. The interactive error page lets anyone who sees it run Python code  
> on your computer.

### Running with python

You can also start the application with `python app.py`, if you add these  
lines at the end of the file:

```python
if __name__ == '__main__':
    app.run(debug=True)
```

Both ways work. In this lesson we use `flask run --debug`.

**Try it:** Change the text, save the file, and reload the page in the  
browser. Thanks to debug mode, you see the change without restarting.


## Step 2: Routes and variables in the address

A real application has many pages. Every page is a function with its own  
route.

**File: `app.py`**

```python
from flask import Flask
from markupsafe import escape

app = Flask(__name__)


@app.route('/')
def index():
    return '''
        <h1>Home</h1>
        <ul>
            <li><a href="/about">About</a></li>
            <li><a href="/hello/Anna">Hello, Anna</a></li>
            <li><a href="/square/12">Square of 12</a></li>
            <li><a href="/info">Info as JSON</a></li>
        </ul>
    '''


@app.route('/about')
def about():
    return '<p>This application is written in Python with Flask.</p>'


@app.route('/hello/<name>')
def hello(name):
    return f'<p>Hello, {escape(name)}!</p>'


@app.route('/square/<int:number>')
def square(number):
    return f'<p>{number} × {number} = {number * number}</p>'


@app.route('/info')
def info():
    return {'framework': 'Flask', 'language': 'Python', 'fun': True}


@app.route('/teapot')
def teapot():
    return "<p>I'm a teapot.</p>", 418
```

Run it with `flask run --debug` and click through the links. Try also  
`/hello/Peter`, `/square/abc`, and `/nothing`.

### Variables in the address

```python
@app.route('/hello/<name>')
def hello(name):
```

`<name>` is a **variable part** of the address. For `/hello/Anna`, Flask  
calls `hello(name='Anna')`. The name in the angle brackets must be the same  
as the name of the function parameter.

```python
        return f'<p>Hello, {escape(name)}!</p>'
```

The name comes from the user, so we **escape** it, exactly as with  
`html.escape` in the web server lesson. Try  
`/hello/<b>Peter` with and without `escape`: without it, the name is shown in  
bold, because the browser treats `<b>` as HTML. (We cannot write `</b>` in  
the address, because the `/` would split the path.) (In Step 4, templates will  
do the escaping automatically.)

```python
@app.route('/square/<int:number>')
```

`<int:number>` is a variable with a **converter**: it accepts only whole  
numbers, and Flask gives it to the function already converted to `int`. For  
`/square/abc`, Flask answers `404 Not Found` automatically. The converters  
are:

| Converter | Accepts | Example |
|-----------|---------|---------|
| `string` (default) | any text without `/` | `/hello/<name>` |
| `int` | positive whole numbers | `/users/<int:user_id>` |
| `float` | positive decimal numbers | `/price/<float:amount>` |
| `path` | like `string`, but also with `/` | `/files/<path:filename>` |

### What a view function can return

| Return value | Result |
|--------------|--------|
| a string | an HTML page with status `200` |
| a dictionary or a list | **JSON** with status `200` |
| a tuple `(content, status)` | the content with that status code, e.g. `418` |
| a tuple `(content, status, headers)` | also with extra headers |

Look at `/info`: we returned a dictionary, and Flask turned it into JSON and  
set the `Content-Type` header to `application/json`. And `/teapot` answers  
with the status code `418` ("I'm a teapot"), a joke code that really exists.

**Try it:** Add a route `/add/<int:a>/<int:b>` that shows the sum of two  
numbers.


## Step 3: Query parameters

In the address `/greet?name=Anna&times=3`, the part after `?` is the **query  
string**. In Flask, we read it from `request.args`, which works like a  
dictionary.

**File: `app.py`**

```python
from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)


@app.route('/greet')
def greet():

    name = request.args.get('name', 'Guest')
    times = request.args.get('times', 1, type=int)

    if not 1 <= times <= 10:
        return '<p>times must be from 1 to 10</p>', 400

    return f'<p>Hello, {escape(name)}!</p>' * times
```

Try these addresses:

- `http://127.0.0.1:5000/greet`  
- `http://127.0.0.1:5000/greet?name=Anna`  
- `http://127.0.0.1:5000/greet?name=Anna&times=3`  
- `http://127.0.0.1:5000/greet?times=50`  
- `http://127.0.0.1:5000/greet?times=abc`

```python
    name = request.args.get('name', 'Guest')
```

`request` is a special object that contains everything about the current  
request. We import it from `flask`. `request.args.get('name', 'Guest')`  
returns the value of the `name` parameter, or `'Guest'` if it is missing.

```python
    times = request.args.get('times', 1, type=int)
```

Parameters always arrive as text. With `type=int`, Flask converts the value  
to a number. If the conversion fails (`times=abc`), we get the default value  
`1`, so the program does not crash.

Compare this with the web server lesson, where we needed `urlparse`,  
`parse_qs`, `[0]`, and `isdigit()` for the same thing.

> **Note:** Use `request.args.get('name')`, not `request.args['name']`.  
> With square brackets, a missing parameter causes the error  
> `400 Bad Request`.

**Try it:** Add a parameter `lang`. For `lang=sk`, greet with `Ahoj`  
instead of `Hello`.


## Step 4: Templates

Writing HTML in Python strings quickly becomes messy. Flask uses  
**templates**: HTML files with places where Python data is filled in. The  
template language is called **Jinja**.

Templates are stored in a folder called `templates`, next to `app.py`. The  
project now looks like this:

```
app.py
templates/
    base.html
    index.html
    movies.html
```

**File: `app.py`**

```python
import random
from flask import Flask, render_template

app = Flask(__name__)

MOVIES = [
    {'title': 'Toy Story', 'year': 1995, 'genre': 'animation'},
    {'title': 'The Raid', 'year': 2011, 'genre': 'action'},
    {'title': 'Hero', 'year': 2002, 'genre': 'wuxia'},
    {'title': 'Ip Man', 'year': 2008, 'genre': 'martial arts'},
    {'title': 'Kung Fu Panda', 'year': 2008, 'genre': 'animation'},
]


@app.route('/')
def index():
    return render_template('index.html', name='Anna')


@app.route('/movies')
def movies():
    return render_template('movies.html', movies=MOVIES)


@app.route('/movies/random')
def random_movie():
    movie = random.choice(MOVIES)
    return render_template('movies.html', movies=[movie], title='A random movie')
```

**File: `templates/base.html`**

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>{% block title %}My Flask app{% endblock %}</title>
</head>
<body>
    <nav>
        <a href="{{ url_for('index') }}">Home</a> |
        <a href="{{ url_for('movies') }}">Movies</a> |
        <a href="{{ url_for('random_movie') }}">Random movie</a>
    </nav>

    <main>
        {% block content %}{% endblock %}
    </main>
</body>
</html>
```

**File: `templates/index.html`**

```html
{% extends 'base.html' %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Welcome, {{ name }}!</h1>
    <p>This page was made from a template.</p>
{% endblock %}
```

**File: `templates/movies.html`**

```html
{% extends 'base.html' %}

{% block title %}Movies{% endblock %}

{% block content %}
    <h1>{{ title or 'All movies' }}</h1>

    {% if movies %}
        <p>{{ movies|length }} movie(s):</p>
        <ul>
        {% for movie in movies %}
            <li>
                <b>{{ movie.title }}</b> ({{ movie.year }}), {{ movie.genre }}
                {% if movie.year < 2000 %}<i>— a classic!</i>{% endif %}
            </li>
        {% endfor %}
        </ul>
    {% else %}
        <p>No movies.</p>
    {% endif %}
{% endblock %}
```

Open `/`, `/movies`, and reload `/movies/random` a few times.

### Rendering a template

```python
    return render_template('movies.html', movies=MOVIES)
```

`render_template` finds the file in the `templates` folder, fills in the  
data, and returns the finished HTML. The **keyword arguments** become  
variables in the template: here, the template gets a variable `movies`.

### The Jinja language

Jinja has two kinds of tags:

| Tag | Meaning | Example |
|-----|---------|---------|
| `{{ ... }}` | **print** a value | `{{ name }}`, `{{ movie.title }}` |
| `{% ... %}` | **control**: conditions, loops, blocks | `{% for movie in movies %}` ... `{% endfor %}` |

Some things to notice:

- Loops and conditions look like Python, but each one must be **closed**:  
  `{% endfor %}`, `{% endif %}`.  
- `movie.title` works for dictionary keys too; `movie['title']` also works.  
- `{{ movies|length }}` uses a **filter**: `length` is like `len()`.  
  Other useful filters: `upper`, `lower`, `title`, `round`, `default`. For  
  example `{{ price|round(2) }}`.  
- `{{ title or 'All movies' }}` — `title` is not given on the `/movies` page,  
  so Jinja uses `'All movies'`.

### Automatic escaping

Jinja **escapes all values automatically**. If `name` were  
`<b>Anna</b>`, the page would show the tags as text, not bold text. So in  
templates, we do not need `escape()` any more. This is one of the most  
important safety features of Flask.

### Template inheritance

Every page of a website has the same frame: the `<head>`, the menu, maybe a  
footer. We do not want to copy it into every file. So we write it once, in  
`base.html`, and mark the places that change with **blocks**:

```html
    <title>{% block title %}My Flask app{% endblock %}</title>
    ...
        {% block content %}{% endblock %}
```

Other templates **extend** the base and fill in the blocks:

```html
{% extends 'base.html' %}

{% block content %}
    ...
{% endblock %}
```

When we change the menu in `base.html`, all pages change.

### Links with `url_for`

```html
        <a href="{{ url_for('movies') }}">Movies</a>
```

`url_for('movies')` builds the address of the view function `movies`, here  
`/movies`. Why not just write `href="/movies"`? If you ever change the  
route, for example to `/films`, all `url_for` links update automatically.  
Note that `url_for` takes the **name of the function**, not the address.

With variables: `url_for('hello', name='Anna')` gives `/hello/Anna`.

**Try it:** Add a page `/movies/<int:year>` that shows only the movies from  
that year, using the same `movies.html` template.


## Step 5: Static files: CSS and images

Files that do not change, like CSS styles, images, and JavaScript, are  
called **static files**. Flask serves them from a folder called `static`.

```
app.py
static/
    style.css
templates/
    ...
```

**File: `static/style.css`**

```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 0 20px;
    background-color: #fafafa;
}

nav {
    padding: 12px 0;
    border-bottom: 2px solid #4a7ebb;
}

nav a {
    color: #4a7ebb;
    text-decoration: none;
    margin-right: 8px;
}

h1 {
    color: #333333;
}
```

In `base.html`, add a link to the style sheet inside `<head>`:

```html
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
```

`url_for('static', filename='style.css')` gives `/static/style.css`. Reload  
the page: it has a new look.

Images work the same way. Put a picture into `static/images/` and show it  
in a template:

```html
<img src="{{ url_for('static', filename='images/logo.png') }}" alt="Logo">
```

> **Note:** Browsers keep CSS files in a cache. If your change does not  
> appear, reload the page with `Ctrl+F5` (or `Cmd+Shift+R` on a Mac).


## Step 6: A JSON API

In the web server lesson, we wrote an API for products in about 60 lines.  
Here it is with Flask. Put `products.json` from the JSON lesson into a  
`data` folder.

**File: `app.py`**

```python
import json
from pathlib import Path
from flask import Flask, abort, request

app = Flask(__name__)

DATA_FILE = Path(__file__).parent / 'data' / 'products.json'

with open(DATA_FILE, encoding='utf-8') as f:
    PRODUCTS = json.load(f)


@app.route('/api/products')
def products():

    max_price = request.args.get('max_price', type=float)

    if max_price is None:
        return PRODUCTS

    return [p for p in PRODUCTS if p['price'] <= max_price]


@app.route('/api/products/<int:product_id>')
def product(product_id):

    for p in PRODUCTS:
        if p['id'] == product_id:
            return p

    abort(404)


@app.errorhandler(404)
def not_found(error):
    return {'error': 'not found'}, 404
```

Try `/api/products`, `/api/products?max_price=20`, `/api/products/4`, and  
`/api/products/3`.

Some new things:

```python
DATA_FILE = Path(__file__).parent / 'data' / 'products.json'
```

`__file__` is the path of the current Python file. So `DATA_FILE` is the  
`data/products.json` next to `app.py`, no matter from which folder you start  
the server. With just `'data/products.json'`, it would work only when the  
terminal is in the project folder.

```python
    max_price = request.args.get('max_price', type=float)
```

Without a default, `get` returns `None` when the parameter is missing, or  
when it is not a valid number.

```python
    abort(404)
```

`abort` stops the view function immediately and answers with the given  
status code.

```python
@app.errorhandler(404)
def not_found(error):
    return {'error': 'not found'}, 404
```

An **error handler** decides what to send for an error. Without it, Flask  
sends a simple HTML page. Our API should always answer in JSON, so we  
return a dictionary. This handler is used for **every** 404: for `abort(404)`  
and also for addresses that do not exist at all.

You can use this API with `requests`, exactly like in the JSON lesson:

```python
import requests

products = requests.get('http://127.0.0.1:5000/api/products',
                        params={'max_price': 20}, timeout=5).json()
print(products)
```

> **Note:** Instead of returning a dictionary, older code often uses  
> `jsonify(data)`. It does the same; returning a dictionary or a list is  
> just shorter.


## Step 7: Error pages

For a normal website, error pages should be HTML pages that look like the  
rest of the site. We go back to the movies application from Step 4 and add a  
page for each movie, and a nice 404 page.

**File: `app.py`**

```python
import random
from flask import Flask, abort, render_template

app = Flask(__name__)

MOVIES = [
    {'title': 'Toy Story', 'year': 1995, 'genre': 'animation'},
    {'title': 'The Raid', 'year': 2011, 'genre': 'action'},
    {'title': 'Hero', 'year': 2002, 'genre': 'wuxia'},
    {'title': 'Ip Man', 'year': 2008, 'genre': 'martial arts'},
    {'title': 'Kung Fu Panda', 'year': 2008, 'genre': 'animation'},
]


@app.route('/')
def index():
    return render_template('index.html', name='Anna')


@app.route('/movies')
def movies():
    return render_template('movies.html', movies=MOVIES)


@app.route('/movies/random')
def random_movie():
    movie = random.choice(MOVIES)
    return render_template('movies.html', movies=[movie], title='A random movie')


@app.route('/movies/<int:number>')
def movie_detail(number):

    if not 1 <= number <= len(MOVIES):
        abort(404)

    return render_template('movie.html', movie=MOVIES[number - 1], number=number)


@app.errorhandler(404)
def page_not_found(error):
    return render_template('404.html'), 404
```

**File: `templates/movie.html`**

```html
{% extends 'base.html' %}

{% block title %}{{ movie.title }}{% endblock %}

{% block content %}
    <h1>{{ movie.title }}</h1>
    <p>Year: {{ movie.year }}</p>
    <p>Genre: {{ movie.genre }}</p>
    <p><a href="{{ url_for('movie_detail', number=number + 1) }}">Next movie</a></p>
{% endblock %}
```

**File: `templates/404.html`**

```html
{% extends 'base.html' %}

{% block title %}Page not found{% endblock %}

{% block content %}
    <h1>Page not found</h1>
    <p>Sorry, this page does not exist.</p>
    <p><a href="{{ url_for('index') }}">Back to the home page</a></p>
{% endblock %}
```

Open `/movies/1` and click *Next movie* until you reach the end. After the  
last movie, you get our 404 page, with the menu and the style of the  
website.

- We number the movies from 1 for the users, but list indexes start at 0,  
  so we use `MOVIES[number - 1]`.  
- `url_for('movie_detail', number=number + 1)` builds the address of the  
  next movie: the variable part of the route is filled from the keyword  
  argument.  
- The error handler returns a **tuple**: the page and the status code. Without  
  `, 404`, the error page would be sent with status `200`, and programs  
  (and search engines) would think the page exists.

**Try it:** In `movies.html`, make each title a link to its detail page.  
Hint: `{% for movie in movies %}` has a counter `loop.index`, which starts  
at 1.


## Step 8: Forms

Now users will send us data. We build a registration form. The same address  
`/register` shows the form (GET) and processes it (POST).

**File: `app.py`**

```python
from flask import Flask, flash, redirect, render_template, request, url_for

app = Flask(__name__)
app.config['SECRET_KEY'] = 'change-me-to-something-random'

OCCUPATIONS = ['student', 'teacher', 'programmer', 'driver', 'other']


@app.route('/')
def index():
    return render_template('index.html', name='visitor')


@app.route('/register', methods=['GET', 'POST'])
def register():

    if request.method == 'GET':
        return render_template('register.html', form={}, errors=[],
                               occupations=OCCUPATIONS)

    form = request.form
    errors = []

    first_name = form.get('first_name', '').strip()
    last_name = form.get('last_name', '').strip()
    occupation = form.get('occupation', '')

    if not first_name:
        errors.append('First name is required.')
    if not last_name:
        errors.append('Last name is required.')
    if len(first_name) > 50 or len(last_name) > 50:
        errors.append('Names can have at most 50 characters.')
    if occupation not in OCCUPATIONS:
        errors.append('Choose an occupation from the list.')

    if errors:
        return render_template('register.html', form=form, errors=errors,
                               occupations=OCCUPATIONS), 400

    flash(f'Thank you, {first_name} {last_name}! You are registered as a {occupation}.')
    return redirect(url_for('index'))
```

**File: `templates/register.html`**

```html
{% extends 'base.html' %}

{% block title %}Register{% endblock %}

{% block content %}
    <h1>Register</h1>

    {% if errors %}
        <ul class="errors">
        {% for error in errors %}
            <li>{{ error }}</li>
        {% endfor %}
        </ul>
    {% endif %}

    <form method="post" action="{{ url_for('register') }}">
        <p>
            <label for="first_name">First name:</label><br>
            <input id="first_name" name="first_name" value="{{ form.get('first_name', '') }}" maxlength="50" required>
        </p>
        <p>
            <label for="last_name">Last name:</label><br>
            <input id="last_name" name="last_name" value="{{ form.get('last_name', '') }}" maxlength="50" required>
        </p>
        <p>
            <label for="occupation">Occupation:</label><br>
            <select id="occupation" name="occupation">
            {% for occ in occupations %}
                <option value="{{ occ }}" {% if form.get('occupation') == occ %}selected{% endif %}>{{ occ }}</option>
            {% endfor %}
            </select>
        </p>
        <button type="submit">Register</button>
    </form>
{% endblock %}
```

To show the message after the registration, the base template needs one  
more part. Here is the complete `base.html` with the CSS link from Step 5  
and the new messages part:

**File: `templates/base.html`**

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>{% block title %}My Flask app{% endblock %}</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
    <nav>
        <a href="{{ url_for('index') }}">Home</a>
        {% block nav %}{% endblock %}
    </nav>

    {% for message in get_flashed_messages() %}
        <p class="message">{{ message }}</p>
    {% endfor %}

    <main>
        {% block content %}{% endblock %}
    </main>
</body>
</html>
```

(The menu now contains only *Home*, because the movie pages do not exist in  
this application. Pages can add their own links in the `nav` block.)

Add these styles to `static/style.css`:

```css
.message {
    background-color: #e3f2e1;
    border-left: 4px solid #4caf50;
    padding: 8px 12px;
}

.errors {
    color: #c62828;
}
```

Open `/register`, try to send the form with wrong data, and then with  
correct data.

Let us go through it.

```python
@app.route('/register', methods=['GET', 'POST'])
```

By default, a route accepts only `GET`. For a form, we must allow `POST`  
too. Without `methods=[...]`, sending the form gives `405 Method Not  
Allowed`.

```python
    if request.method == 'GET':
        return render_template('register.html', form={}, errors=[], ...)
```

`request.method` tells us which method was used. For `GET`, we show an empty  
form.

```python
    form = request.form
    first_name = form.get('first_name', '').strip()
```

For `POST`, the form data is in `request.form`. It works like `request.args`  
from Step 3. The keys are the `name` attributes of the `<input>` fields.

```python
    if occupation not in OCCUPATIONS:
        errors.append('Choose an occupation from the list.')
```

**Never trust the form.** The `required` and `maxlength` attributes in HTML  
only help honest users. Anybody can send any data to our server, for example  
with `requests`. So we check everything again on the server.

```python
        return render_template('register.html', form=form, errors=errors, ...), 400
```

If there are errors, we show the form again, with the error messages, and  
**with the values the user already typed** (`value="{{ form.get('first_name', '') }}"`),  
so they do not have to type everything again.

```python
    flash(f'Thank you, {first_name} {last_name}! ...')
    return redirect(url_for('index'))
```

After a successful POST, we **redirect** to another page: the  
Post/Redirect/Get pattern from the web server lesson. To show a message on  
the next page, we use `flash`. The message is stored until the next page is  
shown; the base template shows it with `get_flashed_messages()`.

```python
app.config['SECRET_KEY'] = 'change-me-to-something-random'
```

Flash messages are stored in the user's **session**, which is a signed  
cookie. Flask needs a **secret key** to sign it, so that users cannot change  
it. Without the key, `flash` raises an error. In Step 10 we will see how to  
keep the key out of the code.

**Try it:** Add an `email` field, and check that it contains an `@` and a  
dot after it. (You can use a regular expression from the regex lesson.)


## Step 9: An SQLite database

Data in a Python list disappears when the server stops. Let us store users  
in an SQLite database, as in the SQLite lesson.

First, create the database with a separate script. Run it once with  
`python init_db.py`.

**File: `init_db.py`**

```python
import sqlite3

con = sqlite3.connect('users.db')

with con:
    con.executescript('''
        DROP TABLE IF EXISTS users;
        CREATE TABLE users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            occupation TEXT NOT NULL
        );
        INSERT INTO users (name, occupation) VALUES
            ('John Doe', 'gardener'),
            ('Roger Doe', 'driver'),
            ('Paul Novak', 'teacher'),
            ('Lucia Smith', 'teacher'),
            ('John Williams', 'accountant'),
            ('Martin Bielik', 'programmer');
    ''')

con.close()

print('Database users.db created')
```

Remember from the SQLite lesson: `with con:` commits the changes, but it  
does **not** close the connection, so we close it ourselves.

**File: `app.py`**

```python
import sqlite3
from flask import Flask, abort, flash, redirect, render_template, request, url_for

app = Flask(__name__)
app.config['SECRET_KEY'] = 'change-me-to-something-random'

DATABASE = 'users.db'


def get_db():
    con = sqlite3.connect(DATABASE)
    con.row_factory = sqlite3.Row
    return con


@app.route('/')
def index():
    return redirect(url_for('users'))


@app.route('/users')
def users():

    con = get_db()
    rows = con.execute('SELECT * FROM users ORDER BY name').fetchall()
    con.close()

    return render_template('users.html', users=rows)


@app.route('/users/<int:user_id>')
def user_detail(user_id):

    con = get_db()
    user = con.execute('SELECT * FROM users WHERE id = ?', (user_id,)).fetchone()
    con.close()

    if user is None:
        abort(404)

    return render_template('user.html', user=user)


@app.route('/users/add', methods=['GET', 'POST'])
def add_user():

    if request.method == 'POST':

        name = request.form.get('name', '').strip()
        occupation = request.form.get('occupation', '').strip()

        if name and occupation:
            con = get_db()
            with con:
                con.execute('INSERT INTO users (name, occupation) VALUES (?, ?)',
                            (name, occupation))
            con.close()

            flash(f'User {name} was added.')
            return redirect(url_for('users'))

        flash('Please fill in both fields.')

    return render_template('add_user.html')


@app.route('/api/users')
def users_api():

    con = get_db()
    rows = con.execute('SELECT * FROM users ORDER BY id').fetchall()
    con.close()

    return [dict(row) for row in rows]
```

**File: `templates/users.html`**

```html
{% extends 'base.html' %}

{% block title %}Users{% endblock %}

{% block nav %}
    | <a href="{{ url_for('users') }}">Users</a>
    | <a href="{{ url_for('add_user') }}">Add user</a>
{% endblock %}

{% block content %}
    <h1>Users</h1>

    <table>
        <tr><th>ID</th><th>Name</th><th>Occupation</th></tr>
        {% for user in users %}
        <tr>
            <td>{{ user['id'] }}</td>
            <td><a href="{{ url_for('user_detail', user_id=user['id']) }}">{{ user['name'] }}</a></td>
            <td>{{ user['occupation'] }}</td>
        </tr>
        {% endfor %}
    </table>

    <p>{{ users|length }} users. Also available as <a href="{{ url_for('users_api') }}">JSON</a>.</p>
{% endblock %}
```

**File: `templates/user.html`**

```html
{% extends 'base.html' %}

{% block title %}{{ user['name'] }}{% endblock %}

{% block content %}
    <h1>{{ user['name'] }}</h1>
    <p>Occupation: {{ user['occupation'] }}</p>
    <p><a href="{{ url_for('users') }}">Back to all users</a></p>
{% endblock %}
```

**File: `templates/add_user.html`**

```html
{% extends 'base.html' %}

{% block title %}Add user{% endblock %}

{% block content %}
    <h1>Add user</h1>
    <form method="post">
        <p>Name: <input name="name" maxlength="100" required></p>
        <p>Occupation: <input name="occupation" maxlength="100" required></p>
        <button type="submit">Add</button>
    </form>
{% endblock %}
```

Run `python init_db.py` once, then `flask run --debug`, and open  
`http://127.0.0.1:5000`. The home page redirects to the list of users. Add a  
user, click on a name, and look at `/api/users`. Then stop and start the  
server: the new user is still there.

Some details:

```python
def get_db():
    con = sqlite3.connect(DATABASE)
    con.row_factory = sqlite3.Row
    return con
```

A helper function opens a connection. With `sqlite3.Row`, we can access the  
columns by name, both in Python and in templates: `user['name']`.

```python
    con = get_db()
    rows = con.execute('SELECT * FROM users ORDER BY name').fetchall()
    con.close()
```

Every request opens its own connection and closes it at the end. A web  
server can handle several requests at once, and each one should have its  
own connection.

`con.execute(...)` is a shortcut: it creates a cursor and runs the command  
in one step.

```python
    user = con.execute('SELECT * FROM users WHERE id = ?', (user_id,)).fetchone()
```

**Always use placeholders** (`?`) for values from the address or a form. In  
a web application, anyone on the internet can send you data, so SQL  
injection (see the SQLite lesson) is a real danger.

```python
    return [dict(row) for row in rows]
```

A `sqlite3.Row` cannot be turned into JSON directly, so we convert each row  
to a dictionary first.

```html
{% block nav %}
    | <a href="{{ url_for('users') }}">Users</a>
    ...
{% endblock %}
```

The `users.html` template adds its own links to the menu, using the `nav`  
block of `base.html`.

> **Note:** If you get `sqlite3.OperationalError: no such table: users`, you  
> forgot to run `init_db.py`, or you started the server from another folder.

**Try it:** Add a route `/users/<int:user_id>/delete` that accepts only  
`POST`, deletes the user, and redirects to the list. Add a small form with a  
*Delete* button to `user.html`.


## Step 10: Configuration and secrets

Typing `--debug` and other options every time is tiring, and the secret key  
should not be written in the code (code is shared and uploaded to GitHub).  
Flask can read settings from two files, if the `python-dotenv` package is  
installed:

```
(.venv) $ pip install python-dotenv
```

**File: `.flaskenv`** — settings for the `flask` command; safe to share:

```
FLASK_APP=app.py
FLASK_DEBUG=1
FLASK_RUN_PORT=8000
```

**File: `.env`** — private settings and secrets; **never share it**:

```
SECRET_KEY=3f9c1a7e5b2d8f6a0c4e9b1d7a3f5c8e
```

Now `flask run` starts the application in debug mode on port 8000. In  
`app.py`, read the key from the environment:

```python
import os

app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev')
```

The value `'dev'` is used only when no key is set. Generate a real random  
key with:

```
$ python -c "import secrets; print(secrets.token_hex(16))"
```

If you use Git, add `.env` and `.venv` to your `.gitignore` file, so they  
are never uploaded.

> **Note:** On macOS, port 5000 is often used by the system (AirPlay  
> Receiver). If `flask run` reports that the address is in use, choose  
> another port, as in `.flaskenv` above, or with `flask run --port 8000`.


## Step 11: The application factory and CLI commands

In bigger applications, the application is not created at the top of the  
file, but inside a function called `create_app`. This is the **application  
factory** pattern. It makes it easy to create the application with  
different settings, for example a separate database for tests.

**File: `app.py`**

```python
import sqlite3
from datetime import datetime
from flask import Flask


def create_app(database='users.db'):

    app = Flask(__name__)
    app.config['DATABASE'] = database

    def get_db():
        con = sqlite3.connect(app.config['DATABASE'])
        con.row_factory = sqlite3.Row
        return con

    @app.route('/')
    def index():
        con = get_db()
        count = con.execute('SELECT COUNT(*) FROM users').fetchone()[0]
        con.close()
        return f'<p>There are {count} users in the database.</p>'

    @app.cli.command('init-db')
    def init_db():
        """Create the users table with sample data."""
        con = get_db()
        with con:
            con.executescript('''
                DROP TABLE IF EXISTS users;
                CREATE TABLE users (id INTEGER PRIMARY KEY,
                                    name TEXT NOT NULL,
                                    occupation TEXT NOT NULL);
                INSERT INTO users (name, occupation) VALUES
                    ('John Doe', 'gardener'), ('Lucia Smith', 'teacher');
            ''')
        con.close()
        print('Database initialized.')

    @app.cli.command('now')
    def now():
        """Print the current date and time."""
        print(datetime.now().strftime('%d.%m.%Y %H:%M:%S'))

    return app
```

```
(.venv) $ flask init-db
Database initialized.
(.venv) $ flask now
09.12.2026 21:55:03
(.venv) $ flask run --debug
```

- `flask run` finds the `create_app` function automatically and calls it.  
- Routes are defined **inside** the function, because `app` exists only  
  there.  
- `@app.cli.command('init-db')` adds our own command to the `flask` tool.  
  Now nobody has to remember a separate `init_db.py` script. The text in  
  `"""..."""` is shown in the help: try `flask --help`.

For larger projects, Flask has **blueprints**, which split an application  
into parts (for example, the website, the API, and the admin), each in its  
own file. That is a topic for later.


## Step 12: Testing your application

How do you know that every page still works after a change? Clicking  
through everything in the browser takes long. Flask has a **test client**:  
it sends requests to the application directly, without starting a server.

Using the application factory from Step 11:

**File: `test_app.py`**

```python
import os
import sqlite3
import tempfile

from app import create_app


fd, db_path = tempfile.mkstemp(suffix='.db')
os.close(fd)

con = sqlite3.connect(db_path)
with con:
    con.execute('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, occupation TEXT)')
    con.execute("INSERT INTO users (name, occupation) VALUES ('Test User', 'tester')")
con.close()

app = create_app(database=db_path)
client = app.test_client()

response = client.get('/')
assert response.status_code == 200
assert 'There are 1 users' in response.text

response = client.get('/nothing')
assert response.status_code == 404

os.remove(db_path)

print('All tests passed!')
```

```
$ python test_app.py
All tests passed!
```

- We create a **temporary database** just for the test, so the test does not  
  change our real data. This is exactly why the application factory takes the  
  database as a parameter.  
- `app.test_client()` returns a client with the same methods as `requests`:  
  `client.get(...)`, `client.post(..., data={...})`, `client.post(..., json={...})`.  
- `assert` checks a condition. If it is false, the program stops with an  
  `AssertionError`, and we know that something is broken.

Professional projects write such tests with the **pytest** package  
(`pip install pytest`), which finds and runs all tests automatically.


## Step 13: Extensions: Flask-WTF and Flask-SQLAlchemy

Writing form checks and SQL by hand, as in Steps 8 and 9, is good for  
understanding. In real projects, we use extensions:

- **Flask-WTF** describes a form as a class, checks the data, and protects  
  the form against **CSRF** attacks (where another website secretly sends a  
  form to your application in your name).  
- **Flask-SQLAlchemy** lets us work with database tables as Python classes,  
  without writing SQL.

```
(.venv) $ pip install flask-wtf flask-sqlalchemy
```

**File: `app.py`**

```python
import os

from flask import Flask, flash, redirect, render_template, url_for
from flask_sqlalchemy import SQLAlchemy
from flask_wtf import FlaskForm
from wtforms import FloatField, StringField, SubmitField
from wtforms.validators import DataRequired, InputRequired, Length, NumberRange

app = Flask(__name__)
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev')
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///employees.db'

db = SQLAlchemy(app)


class Employee(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    first_name = db.Column(db.String(50), nullable=False)
    last_name = db.Column(db.String(50), nullable=False)
    occupation = db.Column(db.String(100), nullable=False)
    salary = db.Column(db.Float, nullable=False)


with app.app_context():
    db.create_all()


class EmployeeForm(FlaskForm):
    first_name = StringField('First name', validators=[DataRequired(), Length(max=50)])
    last_name = StringField('Last name', validators=[DataRequired(), Length(max=50)])
    occupation = StringField('Occupation', validators=[DataRequired(), Length(max=100)])
    salary = FloatField('Salary', validators=[InputRequired(), NumberRange(min=0)])
    submit = SubmitField('Save')


@app.route('/', methods=['GET', 'POST'])
def index():

    form = EmployeeForm()

    if form.validate_on_submit():

        employee = Employee(
            first_name=form.first_name.data,
            last_name=form.last_name.data,
            occupation=form.occupation.data,
            salary=form.salary.data,
        )
        db.session.add(employee)
        db.session.commit()

        flash(f'Employee {employee.first_name} {employee.last_name} was saved.')
        return redirect(url_for('employee_detail', employee_id=employee.id))

    employees = db.session.execute(db.select(Employee).order_by(Employee.last_name)).scalars()

    return render_template('employees.html', form=form, employees=employees)


@app.route('/employees/<int:employee_id>')
def employee_detail(employee_id):
    employee = db.get_or_404(Employee, employee_id)
    return render_template('employee.html', employee=employee)
```

**File: `templates/employees.html`**

```html
{% extends 'base.html' %}

{% block title %}Employees{% endblock %}

{% block content %}
    <h1>New employee</h1>

    <form method="post">
        {{ form.hidden_tag() }}

        {% for field in [form.first_name, form.last_name, form.occupation, form.salary] %}
        <p>
            {{ field.label }}<br>
            {{ field(size=32) }}
            {% for error in field.errors %}
                <br><span class="errors">{{ error }}</span>
            {% endfor %}
        </p>
        {% endfor %}

        {{ form.submit() }}
    </form>

    <h2>All employees</h2>
    <ul>
    {% for e in employees %}
        <li><a href="{{ url_for('employee_detail', employee_id=e.id) }}">{{ e.last_name }}, {{ e.first_name }}</a></li>
    {% else %}
        <li>No employees yet.</li>
    {% endfor %}
    </ul>
{% endblock %}
```

**File: `templates/employee.html`**

```html
{% extends 'base.html' %}

{% block title %}{{ employee.first_name }} {{ employee.last_name }}{% endblock %}

{% block content %}
    <h1>{{ employee.first_name }} {{ employee.last_name }}</h1>
    <p>Occupation: {{ employee.occupation }}</p>
    <p>Salary: {{ '%.2f'|format(employee.salary) }} EUR</p>
    <p><a href="{{ url_for('index') }}">Back</a></p>
{% endblock %}
```

Let us look at the main ideas.

```python
class Employee(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    first_name = db.Column(db.String(50), nullable=False)
    ...
```

A **model** is a class that describes a table. Each attribute is a column.  
`db.create_all()` creates the tables that do not exist yet. We never write  
`CREATE TABLE`, `INSERT`, or `SELECT`: SQLAlchemy writes the SQL for us,  
always with placeholders.

```python
        db.session.add(employee)
        db.session.commit()
```

To save a new row, we create an object, add it to the **session**, and  
commit, just like `commit()` in the SQLite lesson.

```python
    employee = db.get_or_404(Employee, employee_id)
```

`get_or_404` finds the row by its primary key, or answers `404` if it does  
not exist.

```python
class EmployeeForm(FlaskForm):
    first_name = StringField('First name', validators=[DataRequired(), Length(max=50)])
    ...
    salary = FloatField('Salary', validators=[InputRequired(), NumberRange(min=0)])
```

The form is a class too. Each field has a label and a list of  
**validators**: rules the data must follow. `FloatField` also checks that  
the value is a number.

> **Note:** For the salary we use `InputRequired`, not `DataRequired`.  
> `DataRequired` treats the number `0` as "empty" and would reject it.

```python
    if form.validate_on_submit():
```

This one line checks that the request is a POST, that the CSRF token is  
correct, and that all validators pass. If anything fails, the errors are  
stored in `field.errors`, and the template shows them.

```html
        {{ form.hidden_tag() }}
```

This adds a hidden field with the **CSRF token**: a secret value that only  
our own form knows. A form sent from another website does not have it, so  
`validate_on_submit` rejects it. Never forget this line in a Flask-WTF form.

```html
            {{ field(size=32) }}
```

Calling a field in a template creates its `<input>` element, with the  
current value and the right type.

Copy `base.html` and `style.css` from Step 8, then open  
`http://127.0.0.1:5000` and add a few employees. Try an empty name or a  
negative salary.

Flask-SQLAlchemy creates the database file `employees.db` in a folder called  
`instance`, next to `app.py`. This folder is meant for files that belong to  
one installation of the application, such as databases and secrets.

> **Note:** You may see examples on the internet with  
> `Employee.query.get_or_404(id)`. That is an older style, which still works  
> but is marked as *legacy*. New code uses `db.get_or_404(Employee, id)` and  
> `db.select(...)`.


## Step 14: The debug toolbar

**Flask-DebugToolbar** adds a panel to every HTML page in debug mode. It  
shows the request data, the templates used, the configuration, the time each  
part took, and more. It helps when you need to find out why a page behaves  
strangely.

```
(.venv) $ pip install flask-debugtoolbar
```

**File: `app.py`**

```python
import os

from flask import Flask, render_template
from flask_debugtoolbar import DebugToolbarExtension

app = Flask(__name__)
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev')
app.debug = True

toolbar = DebugToolbarExtension(app)


@app.route('/')
def index():
    return render_template('index.html', name='developer')
```

Use the `index.html` and `base.html` templates from before. Open the page: on  
the right side, there is a small *FDT* tab. Click it to open the toolbar.

The toolbar appears only when debug mode is on, and only on complete HTML  
pages (with a `<body>` tag). Like debug mode itself, it must never be turned  
on for a public server.


## From your computer to the internet

`flask run` starts a **development server**. It is fine for writing and  
testing your application, but it is not made for real traffic; Flask warns  
about it every time it starts. To put an application on the internet, you  
run it with a **production server**:

- **Waitress** works on Windows, macOS, and Linux:  
  `pip install waitress` and `waitress-serve --port=8000 app:app`  
- **Gunicorn** works on Linux and macOS:  
  `pip install gunicorn` and `gunicorn app:app`

`app:app` means *the object `app` in the file `app.py`*.

For a first public project, there are services where you upload your code and  
they run it for you, for example PythonAnywhere, which has a free plan for  
beginners.


## A typical project

When your application grows, its folder usually looks like this:

```
my-project/
    .venv/              the virtual environment (not shared)
    .env                secrets (not shared)
    .flaskenv           settings for the flask command
    app.py              the application
    init_db.py          (or a flask init-db command)
    requirements.txt    the list of packages: pip freeze > requirements.txt
    data/               data files
    static/
        style.css
        images/
    templates/
        base.html
        index.html
        ...
    test_app.py
```

The names `static` and `templates` are important: Flask looks for these  
folders by default.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `Error: Could not locate a Flask application` | The file is not called `app.py`, or the terminal is in another folder | Use `flask --app myfile run`, or go to the project folder |
| `ModuleNotFoundError: No module named 'flask'` | Flask not installed, or the virtual environment not active | Activate `.venv`, then `pip install flask` |
| `Address already in use` / port 5000 is busy | Another server runs on the port (on macOS, often AirPlay) | `flask run --port 8000` |
| Changes in the code have no effect | Server not in debug mode | `flask run --debug` |
| `jinja2.exceptions.TemplateNotFound` | The template is not in a folder called exactly `templates` | Check the folder name and the file name |
| `TypeError: The view function ... did not return a valid response` | The function returned `None`, e.g. a missing `return` in one branch | Make every path through the function return something |
| `405 Method Not Allowed` when sending a form | The route accepts only GET | `methods=['GET', 'POST']` |
| `400 Bad Request` | `request.form['x']` or `request.args['x']` with a missing key | Use `.get('x')` |
| `werkzeug.routing.exceptions.BuildError` | `url_for` with a wrong name | Use the **function** name: `url_for('user_detail', user_id=1)` |
| `RuntimeError: The session is unavailable because no secret key was set` | `flash` or sessions without a secret key | Set `app.config['SECRET_KEY']` |
| The 404 page is sent with status 200 | The error handler returns only the page | Return a tuple: `render_template(...), 404` |
| The CSS change does not appear | The browser cache | Reload with `Ctrl+F5` |
| A Flask-WTF form never validates | Missing CSRF token | Add `{{ form.hidden_tag() }}` to the form |
| `sqlite3.OperationalError: no such table` | The database was not created, or the server runs in another folder | Run `init_db.py` / `flask init-db` in the project folder |


## Summary

- Flask is a micro web framework: routing, requests, responses, and  
  templates; everything else comes as extensions.  
- Work in a virtual environment; start the application with  
  `flask run --debug` during development.  
- `@app.route('/path')` connects an address to a view function. Variables:  
  `/users/<int:user_id>`.  
- A view function returns a string (HTML), a dictionary or list (JSON), or a  
  tuple with a status code.  
- `request.args` holds query parameters, `request.form` holds form data;  
  use `.get()`.  
- Templates live in `templates/`; `{{ }}` prints, `{% %}` controls; values  
  are escaped automatically; `extends` and `block` share a common layout.  
- Static files live in `static/`; link everything with `url_for`.  
- `abort(404)` and `@app.errorhandler(404)` handle errors.  
- For forms: allow POST, check all data on the server, redirect after  
  success, use `flash` for messages.  
- Use placeholders for all SQL; open and close a connection in each request.  
- Keep secrets in `.env`, never in the code; never enable debug mode on a  
  public server.  
- `create_app`, CLI commands, and the test client help with bigger projects.


## Exercises

1. **Personal site.** Build a small website about yourself with three pages  
   (home, hobbies, contact), a shared `base.html`, a CSS file, and a custom  
   404 page.  
2. **Calculator.** `/calc?a=6&b=7&op=mul` shows the result in a template.  
   Support `add`, `sub`, `mul`, and `div`, and show a nice error message for  
   wrong input and division by zero.  
3. **Cities.** Using `cities.db` from the SQLite lesson, show a table of all  
   cities, sorted by population, with a detail page for each city and a JSON  
   API at `/api/cities`.  
4. **Products API.** Extend the API from Step 6 with a `sort` parameter  
   (`sort=price` or `sort=name`) and a `POST /api/products` endpoint that  
   adds a product sent as JSON (`request.get_json()`). Test it with  
   `requests`.  
5. **Guestbook.** Rebuild the guestbook from the web server lesson in Flask,  
   with a template and messages stored in SQLite. Show the newest messages  
   first.  
6. **To-do list.** Build a to-do list: add tasks, mark them as done, and  
   delete them. Use forms with POST for all changes, and flash messages.  
7. **Weather page.** Write a page `/weather?city=...` that gets the current  
   weather from the Open-Meteo API with `requests` (see the JSON lesson)  
   and shows it in a template. Keep a dictionary of a few cities and their  
   coordinates.  
8. **Tests.** Write tests with the test client for one of your applications:  
   check the status codes of all pages, a 404 page, and that sending a form  
   with missing data does not save anything.
