# A web server in Python

In the `requests` lesson we were the **client**: we sent requests to servers  
on the internet. In this lesson we switch sides and write the **server**:  
the program that receives requests and sends back responses. Python has a  
small web server built in, in the `http.server` module, so we do not need to  
install anything. We go step by step. Each step has a small, complete program  
that you can run and change.

**What you will learn**

- how to share a folder over the web with one command  
- how a server receives a request and sends a response  
- how to show different pages for different addresses  
- how to read query parameters and form data  
- how to build a small JSON API  
- how to save data sent by users  
- why this server is good for learning, but not for real websites

**What you should already know**

- the `requests` lesson: URLs, methods, status codes, and headers  
- the JSON lesson  
- classes: you should know what a class, a method, and `self` are  
- dictionaries, `try` / `except`, and reading and writing files


## How a web server works

Remember the picture from the `requests` lesson:

```
  client (browser, requests)                server (our program)
       │                                         │
       │  ── request:  GET /about ────────────►  │
       │                                         │  looks at the method and path,
       │                                         │  decides what to send back
       │  ◄────────── response: 200 OK + page ── │
```

A web server is a program that runs all the time and waits. When a request  
arrives, the server:

1. reads the **method** (`GET`, `POST`, ...) and the **path** (`/about`)  
2. decides what to answer  
3. sends back a **status code**, **headers**, and the **content**

Then it waits for the next request. That is all a web server does.

### localhost and ports

While we learn, the server and the client run on the **same computer**.

- **`localhost`** is a special name that always means *this computer*. Its  
  address is `127.0.0.1`.  
- A computer can run many servers at once. Each one listens on a different  
  **port**: a number from 1 to 65535. Ports below 1024 are reserved for  
  system services, so for our experiments we use port `8000`.

So the address of our server will be `http://localhost:8000`.


## Step 1: Share a folder with one command

Before we write any code, let us try the ready-made server. Open a terminal  
in a folder that contains some files (for example, the folder with your  
course materials) and run:

```
$ python -m http.server 8000
Serving HTTP on :: port 8000 (http://[::]:8000/) ...
```

Now open `http://localhost:8000` in your browser. You see a list of the  
files in the folder. Click on a file: a `.txt` or `.py` file is shown as  
text, an image is displayed, other files are downloaded.

Look at the terminal. For each request, the server prints a line:

```
::1 - - [09/Dec/2026 21:45:12] "GET / HTTP/1.1" 200 -
::1 - - [09/Dec/2026 21:45:15] "GET /notes.txt HTTP/1.1" 200 -
::1 - - [09/Dec/2026 21:45:15] "GET /favicon.ico HTTP/1.1" 404 -
```

You can read each line: who asked (`::1` is localhost), when, the method  
and path, and the status code. (`favicon.ico` is the small icon in the  
browser tab. Browsers ask for it automatically; the folder has none, so the  
answer is `404`.)

If the folder contains a file called `index.html`, the server shows that  
page instead of the file list. That is how you can test a simple website.

To **stop** the server, press `Ctrl+C` in the terminal.

Two useful options:

```
$ python -m http.server 8000 --bind 127.0.0.1
$ python -m http.server 8000 --directory data
```

- `--bind 127.0.0.1` makes the server reachable **only from your own  
  computer**. Without it, other computers in your network can see your  
  files too. **Use it every time**, unless you really want to share.  
- `--directory data` serves the `data` folder instead of the current one.

**Try it:** Create a file `index.html` with the text  
`<h1>My first page</h1>` and start the server in its folder. Then open  
`http://localhost:8000` in your browser.


## Step 2: Your own server

The ready-made server only sends files. To decide **ourselves** what to  
answer, we write a small program.

```python
from http.server import HTTPServer, BaseHTTPRequestHandler


class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        self.send_response(200)
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
        self.end_headers()

        self.wfile.write('Ahoj, svet! Hello, world!'.encode('utf-8'))


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Run the program and open `http://localhost:8000` in your browser. You see  
`Ahoj, svet! Hello, world!`. Try any other address too, like  
`http://localhost:8000/abc`: the answer is the same, because our server does  
not look at the path yet.

