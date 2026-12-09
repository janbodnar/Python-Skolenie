# Working with the web: the requests library

In this lesson we learn how Python programs talk to the web. We download web  
pages and files, send data to servers, log in, and keep a session. We use the  
`requests` library, the most popular Python package for this. We go step by  
step. Each step has a small, complete program that you can run and change.

**What you will learn**

- how the web works: requests, responses, URLs, methods, and status codes  
- how to download web pages, data, and files  
- how to send parameters, headers, form data, and JSON  
- how to handle errors, timeouts, and redirects  
- how to keep cookies with a session, and how to log in  
- how to check many web addresses at once  
- how to be a polite web client

**What you should already know**

- strings, lists, and dictionaries  
- `for` loops, `if` statements, and functions  
- `try` / `except`  
- reading and writing files  
- the JSON lesson (JSON data, `response.json()`)


## How the web works

When you open a web page, two programs talk to each other:

- the **client**: your browser, or your Python program  
- the **server**: a computer somewhere on the internet that has the page

The client sends a **request**: *"Please give me the page /about."*  
The server sends back a **response**: *"OK, here it is"*, plus the page  
itself. They talk in a language called **HTTP** (HyperText Transfer  
Protocol). **HTTPS** is the same, but encrypted, so nobody on the way can  
read it.

```
  client (Python)                          server
       │                                      │
       │  ── request:  GET /about ─────────►  │
       │                                      │
       │  ◄──────── response: 200 OK + page ──│
       │                                      │
```

Everything in this lesson is a variation of this one picture.

### The parts of a URL

A **URL** (web address) tells the client where to send the request.

```
https://www.example.com:443/products/list?category=books&page=2
└─┬─┘   └──────┬──────┘ └┬┘└─────┬──────┘ └──────────┬────────┘
scheme       host      port    path          query string
```

| Part | Example | Meaning |
|------|---------|---------|
| **scheme** | `https` | the protocol: `http` or `https` |
| **host** | `www.example.com` | the name of the server |
| **port** | `443` | the "door" on the server; usually left out (80 for http, 443 for https) |
| **path** | `/products/list` | which page or resource on the server |
| **query string** | `category=books&page=2` | extra parameters, after the `?`, separated by `&` |

### Methods: what we want to do

Every request has a **method**. It says what the client wants to do.

| Method | Meaning | Example |
|--------|---------|---------|
| `GET` | read something | open a web page, get the weather |
| `POST` | send new data | submit a form, create a new post |
| `PUT` | replace data | update a whole user profile |
| `PATCH` | change a part of the data | change only the email of a user |
| `DELETE` | delete something | delete a post |
| `HEAD` | like `GET`, but only the headers, no content | check if a page exists |

When you type an address in your browser, it sends a `GET` request. When  
you submit a form, it usually sends a `POST` request.

### Status codes: how it went

Every response starts with a **status code**, a three-digit number.

| Code | Meaning |
|------|---------|
| `200` OK | everything is fine |
| `201` Created | the server created what we sent |
| `301`, `302` | moved: the page is at another address (a *redirect*) |
| `400` Bad Request | our request is wrong |
| `401` Unauthorized | we must log in first |
| `403` Forbidden | we are not allowed to see this |
| `404` Not Found | the page does not exist |
| `429` Too Many Requests | we are asking too often; slow down |
| `500` Internal Server Error | the server has a problem |
| `503` Service Unavailable | the server is overloaded or under maintenance |

The first digit says the most: **2**xx success, **3**xx redirect,  
**4**xx our mistake, **5**xx the server's mistake.

### Headers: extra information

Both requests and responses carry **headers**: pairs of names and values  
with extra information. For example:

```
Content-Type: application/json
User-Agent: python-requests/2.32.3
Content-Length: 1256
```

`Content-Type` says what kind of data it is (HTML, JSON, an image...).  
`User-Agent` says what program sent the request. We will use headers in  
several steps.


## Installing requests

`requests` is not part of Python, so we install it:

```
$ pip install requests
```

### A server for practising

In most examples we use **httpbin.org**, a free service made for learning  
HTTP. It answers every request with a description of what it received, so  
we can see exactly what our program sent. Some useful addresses:

| Address | Does |
|---------|------|
| `https://httpbin.org/get` | shows our `GET` request |
| `https://httpbin.org/post` | shows our `POST` request, with the data we sent |
| `https://httpbin.org/headers` | shows the headers we sent |
| `https://httpbin.org/status/404` | answers with the status code we choose |
| `https://httpbin.org/delay/3` | answers after 3 seconds |
| `https://httpbin.org/image/png` | sends back an image |

> **Note:** httpbin.org is a free service and is sometimes slow or down.  
> If that happens, wait a moment and try again.


## Step 1: Your first request

```python
import requests

response = requests.get('https://example.com', timeout=10)

print(response.status_code)
print(response.headers['Content-Type'])
print()
print(response.text[:300])
```

```
$ python first.py
200
text/html

<!doctype html>
<html>
<head>
    <title>Example Domain</title>
...
```

Let us go through it.

```python
response = requests.get('https://example.com', timeout=10)
```

`requests.get` sends a `GET` request to the address and waits for the  
answer. It returns a **response object** with everything the server sent.

`timeout=10` means: wait at most 10 seconds. If the server does not answer  
in time, `requests` gives up with an error. Without a timeout, your program  
could wait forever, so **always use a timeout**.

```python
print(response.status_code)
```

`200` means OK.

```python
print(response.headers['Content-Type'])
```

`response.headers` behaves like a dictionary of the response headers.  
`text/html` means the server sent an HTML web page.

```python
print(response.text[:300])
```

`response.text` is the content of the response as a string. Here it is the  
HTML code of the page, the same code you see in your browser when you choose  
*View page source*. It is long, so we print only the first 300 characters.

**Try it:** Download `https://www.python.org` and print the length of the  
text with `len(response.text)`.


## Step 2: The response object

The response object has many useful attributes. Let us look at the most  
important ones.

```python
import requests

response = requests.get('https://httpbin.org/get', timeout=10)

print('status_code:', response.status_code)
print('ok:         ', response.ok)
print('url:        ', response.url)
print('encoding:   ', response.encoding)
print('elapsed:    ', response.elapsed.total_seconds(), 'seconds')
print('type:       ', response.headers['Content-Type'])
print('length:     ', len(response.content), 'bytes')
print()

data = response.json()
print(data['headers']['User-Agent'])
```

```
$ python response.py
status_code: 200
ok:          True
url:         https://httpbin.org/get
encoding:    utf-8
elapsed:     0.412 seconds
type:        application/json
length:      300 bytes

python-requests/2.32.3
```

| Attribute | Meaning |
|-----------|---------|
| `status_code` | the status code, e.g. `200` |
| `ok` | `True` if the status code is below 400 (success or redirect) |
| `url` | the final address of the response |
| `headers` | the response headers, like a dictionary |
| `encoding` | the text encoding, e.g. `utf-8` |
| `elapsed` | how long the request took |
| `text` | the content as a **string** — for web pages, JSON, plain text |
| `content` | the content as **bytes** — for images, PDFs, zip files |
| `json()` | the content read as JSON → Python data |

Look at the last printed line: httpbin tells us the `User-Agent` header our  
program sent. By default, `requests` introduces itself as  
`python-requests` and its version.

> **Note:** `text` and `json()` work only for text data. For an image or a  
> PDF, always use `content`. We do this in Step 8.


## Step 3: Query parameters

Many addresses take parameters after the `?`. We could write them into the  
address ourselves, but it is easier and safer to pass a dictionary.

```python
import requests

params = {
    'city': 'Banská Bystrica',
    'days': 3,
    'units': ['metric', 'short'],
}

response = requests.get('https://httpbin.org/get', params=params, timeout=10)

print(response.url)
print(response.json()['args'])
```

```
$ python params.py
https://httpbin.org/get?city=Bansk%C3%A1+Bystrica&days=3&units=metric&units=short
{'city': 'Banská Bystrica', 'days': '3', 'units': ['metric', 'short']}
```

Look at the address that `requests` built:

- the space became `+`, and `á` became `%C3%A1`. Addresses can contain only  
  a few safe characters, so everything else must be **encoded**. `requests`  
  does it for us. If we wrote the address by hand, we would have to do it  
  ourselves, and it is easy to get wrong.  
- the number `3` was turned into text: everything in an address is text.  
- a list gives the same parameter several times: `units=metric&units=short`.

httpbin sends back the parameters it received under `args`, so we can check  
that everything arrived correctly.

**Try it:** Add a parameter with the value `rock & roll`. How is the `&`  
written in the address? Why can it not stay `&`?


## Step 4: Headers

We can send our own headers with the `headers` parameter. The most common  
one is `User-Agent`, which tells the server who we are.

```python
import requests

headers = {
    'User-Agent': 'PythonCourse/1.0 (student project; contact: me@example.com)',
    'Accept-Language': 'sk',
}

response = requests.get('https://httpbin.org/headers', headers=headers, timeout=10)

for name, value in response.json()['headers'].items():
    print(f'{name}: {value}')
```

```
$ python headers.py
Accept: */*
Accept-Encoding: gzip, deflate
Accept-Language: sk
Host: httpbin.org
User-Agent: PythonCourse/1.0 (student project; contact: me@example.com)
...
```

Our headers arrived, next to the ones that `requests` adds by itself.

Why does this matter? Some servers refuse requests from unknown programs,  
and some services *require* a description of who is asking. For example,  
Wikipedia asks every program to send a `User-Agent` with a name and a  
contact. Let us use it to get a short summary of an article:

```python
import requests

headers = {'User-Agent': 'PythonCourse/1.0 (contact: me@example.com)'}

title = 'Bratislava'
url = f'https://en.wikipedia.org/api/rest_v1/page/summary/{title}'

response = requests.get(url, headers=headers, timeout=10)
response.raise_for_status()

page = response.json()

print(page['title'])
print(page['description'])
print()
print(page['extract'])
print()
print(page['content_urls']['desktop']['page'])
```

```
$ python wikipedia.py
Bratislava
Capital and largest city of Slovakia

Bratislava is the capital and largest city of Slovakia ...

https://en.wikipedia.org/wiki/Bratislava
```

`raise_for_status()` checks the status code and raises an error if the  
request failed. We look at it closely in the next step.

**Try it:** Use `sk.wikipedia.org` instead of `en.wikipedia.org`, and the  
title `Košice`.


## Step 5: Timeouts and errors

Many things can go wrong on the internet. Let us see what happens, one  
problem at a time.

### An error status code

```python
import requests

response = requests.get('https://httpbin.org/status/404', timeout=10)

print(response.status_code)
print(response.ok)

response.raise_for_status()
print('This line is never reached')
```

```
404
False
Traceback (most recent call last):
  ...
requests.exceptions.HTTPError: 404 Client Error: NOT FOUND for url: https://httpbin.org/status/404
```

Important: an error status code is **not** an exception by itself. The  
request worked, and the server answered *"not found"*. `requests` gives us  
the response and lets us decide. `raise_for_status()` turns an error  
status code (4xx or 5xx) into an exception, `HTTPError`.

### A slow server

```python
import requests

try:
    response = requests.get('https://httpbin.org/delay/5', timeout=2)
except requests.exceptions.Timeout:
    print('The server did not answer within 2 seconds.')
```

`/delay/5` answers after 5 seconds, but we wait only 2.

### Putting it all together

All exceptions from `requests` have a common parent,  
`requests.exceptions.RequestException`. We can catch the specific ones  
first, and the parent last for everything else:

```python
import requests


def fetch(url):

    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
        return response

    except requests.exceptions.HTTPError as e:
        print(f'HTTP error: {e}')

    except requests.exceptions.Timeout:
        print(f'Timeout: {url}')

    except requests.exceptions.ConnectionError:
        print(f'Cannot connect: {url}')

    except requests.exceptions.RequestException as e:
        print(f'Something else went wrong: {e}')

    return None


for url in ['https://httpbin.org/get',
            'https://httpbin.org/status/500',
            'https://httpbin.org/delay/10',
            'https://no-such-server.example',
            'htps://httpbin.org/get']:

    response = fetch(url)

    if response is not None:
        print(f'OK: {url}')
```