There is a lot new here. Let us go through it slowly.

```python
class Handler(BaseHTTPRequestHandler):
```

We write a class that **inherits** from `BaseHTTPRequestHandler`. That class  
already knows how to read a request and how to write a response. We only  
add what is special for our server.

```python
    def do_GET(self):
```

For every `GET` request, the server calls the method `do_GET`. For a `POST`  
request, it would call `do_POST`, and so on. The name must be exactly  
`do_` + the method name in capitals.

Inside the method, we write the response in a fixed **order**:

```python
        self.send_response(200)
```

1. the **status code**: `200`, OK

```python
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
```

2. the **headers**, one call for each header. `Content-Type` tells the  
   browser what we send: plain text (`text/plain`), encoded in UTF-8.  
   Without `charset=utf-8`, the browser might show `svet` correctly but  
   ruin Slovak letters.

```python
        self.end_headers()
```

3. the **end of the headers**. This is easy to forget. Without it, the  
   browser waits and nothing appears.

```python
        self.wfile.write('Ahoj, svet! Hello, world!'.encode('utf-8'))
```

4. the **content**. `self.wfile` is like a file opened for writing, but  
   what we write goes to the client. It accepts only **bytes**, so we turn  
   the string into bytes with `.encode('utf-8')`.

```python
server = HTTPServer(('localhost', 8000), Handler)
```

We create the server. The first argument is a tuple: the address and the  
port to listen on. The second is our handler class. Notice that we pass the  
**class** itself, not an object: the server creates a new `Handler` object  
for every request.

```python
try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

`serve_forever` waits for requests and handles them, one after another,  
forever. When you press `Ctrl+C`, Python raises `KeyboardInterrupt`. We  
catch it, so the program ends quietly instead of printing a long error, and  
then close the server properly.

> **Watch out:** After you change the code, you must **stop and start the  
> server again**. The running server still uses the old code.

**Try it:** Change `text/plain` to `text/html` and send  
`'<h1>Ahoj, svet!</h1>'`. What changes in the browser?


## Step 3: Different pages for different addresses

A real website has many pages. The path that the client asked for is in  
`self.path`. We use it to decide what to send. This is called **routing**.

```python
from http.server import HTTPServer, BaseHTTPRequestHandler


class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        if self.path == '/':
            status = 200
            text = 'Home page. Try /about and /contact.'
        elif self.path == '/about':
            status = 200
            text = 'This server was written in Python.'
        elif self.path == '/contact':
            status = 200
            text = 'Write to: me@example.com'
        else:
            status = 404
            text = f'Page {self.path} not found.'

        self.send_response(status)
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
        self.end_headers()
        self.wfile.write(text.encode('utf-8'))


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

- For each known path we choose a status code and a text.  
- For any other path we answer `404 Not Found`. A good server always tells  
  the client when a page does not exist.  
- The response is sent at the end, in one place. This way we do not repeat  
  the four lines for every page.

Try `http://localhost:8000/`, `/about`, `/contact`, and `/xyz`. In the  
terminal, you can see the status codes `200` and `404`.

You can also test the server from Python with `requests`. Keep the server  
running, and in a **second terminal** run:

```python
import requests

for path in ['/', '/about', '/xyz']:
    response = requests.get(f'http://localhost:8000{path}', timeout=5)
    print(response.status_code, response.text)
```

```
200 Home page. Try /about and /contact.
200 This server was written in Python.
404 Page /xyz not found.
```

Now you see both sides at once: the client in one terminal, the server in  
the other.

From now on, the last part of each program (creating and starting the  
server) is always the same. We show it in full every time, so that each  
program can run on its own.


## Step 4: HTML pages and helper methods

Browsers show HTML, so let us send HTML. We also make the code shorter: the  
four lines that send a response are always the same, so we put them into a  
**helper method** `send_html`.

```python
from datetime import datetime
from http.server import HTTPServer, BaseHTTPRequestHandler


PAGE = '''<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>{title}</title>
</head>
<body>
    <p><a href="/">Home</a> | <a href="/time">Time</a> | <a href="/visits">Visits</a></p>
    <h1>{title}</h1>
    {content}
</body>
</html>'''


class Handler(BaseHTTPRequestHandler):

    visits = 0

    def send_html(self, title, content, status=200):

        page = PAGE.format(title=title, content=content)

        self.send_response(status)
        self.send_header('Content-Type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(page.encode('utf-8'))

    def do_GET(self):

        Handler.visits += 1

        if self.path == '/':
            self.send_html('Home', '<p>Welcome to my Python web server!</p>')

        elif self.path == '/time':
            now = datetime.now().strftime('%d.%m.%Y %H:%M:%S')
            self.send_html('Time', f'<p>The time on the server is <b>{now}</b>.</p>')

        elif self.path == '/visits':
            self.send_html('Visits', f'<p>This server has answered {Handler.visits} requests.</p>')

        else:
            self.send_html('Not found', f'<p>The page {self.path} does not exist.</p>', status=404)


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Open `http://localhost:8000` and click through the menu. Reload the  
**Time** page: the time changes. The page is created **at the moment of  
the request**. Such pages are called **dynamic**, unlike the **static**  
files from Step 1.

Some details:

```python
PAGE = '''<!doctype html> ... {title} ... {content} ...'''
```

`PAGE` is a **template**: the HTML code of the page, with places `{title}`  
and `{content}` that we fill in later with `PAGE.format(...)`. Every page  
has the same menu and structure, and only the content changes.

```python
    def send_html(self, title, content, status=200):
```

The helper method has a default value `status=200`, so we only need to  
give the status code when it is different, as in the 404 page.

```python
    visits = 0
    ...
        Handler.visits += 1
```

Why `Handler.visits` and not `self.visits`? Remember that the server  
creates a **new** `Handler` object for every request. A value stored in  
`self` would be forgotten after each request. `visits` belongs to the  
**class**, which exists the whole time the server runs, so it keeps  
counting.

> **Note:** The counter grows by more than one when you open a page, because  
> the browser also asks for `/favicon.ico`. You can see it in the terminal.

**Try it:** Add a page `/random` that shows a random number from 1 to 100.  
(Use the `random` module.)


## Step 5: Query parameters

In the `requests` lesson, we sent parameters after the `?` in the address.  
Now we read them on the server. The module `urllib.parse` splits the address  
into its parts for us.

```python
import html
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs


class Handler(BaseHTTPRequestHandler):

    def send_html(self, content, status=200):

        page = f'<!doctype html><meta charset="utf-8"><body>{content}</body>'

        self.send_response(status)
        self.send_header('Content-Type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(page.encode('utf-8'))

    def do_GET(self):

        url = urlparse(self.path)
        params = parse_qs(url.query)

        if url.path == '/hello':

            name = params.get('name', ['stranger'])[0]
            times = params.get('times', ['1'])[0]

            if not times.isdigit() or not 1 <= int(times) <= 10:
                self.send_html('<p>times must be a number from 1 to 10</p>', status=400)
                return

            safe_name = html.escape(name)
            greeting = f'<p>Hello, {safe_name}!</p>' * int(times)
            self.send_html(greeting)

        else:
            self.send_html('<p>Try <a href="/hello?name=Anna&times=3">/hello?name=Anna&amp;times=3</a></p>')


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Try these addresses:

- `http://localhost:8000/hello`  
- `http://localhost:8000/hello?name=Anna`  
- `http://localhost:8000/hello?name=Anna&times=3`  
- `http://localhost:8000/hello?name=Ján%20Novák`  
- `http://localhost:8000/hello?times=abc`

Let us look at the new parts.

```python
        url = urlparse(self.path)
        params = parse_qs(url.query)
```

For the request `/hello?name=Anna&times=3`:

| Expression | Value |
|------------|-------|
| `self.path` | `'/hello?name=Anna&times=3'` |
| `url.path` | `'/hello'` |
| `url.query` | `'name=Anna&times=3'` |
| `params` | `{'name': ['Anna'], 'times': ['3']}` |

Notice that `self.path` contains the parameters too, so we must compare  
`url.path`, not `self.path`, with `'/hello'`.