```
$ python errors.py
OK: https://httpbin.org/get
HTTP error: 500 Server Error: INTERNAL SERVER ERROR for url: https://httpbin.org/status/500
Timeout: https://httpbin.org/delay/10
Cannot connect: https://no-such-server.example
Something else went wrong: No connection adapters were found for 'htps://httpbin.org/get'
```

| Exception | When |
|-----------|------|
| `HTTPError` | `raise_for_status()` found a 4xx or 5xx status code |
| `Timeout` | the server did not answer in time |
| `ConnectionError` | the server cannot be reached: you are offline, or the address does not exist |
| `RequestException` | the parent of all of them, e.g. a wrong address like `htps://` |


## Step 6: Send data with POST

So far we have only read data. Now we send some. There are two common ways  
to send data with `POST`, and it is important to know the difference.

```python
import requests

user = {'name': 'Zuzana', 'age': 22}

response = requests.post('https://httpbin.org/post', data=user, timeout=10)
answer = response.json()

print('Sent with data=')
print('    Content-Type:', answer['headers']['Content-Type'])
print('    form:', answer['form'])
print('    json:', answer['json'])
print()

response = requests.post('https://httpbin.org/post', json=user, timeout=10)
answer = response.json()

print('Sent with json=')
print('    Content-Type:', answer['headers']['Content-Type'])
print('    form:', answer['form'])
print('    json:', answer['json'])
```

```
$ python post.py
Sent with data=
    Content-Type: application/x-www-form-urlencoded
    form: {'age': '22', 'name': 'Zuzana'}
    json: None

Sent with json=
    Content-Type: application/json
    form: {}
    json: {'age': 22, 'name': 'Zuzana'}
```

| | `data=` | `json=` |
|---|---|---|
| sends the data as | a **web form**: `name=Zuzana&age=22` | **JSON**: `{"name": "Zuzana", "age": 22}` |
| `Content-Type` | `application/x-www-form-urlencoded` | `application/json` |
| numbers arrive as | text (`'22'`) | numbers (`22`) |
| typical use | HTML forms on web pages | APIs |

Which one should you use? The one the server expects. Most modern APIs  
expect JSON. Classic web forms expect form data. The documentation of the  
service tells you.

> **Watch out:** `params=` is something else again. It puts data into the  
> **address** (the query string). `data=` and `json=` put data into the  
> **body** of the request, which is not visible in the address.

**Try it:** Send the dictionary with `params=` to `https://httpbin.org/get`.  
Where does it appear in httpbin's answer?


## Step 7: PUT, PATCH, DELETE, and HEAD

Every HTTP method has its own function in `requests`. They all work the  
same way as `get` and `post`.

```python
import requests

API = 'https://jsonplaceholder.typicode.com'

response = requests.put(f'{API}/posts/1',
                        json={'id': 1, 'title': 'New title', 'body': 'New text', 'userId': 1},
                        timeout=10)
print('PUT   ', response.status_code, response.json())

response = requests.patch(f'{API}/posts/1', json={'title': 'Only the title'}, timeout=10)
print('PATCH ', response.status_code, response.json()['title'])

response = requests.delete(f'{API}/posts/1', timeout=10)
print('DELETE', response.status_code)

response = requests.head('https://www.python.org', timeout=10)
print('HEAD  ', response.status_code, response.headers['Content-Type'], len(response.content))
```

```
$ python methods.py
PUT    200 {'id': 1, 'title': 'New title', 'body': 'New text', 'userId': 1}
PATCH  200 Only the title
DELETE 200
HEAD   200 text/html; charset=utf-8 0
```