`parse_qs` also decodes special characters: `Ján%20Novák` becomes  
`Ján Novák`.

```python
            name = params.get('name', ['stranger'])[0]
```

Every value in `params` is a **list**, because a parameter can appear more  
than once (`?tag=a&tag=b`). We take the first item with `[0]`. If the  
parameter is missing, `get` returns the default `['stranger']`.

```python
            if not times.isdigit() or not 1 <= int(times) <= 10:
                self.send_html('<p>times must be a number from 1 to 10</p>', status=400)
                return
```

**Never trust data from the client.** Anybody can type anything into the  
address. We check the value, and if it is wrong, we answer `400 Bad  
Request` and end the method with `return`.

```python
            safe_name = html.escape(name)
```

This line is very important. Try the address  
`http://localhost:8000/hello?name=<h1>Big</h1>` and then remove  
`html.escape` and try it again. Without escaping, the browser treats the  
name as HTML code and shows a big heading. That looks harmless, but an  
attacker could put a `<script>` there and run JavaScript in the browser of  
whoever opens the link. This attack is called **cross-site scripting  
(XSS)**.

`html.escape` turns `<` into `&lt;`, `>` into `&gt;` and so on, so the  
browser shows the characters as text instead of running them as code.  
**Always escape data from users before you put it into HTML.**

**Try it:** Add a page `/add?a=5&b=7` that shows the sum of two numbers.  
Answer `400` if a number is missing or invalid.


## Step 6: A JSON API

Our server can also answer with JSON instead of HTML. Then it is an  
**API**, like the weather and currency services from the JSON lesson, and  
other programs can use its data. We serve the products from  
`data/products.json`.

```python
import json
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs


with open('data/products.json', encoding='utf-8') as f:
    PRODUCTS = json.load(f)


class Handler(BaseHTTPRequestHandler):

    def send_json(self, data, status=200):

        body = json.dumps(data, ensure_ascii=False, indent=2).encode('utf-8')

        self.send_response(status)
        self.send_header('Content-Type', 'application/json; charset=utf-8')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):

        url = urlparse(self.path)
        params = parse_qs(url.query)
        parts = url.path.strip('/').split('/')

        if parts == ['api', 'products']:

            result = PRODUCTS

            if 'max_price' in params:
                try:
                    max_price = float(params['max_price'][0])
                except ValueError:
                    self.send_json({'error': 'max_price must be a number'}, status=400)
                    return
                result = [p for p in result if p['price'] <= max_price]

            self.send_json(result)

        elif len(parts) == 3 and parts[:2] == ['api', 'products']:

            if not parts[2].isdigit():
                self.send_json({'error': 'id must be a number'}, status=400)
                return

            product_id = int(parts[2])

            for product in PRODUCTS:
                if product['id'] == product_id:
                    self.send_json(product)
                    return

            self.send_json({'error': f'product {product_id} not found'}, status=404)

        else:
            self.send_json({'error': 'unknown address'}, status=404)


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Our API has these addresses (often called **endpoints**):

| Address | Answer |
|---------|--------|
| `/api/products` | all products |
| `/api/products?max_price=20` | products with a price up to 20 |
| `/api/products/4` | the product with id 4 |
| `/api/products/3` | `404`: there is no product 3 |
| `/api/products/abc` | `400`: the id is not a number |

Open them in your browser. Most browsers show JSON nicely formatted.

How do we recognize the address `/api/products/4`? We split the path into  
its parts:

```python
        parts = url.path.strip('/').split('/')
```

| `url.path` | `parts` |
|------------|---------|
| `'/api/products'` | `['api', 'products']` |
| `'/api/products/4'` | `['api', 'products', '4']` |

`strip('/')` removes the slashes at the start and the end; `split('/')`  
splits the rest. Then we just compare lists.

In `send_json`, we also send the `Content-Length` header: the size of the  
content in bytes. It is good practice: the client then knows exactly how  
much data to expect.

Errors are also answered in JSON, as `{"error": "..."}`, with a fitting  
status code. A program that uses our API can then check the status code and  
show the message.

Now let us use our API from a client program, just like the APIs on the  
internet:

```python
import requests

API = 'http://localhost:8000/api/products'

products = requests.get(API, params={'max_price': 20}, timeout=5).json()
for p in products:
    print(p['name'], p['price'])

response = requests.get(f'{API}/3', timeout=5)
print(response.status_code, response.json())
```

```
Product 1 10.99
Product 5 9.9
404 {'error': 'product 3 not found'}
```

**Try it:** Add a parameter `sort=price` that sorts the products by price.


## Step 7: Forms and POST — a guestbook

So far, users could only **read**. Now they will **send** data: we build a  
guestbook where visitors leave messages. The browser sends a form with the  
`POST` method, so we write a `do_POST` method.

```python
import html
from datetime import datetime
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import parse_qs


FORM = '''<!doctype html>
<html>
<head><meta charset="utf-8"><title>Guestbook</title></head>
<body>
    <h1>Guestbook</h1>
    <form method="post" action="/add">
        <p>Name: <input name="name" maxlength="50" required></p>
        <p>Message:<br><textarea name="message" rows="3" cols="40" maxlength="500" required></textarea></p>
        <p><button>Send</button></p>
    </form>
    <hr>
    {messages}
</body>
</html>'''


class Handler(BaseHTTPRequestHandler):

    messages = []

    def do_GET(self):

        if self.path != '/':
            self.send_error(404)
            return

        items = []
        for m in reversed(Handler.messages):
            items.append(f"<p><b>{html.escape(m['name'])}</b> ({m['time']}):<br>"
                         f"{html.escape(m['message'])}</p>")

        content = '\n'.join(items) or '<p>No messages yet. Be the first!</p>'
        page = FORM.format(messages=content)

        self.send_response(200)
        self.send_header('Content-Type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(page.encode('utf-8'))

    def do_POST(self):

        if self.path != '/add':
            self.send_error(404)
            return

        length = int(self.headers.get('Content-Length', 0))
        body = self.rfile.read(length).decode('utf-8')
        form = parse_qs(body)

        name = form.get('name', [''])[0].strip()[:50]
        message = form.get('message', [''])[0].strip()[:500]

        if name and message:
            Handler.messages.append({
                'name': name,
                'message': message,
                'time': datetime.now().strftime('%d.%m.%Y %H:%M'),
            })

        self.send_response(303)
        self.send_header('Location', '/')
        self.end_headers()


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Open `http://localhost:8000`, write a few messages, and watch the terminal:  
each message produces a `POST /add` with `303`, followed by a `GET /` with  
`200`.

Let us go through the new parts.

```html
    <form method="post" action="/add">
        <p>Name: <input name="name" ...></p>
```

When the user clicks *Send*, the browser sends a `POST` request to `/add`.  
The content is form data, exactly like `data=` in the `requests` lesson:  
`name=Anna&message=Hello`. The `name` attribute of each field becomes the  
key.

```python
        length = int(self.headers.get('Content-Length', 0))
        body = self.rfile.read(length).decode('utf-8')
```

The form data is in the **body** of the request. `self.headers` contains the  
request headers. `Content-Length` says how many bytes the body has, and we  
read exactly that many from `self.rfile`, the request's "file for reading".  
The result is bytes, so we decode it into a string.

```python
        form = parse_qs(body)
```

Form data has the same format as a query string, so `parse_qs` reads it  
for us.

```python
        name = form.get('name', [''])[0].strip()[:50]
```

Again: do not trust the client. The form says `maxlength="50"` and  
`required`, but anybody can send a `POST` request without our form (for  
example with `requests`). So we check on the server too: remove spaces,  
cut the text to 50 characters, and save the message only if both fields are  
filled in.

```python
        self.send_response(303)
        self.send_header('Location', '/')
        self.end_headers()
```

After a successful `POST`, we do not send a page. We send a **redirect**:  
`303 See Other` with the header `Location: /`. The browser then loads the  
home page with `GET`. Why? If we sent the page directly, and the user  
pressed *Reload*, the browser would send the form **again**, and the message  
would appear twice. This pattern is called **Post/Redirect/Get**.

```python
            self.send_error(404)
```

`send_error` is a ready-made method that sends an error status code with a  
simple error page.

> **Note:** The messages are stored in a list in memory. When you stop the  
> server, they are gone. In exercise 3, you save them to a JSON file.

**Try it:** Write a message whose name is `<b>Hacker</b>`. Thanks to  
`html.escape`, it is shown as text, not in bold.


## Step 8: A to-do API with saving

Now we combine everything: a JSON API where clients can read, add, and  
delete tasks. The tasks are saved in a JSON file, so they survive a restart  
of the server. This is how real web services work, only bigger.

| Method | Address | Does |
|--------|---------|------|
| `GET` | `/api/todos` | returns all tasks |
| `POST` | `/api/todos` | adds a task; the body is JSON `{"title": "..."}` |
| `DELETE` | `/api/todos/<id>` | deletes the task with this id |

```python
import json
from pathlib import Path
from http.server import HTTPServer, BaseHTTPRequestHandler


FILE = Path('todos.json')


def load_todos():

    if FILE.exists():
        with open(FILE, encoding='utf-8') as f:
            return json.load(f)

    return []


def save_todos(todos):

    with open(FILE, 'w', encoding='utf-8') as f:
        json.dump(todos, f, indent=4, ensure_ascii=False)


class Handler(BaseHTTPRequestHandler):

    def send_json(self, data, status=200):

        body = json.dumps(data, ensure_ascii=False).encode('utf-8')

        self.send_response(status)
        self.send_header('Content-Type', 'application/json; charset=utf-8')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def read_json(self):

        length = int(self.headers.get('Content-Length', 0))
        body = self.rfile.read(length)

        try:
            return json.loads(body)
        except json.JSONDecodeError:
            return None

    def do_GET(self):

        if self.path == '/api/todos':
            self.send_json(load_todos())
        else:
            self.send_json({'error': 'not found'}, status=404)

    def do_POST(self):

        if self.path != '/api/todos':
            self.send_json({'error': 'not found'}, status=404)
            return

        data = self.read_json()

        if not isinstance(data, dict) or not str(data.get('title', '')).strip():
            self.send_json({'error': 'send JSON like {"title": "..."}'}, status=400)
            return

        todos = load_todos()
        new_id = max((t['id'] for t in todos), default=0) + 1

        todo = {'id': new_id, 'title': str(data['title']).strip(), 'done': False}
        todos.append(todo)
        save_todos(todos)

        self.send_json(todo, status=201)

    def do_DELETE(self):

        parts = self.path.strip('/').split('/')

        if len(parts) != 3 or parts[:2] != ['api', 'todos'] or not parts[2].isdigit():
            self.send_json({'error': 'not found'}, status=404)
            return

        todo_id = int(parts[2])
        todos = load_todos()
        remaining = [t for t in todos if t['id'] != todo_id]

        if len(remaining) == len(todos):
            self.send_json({'error': f'task {todo_id} not found'}, status=404)
            return

        save_todos(remaining)
        self.send_json({'deleted': todo_id})


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Start the server, and in a second terminal, use it with this client:

```python
import requests

API = 'http://localhost:8000/api/todos'

for title in ['Buy milk', 'Learn HTTP', 'Write a web server']:
    response = requests.post(API, json={'title': title}, timeout=5)
    print(response.status_code, response.json())

response = requests.post(API, json={'name': 'wrong key'}, timeout=5)
print(response.status_code, response.json())

response = requests.delete(f'{API}/2', timeout=5)
print(response.status_code, response.json())

response = requests.delete(f'{API}/99', timeout=5)
print(response.status_code, response.json())

print(requests.get(API, timeout=5).json())
```

```
$ python todo_client.py
201 {'id': 1, 'title': 'Buy milk', 'done': False}
201 {'id': 2, 'title': 'Learn HTTP', 'done': False}
201 {'id': 3, 'title': 'Write a web server', 'done': False}
400 {'error': 'send JSON like {"title": "..."}'}
200 {'deleted': 2}
404 {'error': 'task 99 not found'}
[{'id': 1, 'title': 'Buy milk', 'done': False}, {'id': 3, 'title': 'Write a web server', 'done': False}]
```

Stop the server and start it again: the tasks are still there, in  
`todos.json`.

Some details:

- `read_json` reads the body like in Step 7, but parses it as JSON. If the  
  body is not valid JSON, it returns `None`.  
- `isinstance(data, dict)` checks that we got a JSON **object**. A client  
  could also send a number or a list.  
- `max((t['id'] for t in todos), default=0) + 1` finds the largest id and  
  adds one. With no tasks, `default=0` is used, so the first id is 1. The  
  **server** decides the id, never the client.  
- A new task is answered with `201 Created`, a deletion with `200`.

**Try it:** Add `GET /api/todos/<id>`, which returns one task, and a  
`PATCH /api/todos/<id>` (method `do_PATCH`) that sets `done` to `true`.


## Step 9: Many clients at once

Our `HTTPServer` handles requests **one at a time**. While it is busy with  
one request, everybody else must wait. Let us see it with a slow page.

```python
import time
from http.server import HTTPServer, ThreadingHTTPServer, BaseHTTPRequestHandler


class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        if self.path == '/slow':
            time.sleep(5)

        self.send_response(200)
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
        self.end_headers()
        self.wfile.write(f'Done: {self.path}'.encode('utf-8'))


server = HTTPServer(('localhost', 8000), Handler)
print('Server running on http://localhost:8000 (stop with Ctrl+C)')

try:
    server.serve_forever()
except KeyboardInterrupt:
    print('\nServer stopped')

server.server_close()
```

Open `http://localhost:8000/slow` in one browser tab and, right away,  
`http://localhost:8000/fast` in another tab. The fast page waits until the  
slow one is done, although it has nothing to do with it.

Now change one word:

```python
server = ThreadingHTTPServer(('localhost', 8000), Handler)
```

Restart the server and try again. The fast page appears immediately.  
`ThreadingHTTPServer` handles each request in a separate **thread**: a  
part of the program that runs at the same time as the others. So a slow  
request does not block the rest.

For your own experiments, prefer `ThreadingHTTPServer`. It works exactly  
like `HTTPServer`; only the name is different.

> **Watch out:** With threads, two requests may change the same data at the  
> same moment. For example, two clients add a task to the to-do API at the  
> same time, and one of the tasks is lost. Real servers solve this with  
> databases (like SQLite) or locks. For our small experiments, it is  
> unlikely to happen, but it is good to know.


## Step 10: Show your server to others

So far, only you could open your server, because it listens on `localhost`.  
To let other devices in the **same network** (for example, your phone on  
the same Wi-Fi) connect, the server must listen on all network addresses:

```python
server = ThreadingHTTPServer(('0.0.0.0', 8000), Handler)
```

Then find your computer's address in the local network (on Windows with  
`ipconfig`, on Linux and macOS with `ip addr` or `ifconfig`; it usually  
looks like `192.168.1.23`) and open `http://192.168.1.23:8000` on your phone.  
Your operating system's firewall may ask whether to allow the connection.