We use [JSONPlaceholder](https://jsonplaceholder.typicode.com), a fake API  
for practising. It answers as if it changed the data, but nothing is really  
saved, so we cannot break anything.

- `PUT` sends the **whole** new version of the post.  
- `PATCH` sends only the part that changes.  
- `DELETE` deletes the post.  
- `HEAD` returns the headers but **no content** (`len(response.content)` is  
  `0`). It is a fast way to check that a page exists, or how big a file is,  
  without downloading it.


## Step 8: Download a file

Images, PDFs, and zip files are not text. We save them with  
`response.content` (bytes) and open the file in **binary** mode (`'wb'`).

```python
import requests

url = 'https://httpbin.org/image/png'

response = requests.get(url, timeout=10)
response.raise_for_status()

content_type = response.headers['Content-Type']
print(f'Type: {content_type}, size: {len(response.content)} bytes')

if content_type == 'image/png':
    with open('downloaded.png', 'wb') as f:
        f.write(response.content)
    print('Saved downloaded.png')
else:
    print('This is not a PNG image')
```

```
$ python download.py
Type: image/png, size: 8090 bytes
Saved downloaded.png
```

Open `downloaded.png`. You should see a picture of a pig.

- `'wb'` means **w**rite **b**inary. Bytes must be written in binary mode.  
  With `'w'` you get an error.  
- Checking `Content-Type` first is a good habit: sometimes a server sends an  
  HTML error page instead of the file you expected.

**Try it:** Download `https://httpbin.org/image/jpeg` and save it as a  
`.jpg` file. (In the images lesson, you learned to open it with Pillow.)


## Step 9: Download a big file with a progress bar

`response.content` keeps the whole file in memory. For a file of hundreds of  
megabytes, that is a bad idea. With `stream=True`, we can download the file  
**piece by piece** and write each piece to disk right away. As a bonus, we  
can show the progress.

```python
import requests

url = 'https://www.python.org/ftp/python/3.13.1/Python-3.13.1.tgz'
filename = url.split('/')[-1]

with requests.get(url, stream=True, timeout=10) as response:

    response.raise_for_status()

    total = int(response.headers.get('Content-Length', 0))
    downloaded = 0

    with open(filename, 'wb') as f:

        for chunk in response.iter_content(chunk_size=64 * 1024):

            f.write(chunk)
            downloaded += len(chunk)

            if total:
                percent = downloaded * 100 / total
                bar = '#' * int(percent // 4)
                print(f'\r[{bar:<25}] {percent:5.1f} %', end='')

print(f'\nSaved {filename}: {downloaded / 1024 / 1024:.1f} MB')
```

```
$ python big_download.py
[#########################] 100.0 %
Saved Python-3.13.1.tgz: ... MB
```

Step by step:

- `url.split('/')[-1]` takes the last part of the address as the file name.  
- `stream=True` tells `requests` not to download the content yet.  
- We use `requests.get` in a `with` statement, so the connection is closed  
  properly at the end, even if something goes wrong.  
- `Content-Length` is the size of the file in bytes. Not every server sends  
  it, so we use `get` with the default `0`, and show the progress only if  
  we know the size.  
- `iter_content(chunk_size=64 * 1024)` gives us the file in pieces of 64 KB.  
- `'\r'` moves the cursor back to the start of the line, so the progress  
  bar is redrawn in place instead of printing hundreds of lines.  
  `end=''` prevents a new line.

**Try it:** Also print the download speed in MB per second. Hint: use  
`time.perf_counter()` at the start and at each step.


## Step 10: Redirects

When a page moves to a new address, the server answers with a **redirect**  
(status code 301 or 302) and the new address. `requests` follows redirects  
automatically.

```python
import requests

response = requests.get('http://github.com', timeout=10)

print('Final URL:  ', response.url)
print('Status code:', response.status_code)
print('Redirects:  ')

for r in response.history:
    print(f'    {r.status_code} {r.url} -> {r.headers["Location"]}')
```

```
$ python redirects.py
Final URL:   https://github.com/
Status code: 200
Redirects:
    301 http://github.com/ -> https://github.com/
```

We asked for `http://` (not encrypted), and GitHub redirected us to  
`https://`. `response.history` is a list of all the redirect responses on  
the way.

To see the redirect itself without following it, use  
`allow_redirects=False`:

```python
response = requests.get('http://github.com', allow_redirects=False, timeout=10)
print(response.status_code, response.headers['Location'])    # 301 https://github.com/
```

This is useful, for example, to find out where a short link  
(like `bit.ly/...`) really leads.


## Step 11: Sessions and cookies

HTTP has no memory: every request is independent. Yet when you log in to a  
website, it remembers you on the next page. How? With **cookies**: small  
pieces of data that the server sends, and the browser sends back with every  
following request.

`requests.get` alone forgets cookies after each request. A **session**  
remembers them, like a browser does.

```python
import requests

requests.get('https://httpbin.org/cookies/set/language/sk', timeout=10)
response = requests.get('https://httpbin.org/cookies', timeout=10)
print('Without a session:', response.json())

with requests.Session() as session:

    session.get('https://httpbin.org/cookies/set/language/sk', timeout=10)
    response = session.get('https://httpbin.org/cookies', timeout=10)
    print('With a session:   ', response.json())

    print('Cookies kept:     ', session.cookies.get_dict())
```

```
$ python session.py
Without a session: {'cookies': {}}
With a session:    {'cookies': {'language': 'sk'}}
Cookies kept:      {'language': 'sk'}
```

- `/cookies/set/language/sk` makes httpbin send a cookie `language=sk`.  
- `/cookies` shows which cookies we sent back.  
- Without a session, the cookie is lost. With a session, it is sent back  
  automatically.

A session has two more advantages:

- **Common settings.** Headers set on the session are sent with every  
  request:

  ```python  
  session.headers.update({'User-Agent': 'PythonCourse/1.0'})  
  ```

- **Speed.** A session reuses the same connection to the server. When you  
  send many requests to the same server, this is noticeably faster.


## Step 12: Logging in

Many services want to know who you are. There are two common ways.

### Basic authentication

The simplest way: a name and a password sent with every request.

```python
import requests

url = 'https://httpbin.org/basic-auth/anna/secret123'

response = requests.get(url, timeout=10)
print(response.status_code)

response = requests.get(url, auth=('anna', 'secret123'), timeout=10)
print(response.status_code, response.json())
```

```
$ python basic_auth.py
401
200 {'authenticated': True, 'user': 'anna'}
```

Without the name and password, we get `401 Unauthorized`. With  
`auth=(name, password)`, we are let in. (httpbin takes the expected name and  
password from the address, so we can practise.)

### Tokens

Most APIs use a **token** (also called an API key): a long secret string  
that you get when you register. It is usually sent in the `Authorization`  
header:

```python
import os
import requests

token = os.environ.get('API_TOKEN')

if token is None:
    print('Set the API_TOKEN environment variable first.')
else:
    headers = {'Authorization': f'Bearer {token}'}
    response = requests.get('https://httpbin.org/bearer', headers=headers, timeout=10)
    print(response.status_code, response.json())
```

```
$ export API_TOKEN=abc123          # Linux, macOS
> $env:API_TOKEN = "abc123"        # Windows PowerShell

$ python token.py
200 {'authenticated': True, 'token': 'abc123'}
```

> **Watch out:** **Never write passwords or tokens directly into your  
> code.** Code gets copied, shared, and uploaded to GitHub, and then  
> anyone can use your account. Keep secrets outside the code, for example  
> in an **environment variable**, and read it with `os.environ.get`.


## Step 13: Read a web page

`response.text` of a web page is HTML code. Let us find something in it:  
the title of the page and all the links. For this simple task, string  
methods and a regular expression are enough.

```python
import re
import requests

response = requests.get('https://www.python.org', timeout=10)
response.raise_for_status()

html = response.text

start = html.find('<title>') + len('<title>')
end = html.find('</title>')
print('Title:', html[start:end].strip())

links = re.findall(r'href="(https://[^"]+)"', html)
unique = sorted(set(links))

print(f'{len(unique)} different links to https:// pages, for example:')
for link in unique[:10]:
    print('   ', link)
```

```
$ python page.py
Title: Welcome to Python.org
... different links to https:// pages, for example:
    https://blog.python.org
    https://discuss.python.org/
    ...
```

- `html.find('<title>')` returns the position where `<title>` starts. We  
  add its length to get the position right after it.  
- `re.findall(r'href="(https://[^"]+)"', html)` finds all `href="..."`  
  attributes that start with `https://`. The part in parentheses is what  
  we get back. `[^"]+` means *one or more characters that are not a quote*.  
- `set` removes duplicates, `sorted` sorts the result.

For more serious work with web pages (*web scraping*), use the  
**BeautifulSoup** library (`pip install beautifulsoup4`). It understands  
the structure of HTML, so you can say *"give me all links in the menu"*  
instead of writing regular expressions.

> **Be polite.** Before you download pages from a website with a program,  
> check its terms of use and its `robots.txt` file (for example  
> `https://www.python.org/robots.txt`), which says what robots may do.  
> Never send many requests quickly: add a pause between them  
> (see Step 15). And if a site offers an API, use the API instead.


## Step 14: Check many links

A practical tool: check a list of addresses and report which ones work.  
Website owners use such tools to find broken links.

```python
import requests

urls = [
    'https://www.python.org',
    'https://docs.python.org/3/',
    'https://httpbin.org/status/404',
    'https://httpbin.org/status/503',
    'http://github.com',
    'https://this-domain-does-not-exist-12345.com',
]


def check(session, url):

    try:
        response = session.head(url, allow_redirects=True, timeout=10)

        if response.status_code == 405:
            response = session.get(url, timeout=10)

        if response.ok:
            return 'OK', response.status_code
        return 'BROKEN', response.status_code

    except requests.exceptions.RequestException as e:
        return 'ERROR', type(e).__name__


with requests.Session() as session:

    session.headers.update({'User-Agent': 'PythonCourse-LinkChecker/1.0'})

    for url in urls:
        result, detail = check(session, url)
        print(f'{result:<7} {str(detail):<16} {url}')
```

```
$ python link_checker.py
OK      200              https://www.python.org
OK      200              https://docs.python.org/3/
BROKEN  404              https://httpbin.org/status/404
BROKEN  503              https://httpbin.org/status/503
OK      200              http://github.com
ERROR   ConnectionError  https://this-domain-does-not-exist-12345.com
```

- We use `HEAD`, because we only need the status code, not the content.  
  This is much faster for big pages.  
- A few servers do not allow `HEAD` and answer `405 Method Not Allowed`.  
  Then we try `GET` instead.  
- `allow_redirects=True`: `head` does **not** follow redirects by default  
  (unlike `get`), so we turn it on.  
- The function returns a **tuple** of two values, which we unpack into  
  `result, detail`.  
- `type(e).__name__` gives the name of the exception, like  
  `ConnectionError`.

**Try it:** Read the addresses from a text file `urls.txt` (one per line)  
instead of a list, and save the broken ones to `broken.txt`.


## Step 15: Try again, and slow down

Sometimes a request fails only by chance: the network was down for a  
moment, or the server was busy (`503`), or we asked too often (`429`).  
Then it makes sense to wait a moment and **try again**.

```python
import time
import requests


def get_with_retry(url, attempts=3, wait=2):

    for attempt in range(1, attempts + 1):

        try:
            response = requests.get(url, timeout=10)

            if response.status_code not in (429, 500, 502, 503, 504):
                return response

            print(f'Attempt {attempt}: status {response.status_code}')

        except (requests.exceptions.ConnectionError, requests.exceptions.Timeout) as e:
            print(f'Attempt {attempt}: {type(e).__name__}')

        if attempt < attempts:
            print(f'    waiting {wait} s...')
            time.sleep(wait)
            wait *= 2

    return None


response = get_with_retry('https://httpbin.org/status/503')
print('Result:', response)

response = get_with_retry('https://httpbin.org/get')
print('Result:', response)
```

```
$ python retry.py
Attempt 1: status 503
    waiting 2 s...
Attempt 2: status 503
    waiting 4 s...
Attempt 3: status 503
Result: None
Result: <Response [200]>
```

- We retry only for problems that may go away by themselves: a busy server  
  (5xx), too many requests (429), and network problems. A `404` will not  
  change if we ask again, so we return it right away.  
- `wait *= 2` doubles the waiting time after each failure: 2, 4, 8  
  seconds... This gives the server time to recover. It is called  
  **exponential backoff**.  
- `time.sleep(wait)` pauses the program.

When you send many requests to one server (for example, in a loop over  
100 pages), always add a short pause between them, such as  
`time.sleep(1)`. A program can send requests much faster than a person,  
and a server may block you if you overload it.


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ModuleNotFoundError: No module named 'requests'` | `requests` is not installed | `pip install requests` |
| The program hangs and never ends | No timeout, and the server does not answer | Always use `timeout=10` |
| The program continues with an error page | An error status code is not an exception | Call `response.raise_for_status()` |
| `MissingSchema: Invalid URL 'example.com'` | The address has no `https://` | Write the full address |
| `JSONDecodeError` from `response.json()` | The answer is not JSON (often an HTML error page) | Check `status_code` and `headers['Content-Type']` first |
| `TypeError: write() argument must be str, not bytes` | Writing `content` to a file opened with `'w'` | Open the file with `'wb'` |
| A downloaded image is broken | Saved `response.text` instead of `response.content` | Use `content` for binary files |
| The server answers `401` | Not logged in | Send `auth=` or the token header |
| The server answers `403` | Not allowed; sometimes a missing `User-Agent` | Check the API documentation; send a `User-Agent` |
| The server answers `429` | Too many requests | Slow down: `time.sleep()` between requests |
| Strange characters like `Ã¡` in `text` | The server sent a wrong encoding | Set `response.encoding = 'utf-8'` before reading `text` |
| The cookie is not remembered | Separate `requests.get` calls | Use `requests.Session()` |
| Login data is visible on GitHub | Password or token in the code | Use environment variables |


## Summary

- The **client** sends a **request**, the **server** sends a **response**.  
  They speak HTTP (HTTPS when encrypted).  
- A request has a **method** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`,  
  `HEAD`), a **URL**, **headers**, and sometimes a **body**.  
- A response has a **status code**, **headers**, and **content**.  
- `requests.get(url, params=..., headers=..., timeout=10)` reads data;  
  `requests.post(url, data=...)` sends a form, `json=...` sends JSON.  
- `response.text` for text, `response.content` for files,  
  `response.json()` for JSON.  
- `raise_for_status()` turns error codes into exceptions; catch  
  `requests.exceptions.RequestException` for network problems.  
- `stream=True` and `iter_content` download big files in pieces.  
- A `Session` keeps cookies and settings between requests.  
- Use `auth=` or an `Authorization` header to log in. Keep secrets out of  
  your code.  
- Be polite: identify yourself with `User-Agent`, pause between requests,  
  and retry carefully.


## Exercises

1. **Status explorer.** Ask the user for a status code, request  
   `https://httpbin.org/status/<code>`, and print the code, the `ok` value,  
   and `response.reason` (the text after the code, like `NOT FOUND`).  
2. **Page size.** For a list of five websites, print how long the response  
   took (`elapsed`) and how many kilobytes the page has. Sort them from the  
   smallest to the biggest.  
3. **Image downloader.** Download the images `https://httpbin.org/image/png`,  
   `.../image/jpeg`, and `.../image/webp`. Use the `Content-Type` header to  
   choose the correct file extension for each.  
4. **Wikipedia lookup.** Ask the user for a topic, print the summary from  
   Wikipedia (Step 4), and handle the case when the article does not exist  
   (status code `404`).  
5. **Form sender.** Ask the user for a name, an email, and a message, and  
   send them to `https://httpbin.org/post` as form data. Print what httpbin  
   received.  
6. **Session login.** Using a `Session` with `session.auth = ('anna', 'secret123')`,  
   send three requests to `https://httpbin.org/basic-auth/anna/secret123` and  
   count how many were successful.  
7. **Link checker from a page.** Combine Steps 13 and 14: find all links on  
   a web page and check which of them are broken. Add `time.sleep(0.5)`  
   between the requests.  
8. **Polite downloader.** Write a function `download(url, filename)` that  
   uses `stream=True`, retries up to three times (Step 15), and prints the  
   progress (Step 9).