> **Watch out:** Do this only at home or in the classroom, and stop the  
> server when you are done. Everybody in the network can use your server,  
> and our learning server has no protection at all.


## Why not use this server for a real website?

The Python documentation itself warns that `http.server` is **not  
recommended for production**: it only implements basic security checks.  
It is great for learning, for testing, and for quickly sharing files on  
your own computer. A real website needs much more:

- protection against attacks and against too many requests  
- HTTPS (encryption)  
- a way to handle many users quickly  
- tools for routing, templates, forms, logins, and databases

For this, Python developers use **web frameworks**. Here is the products  
API from Step 6 written with **Flask** (`pip install flask`), the most  
popular framework for beginners:

```python
from flask import Flask, jsonify

app = Flask(__name__)

PRODUCTS = [{'id': 1, 'name': 'Product 1', 'price': 10.99}]


@app.get('/api/products/<int:product_id>')
def get_product(product_id):

    for product in PRODUCTS:
        if product['id'] == product_id:
            return jsonify(product)

    return jsonify({'error': 'not found'}), 404


app.run(port=8000)
```

Routing, number checks, and JSON responses are done by the framework, so  
the code is much shorter. But it is the same idea: a request comes in, a  
function decides the answer. Now that you know what happens underneath,  
frameworks like **Flask**, **FastAPI**, and **Django** will be much easier  
to understand.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `OSError: [Errno 98] Address already in use` (on Windows: `[WinError 10048]`) | Another server is already running on the port, maybe in another terminal | Stop it with `Ctrl+C`, or use another port, e.g. `8001` |
| The browser waits forever, nothing appears | Missing `self.end_headers()` | Always: `send_response`, `send_header`, `end_headers`, then `wfile.write` |
| `TypeError: a bytes-like object is required, not 'str'` | Writing a string to `wfile` | Use `.encode('utf-8')` |
| Slovak letters look like `Ã¡` | Missing `charset=utf-8` in `Content-Type` | `text/html; charset=utf-8` |
| The changes in the code have no effect | The old server is still running | Stop the server and start it again |
| Every path gives the same page | Not checking `self.path` | Compare paths with `if` / `elif` |
| `/hello?name=Anna` gives 404 | Comparing `self.path`, which includes the query | Compare `urlparse(self.path).path` |
| `501 Unsupported method ('POST')` | No `do_POST` method | Add `do_POST` (or `do_DELETE`, ...) |
| A counter or list resets after each request | Data stored in `self` | Store it in the class or in a file |
| The form message is sent twice after a reload | The `POST` answers with a page | Answer with a `303` redirect |
| A user's text breaks the page | Not escaping | `html.escape()` all user data in HTML |
| `ConnectionRefusedError` in the client | The server is not running | Start the server first |


## Summary

- A web server waits for requests and answers each one with a status code,  
  headers, and content.  
- `python -m http.server 8000 --bind 127.0.0.1` shares a folder.  
- For your own server, inherit from `BaseHTTPRequestHandler` and write  
  `do_GET`, `do_POST`, ... methods.  
- A response is always: `send_response(code)`, `send_header(...)`,  
  `end_headers()`, `wfile.write(bytes)`.  
- `self.path` is the requested address; `urlparse` and `parse_qs` read the  
  path and the parameters.  
- The request body is read from `self.rfile`, using the `Content-Length`  
  header.  
- Never trust data from the client: check it, and escape it with  
  `html.escape` before putting it into HTML.  
- After a form `POST`, redirect with `303`.  
- `ThreadingHTTPServer` handles many requests at once.  
- `http.server` is for learning and testing; real websites use frameworks  
  like Flask, FastAPI, or Django.


## Exercises

1. **About me.** Write a server with three HTML pages about yourself (home,  
   hobbies, contact), with a menu on each page, and a nice 404 page.  
2. **Calculator.** `/calc?a=6&b=7&op=mul` shows the result. Support `add`,  
   `sub`, `mul`, and `div`. Answer `400` for wrong input, including division  
   by zero.  
3. **Saved guestbook.** Change the guestbook from Step 7 so that it saves  
   the messages to `guestbook.json` and loads them when the server starts.  
4. **Cities API.** Using the `cities.db` database from the SQLite lesson,  
   write an API: `/api/cities` returns all cities as JSON,  
   `/api/cities/<id>` returns one city, and `?min_population=1000000`  
   filters them.  
5. **Image gallery.** Write a server that shows an HTML page with all  
   `.jpg` files in a folder as `<img>` tags. Serve the images too: read the  
   file in binary mode and send it with `Content-Type: image/jpeg`. Make  
   sure that a path like `/../secret.txt` cannot read files outside the  
   folder.  
6. **Complete to-do API.** Finish the "Try it" of Step 8: add  
   `GET /api/todos/<id>` and `PATCH /api/todos/<id>`. Then write a client  
   with `requests` that tests all five endpoints.  
7. **Quiz.** Write a quiz server: the home page shows a question with  
   several answers in a form; after sending the form, the server shows  
   whether the answer was right and a link to the next question. Store the  
   questions in a JSON file.
