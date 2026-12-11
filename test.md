# Examples


```sql
CREATE TABLE cars(id INTEGER PRIMARY KEY, name TEXT, price INTEGER);
INSERT INTO cars(name, price) VALUES('Audi', 52642);
INSERT INTO cars(name, price) VALUES('Mercedes', 57127);
INSERT INTO cars(name, price) VALUES('Skoda', 9000);
INSERT INTO cars(name, price) VALUES('Volvo', 29000);
INSERT INTO cars(name, price) VALUES('Bentley', 350000);
INSERT INTO cars(name, price) VALUES('Citroen', 21000);
INSERT INTO cars(name, price) VALUES('Hummer', 41400);
INSERT INTO cars(name, price) VALUES('Volkswagen', 21600);
```


```python
import sqlite3

con = None

filename = 'cars.sql'

with open(filename, 'r') as fd:
    sql_script = fd.read()


try:
    con = sqlite3.connect(':memory:')
    cur = con.cursor()

    cur.executescript(sql_script)

    con.commit()

    cur.execute('SELECT * FROM cars WHERE id = 1')
    print(f'First car: {cur.fetchone()}')

except sqlite3.Error as e:
    if con:
        con.rollback()
    print(f'Error executing script: {e}')

finally:
    if con:
        con.close()
```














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
print(f'{dt:%d.%m.%Y %H:%M}')
print(f'{dt:%A, %d %B %Y}')
print(f'{dt:%I:%M %p}')
print(f'{dt:Day %j of the year, week %W}')
```


## File zipper

```python
# using AI model/tool create a simple Python tkinter app that searches for specified
# file type (txt, py, pdf etc) and then allows to create a ZIP from the found files

import threading
import zipfile
from pathlib import Path
import tkinter as tk
from tkinter import ttk, filedialog, messagebox


class FileZipperApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("File Finder & Zipper")
        self.geometry("760x500")
        self.minsize(560, 360)

        self.found_files: list[Path] = []
        self.dir_var = tk.StringVar(value=str(Path.home()))
        self.ext_var = tk.StringVar(value="txt")
        self.recursive_var = tk.BooleanVar(value=True)
        self.status_var = tk.StringVar(value="Ready")

        self._build_ui()

    def _build_ui(self):
        top = ttk.Frame(self, padding=10)
        top.pack(fill=tk.X)

        ttk.Label(top, text="Folder:").grid(row=0, column=0, sticky=tk.W)
        ttk.Entry(top, textvariable=self.dir_var).grid(row=0, column=1, sticky=tk.EW, padx=5)
        ttk.Button(top, text="Browse…", command=self.browse_dir).grid(row=0, column=2)

        ttk.Label(top, text="Extension(s):").grid(row=1, column=0, sticky=tk.W, pady=(8, 0))
        ext_entry = ttk.Entry(top, textvariable=self.ext_var, width=20)
        ext_entry.grid(row=1, column=1, sticky=tk.W, padx=5, pady=(8, 0))
        ext_entry.bind("<Return>", lambda e: self.search())
        ttk.Checkbutton(top, text="Include subfolders", variable=self.recursive_var).grid(
            row=1, column=1, sticky=tk.E, pady=(8, 0))
        self.search_btn = ttk.Button(top, text="Search", command=self.search)
        self.search_btn.grid(row=1, column=2, pady=(8, 0))
        ttk.Label(top, text="e.g. txt, py, pdf  (comma separated)", foreground="gray").grid(
            row=2, column=1, sticky=tk.W, padx=5)

        top.columnconfigure(1, weight=1)

        # Results list
        mid = ttk.Frame(self, padding=(10, 0))
        mid.pack(fill=tk.BOTH, expand=True)
        self.listbox = tk.Listbox(mid, selectmode=tk.EXTENDED)
        sb = ttk.Scrollbar(mid, orient=tk.VERTICAL, command=self.listbox.yview)
        self.listbox.configure(yscrollcommand=sb.set)
        self.listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        sb.pack(side=tk.RIGHT, fill=tk.Y)

        # Bottom buttons
        bottom = ttk.Frame(self, padding=10)
        bottom.pack(fill=tk.X)
        ttk.Button(bottom, text="Remove selected", command=self.remove_selected).pack(side=tk.LEFT)
        ttk.Button(bottom, text="Clear", command=self.clear).pack(side=tk.LEFT, padx=5)
        self.zip_btn = ttk.Button(bottom, text="Create ZIP…", command=self.create_zip)
        self.zip_btn.pack(side=tk.RIGHT)

        ttk.Label(self, textvariable=self.status_var, relief=tk.SUNKEN, anchor=tk.W,
                  padding=(5, 2)).pack(fill=tk.X, side=tk.BOTTOM)

    # --- actions ---------------------------------------------------------

    def browse_dir(self):
        d = filedialog.askdirectory(initialdir=self.dir_var.get() or None)
        if d:
            self.dir_var.set(d)

    def _parse_exts(self):
        exts = set()
        for part in self.ext_var.get().replace(";", ",").replace(" ", ",").split(","):
            part = part.strip().lower().lstrip("*").lstrip(".")
            if part:
                exts.add("." + part)
        return exts

    def search(self):
        root = Path(self.dir_var.get())
        if not root.is_dir():
            messagebox.showerror("Error", "Please select a valid folder.")
            return
        exts = self._parse_exts()
        if not exts:
            messagebox.showerror("Error", "Please enter at least one file extension.")
            return

        self.search_btn.config(state=tk.DISABLED)
        self.zip_btn.config(state=tk.DISABLED)
        self.status_var.set("Searching…")
        self.clear()
        threading.Thread(target=self._search_worker, args=(root, exts, self.recursive_var.get()),
                         daemon=True).start()

    def _search_worker(self, root: Path, exts: set, recursive: bool):
        results = []
        iterator = root.rglob("*") if recursive else root.glob("*")
        try:
            for p in iterator:
                try:
                    if p.suffix.lower() in exts and p.is_file():
                        results.append(p)
                except OSError:
                    continue
        except OSError:
            pass
        self.after(0, self._search_done, sorted(results))

    def _search_done(self, results):
        self.found_files = results
        for p in results:
            self.listbox.insert(tk.END, str(p))
        self.search_btn.config(state=tk.NORMAL)
        self.zip_btn.config(state=tk.NORMAL)
        self.status_var.set(f"Found {len(results)} file(s)")

    def remove_selected(self):
        for i in reversed(self.listbox.curselection()):
            self.listbox.delete(i)
            del self.found_files[i]
        self.status_var.set(f"{len(self.found_files)} file(s) in list")

    def clear(self):
        self.listbox.delete(0, tk.END)
        self.found_files = []
        self.status_var.set("Ready")

    def create_zip(self):
        if not self.found_files:
            messagebox.showinfo("Nothing to zip", "Search for files first.")
            return
        target = filedialog.asksaveasfilename(
            defaultextension=".zip", filetypes=[("ZIP archive", "*.zip")],
            initialfile="files.zip")
        if not target:
            return

        base = Path(self.dir_var.get())
        target_path = Path(target).resolve()
        try:
            with zipfile.ZipFile(target_path, "w", zipfile.ZIP_DEFLATED) as zf:
                for p in self.found_files:
                    if p.resolve() == target_path:
                        continue  # don't zip the archive into itself
                    try:
                        arcname = p.relative_to(base)
                    except ValueError:
                        arcname = p.name
                    zf.write(p, arcname)
        except OSError as e:
            messagebox.showerror("Error", f"Could not create ZIP:\n{e}")
            return

        self.status_var.set(f"Created {target_path} with {len(self.found_files)} file(s)")
        messagebox.showinfo("Done", f"ZIP created:\n{target_path}")


if __name__ == "__main__":
    FileZipperApp().mainloop()
```



## Opakovanie

The `users.csv` file

```csv
id,first_name,last_name,occupation,salary
1,John,Doe,gardener,2340
2,Lucia,Smith,teacher,1200
3,Tomas,Novak,programmer,3200
4,Jana,Martincekova,teacher,1800
```


The `books.json` file:

```json
[
    {"id": 1, "title": "The Hobbit", "author": "J. R. R. Tolkien", "year": 1937, "price": 12.99},
    {"id": 2, "title": "1984", "author": "George Orwell", "year": 1949, "price": 9.50},
    {"id": 3, "title": "Dune", "author": "Frank Herbert", "year": 1965, "price": 14.20},
    {"id": 4, "title": "Brave New World", "author": "Aldous Huxley", "year": 1932, "price": 8.75},
    {"id": 5, "title": "The Martian", "author": "Andy Weir", "year": 2011, "price": 11.30},
    {"id": 6, "title": "Neuromancer", "author": "William Gibson", "year": 1984, "price": 10.90}
]
```

```python
# with requests read example.com
# print status code
# print body content

import requests

# write these int numbers.csv
import csv

nums = [[1, 2, 3, 4, 5, 6], [7, 8, 9, 10, 11, 12], [13, 14, 15, 16, 17, 18]]

# read users.csv into a list of User objects, use dataclasses
# print min, max of salaries
import csv

filename = 'users.csv'


# read books.json into a list of Book objects, use dataclasses
# print min, max of prices
import json
from dataclasses import dataclass


# using AI model/tool create a simple Python tkinter app that searches for specified
# file type (txt, py, pdf etc) and then allows to create a ZIP from the found files
```

## Riesenia

```python
# with requests read example.com
# print status code
# print body content

import requests

url = 'https://example.com'

resp = requests.get(url, timeout=15)

print(resp.status_code)
print(resp.ok)

print(resp.content) # for binary content
print(resp.text)

# ------------------------------------

# write these int numbers.csv
import csv

filename = 'numbers.csv'

nums = [[1, 2, 3, 4, 5, 6], [7, 8, 9, 10, 11, 12], [13, 14, 15, 16, 17, 18]]

with open(filename, 'w', newline='') as fd:

    writer = csv.writer(fd)

    # for nested in nums:
    #     writer.writerow(nested)

    writer.writerows(nums)

# ------------------------------------

import csv
from dataclasses import dataclass

@dataclass
class User:
    _id: int
    first_name: str
    last_name: str
    occupation: str
    salary: int


filename = 'users.csv'
users = []

with open(filename, 'r') as fd:

    reader = csv.reader(fd)
    next(reader)

    for row in reader:
        _id = int(row[0])
        first_name = row[1]
        last_name = row[2]
        occupation = row[3]
        salary = int(row[4])

        u = User(_id, first_name, last_name, occupation, salary)
        users.append(u)


    print(users)
    salaries = [user.salary for user in users]
    print(salaries)
    print(min(salaries), max(salaries))

# ------------------------------------------



# read books.json into a list of Book objects, use dataclasses
# print min, max of prices
import json
from dataclasses import dataclass

@dataclass
class Book:
    id: int
    title: str
    author: str
    year: int
    price: float

books = []
filename = 'books.json'

with open(filename, 'r') as fd:

    data = json.load(fd)
    print(data)

    for row in data:
        # _id = row['id']
        # title = row['title']
        # author = row['author']
        # year = row['year']
        # price = row['price']

        # book = Book(_id, title, author, year, price)

        book = Book(**row)
        books.append(book)

    print(books)

    prices = [book.price for book in books]
    print(prices)
    print(min(prices), max(prices))

```




## Image viewer

```python
"""Jednoduchý prehliadač obrázkov v tkinter (s knižnicou Pillow).

Ovládanie:
    Ctrl+O        otvoriť obrázok
    ← / →         predchádzajúci / nasledujúci obrázok v priečinku
    + / -         priblížiť / oddialiť
    0             prispôsobiť oknu
    R             otočiť o 90°
    F11           celá obrazovka
    Esc           ukončiť celú obrazovku / zavrieť
"""

import sys
import tkinter as tk
from pathlib import Path
from tkinter import filedialog, messagebox

from PIL import Image, ImageTk

EXTENSIONS = {'.png', '.jpg', '.jpeg', '.gif', '.bmp', '.webp', '.tif', '.tiff', '.ico'}


class ImageViewer:

    def __init__(self, root):
        self.root = root
        self.root.title('Prehliadač obrázkov')
        self.root.geometry('900x650+200+100')

        self.files = []
        self.index = -1
        self.image = None      # pôvodný obrázok (PIL)
        self.photo = None      # zobrazený obrázok (musí sa držať referencia)
        self.zoom = None       # None = prispôsobiť oknu
        self.fullscreen = False

        self.create_widgets()
        self.bind_keys()

    def create_widgets(self):
        toolbar = tk.Frame(self.root, bd=1, relief=tk.RAISED)
        buttons = [
            ('Otvoriť', self.open_file),
            ('◀', self.prev_image),
            ('▶', self.next_image),
            ('＋', self.zoom_in),
            ('－', self.zoom_out),
            ('Prispôsobiť', self.fit),
            ('Otočiť', self.rotate),
        ]
        for text, cmd in buttons:
            tk.Button(toolbar, text=text, command=cmd, relief=tk.FLAT,
                      padx=8).pack(side=tk.LEFT, padx=2, pady=2)
        toolbar.pack(side=tk.TOP, fill=tk.X)

        self.status = tk.Label(self.root, text='Otvorte obrázok (Ctrl+O)',
                               anchor=tk.W, bd=1, relief=tk.SUNKEN, padx=5)
        self.status.pack(side=tk.BOTTOM, fill=tk.X)

        frame = tk.Frame(self.root)
        frame.pack(fill=tk.BOTH, expand=True)

        self.canvas = tk.Canvas(frame, bg='#2b2b2b', highlightthickness=0)
        hbar = tk.Scrollbar(frame, orient=tk.HORIZONTAL, command=self.canvas.xview)
        vbar = tk.Scrollbar(frame, orient=tk.VERTICAL, command=self.canvas.yview)
        self.canvas.configure(xscrollcommand=hbar.set, yscrollcommand=vbar.set)

        self.canvas.grid(row=0, column=0, sticky='nsew')
        vbar.grid(row=0, column=1, sticky='ns')
        hbar.grid(row=1, column=0, sticky='ew')
        frame.rowconfigure(0, weight=1)
        frame.columnconfigure(0, weight=1)

        self.canvas.bind('<Configure>', lambda e: self.show())

    def bind_keys(self):
        r = self.root
        r.bind('<Control-o>', lambda e: self.open_file())
        r.bind('<Left>', lambda e: self.prev_image())
        r.bind('<Right>', lambda e: self.next_image())
        r.bind('<plus>', lambda e: self.zoom_in())
        r.bind('<KP_Add>', lambda e: self.zoom_in())
        r.bind('<minus>', lambda e: self.zoom_out())
        r.bind('<KP_Subtract>', lambda e: self.zoom_out())
        r.bind('0', lambda e: self.fit())
        r.bind('r', lambda e: self.rotate())
        r.bind('<F11>', lambda e: self.toggle_fullscreen())
        r.bind('<Escape>', lambda e: self.escape())
        self.canvas.bind('<Control-MouseWheel>',
                         lambda e: self.zoom_in() if e.delta > 0 else self.zoom_out())

    # --- načítanie súborov ---

    def open_file(self):
        types = ' '.join('*' + ext for ext in sorted(EXTENSIONS))
        path = filedialog.askopenfilename(
            title='Otvoriť obrázok',
            filetypes=[('Obrázky', types), ('Všetky súbory', '*.*')])
        if path:
            self.load_path(Path(path))

    def load_path(self, path):
        folder = path.parent
        self.files = sorted(
            (p for p in folder.iterdir() if p.suffix.lower() in EXTENSIONS),
            key=lambda p: p.name.lower())
        self.index = self.files.index(path) if path in self.files else 0
        self.load_current()

    def load_current(self):
        if not self.files:
            return
        path = self.files[self.index]
        try:
            img = Image.open(path)
            img.load()
        except Exception as ex:
            messagebox.showerror('Chyba', f'Nepodarilo sa otvoriť {path.name}:\n{ex}')
            return
        self.image = img
        self.zoom = None
        self.root.title(f'{path.name} – Prehliadač obrázkov')
        self.show()

    # --- zobrazenie ---

    def current_scale(self):
        if self.zoom is not None:
            return self.zoom
        cw = max(self.canvas.winfo_width(), 1)
        ch = max(self.canvas.winfo_height(), 1)
        w, h = self.image.size
        return min(cw / w, ch / h, 1.0)  # malé obrázky nezväčšujeme

    def show(self):
        if self.image is None:
            return
        scale = self.current_scale()
        w, h = self.image.size
        new_size = (max(1, int(w * scale)), max(1, int(h * scale)))
        resample = Image.LANCZOS if scale < 1 else Image.NEAREST if scale >= 3 else Image.BILINEAR
        shown = self.image.resize(new_size, resample)
        self.photo = ImageTk.PhotoImage(shown)

        cw, ch = self.canvas.winfo_width(), self.canvas.winfo_height()
        self.canvas.delete('all')
        x, y = max(cw, new_size[0]) // 2, max(ch, new_size[1]) // 2
        self.canvas.create_image(x, y, image=self.photo, anchor=tk.CENTER)
        self.canvas.configure(scrollregion=(0, 0, max(cw, new_size[0]),
                                            max(ch, new_size[1])))
        self.update_status(scale)

    def update_status(self, scale):
        path = self.files[self.index]
        w, h = self.image.size
        size_kb = path.stat().st_size / 1024
        self.status.config(
            text=f'{self.index + 1}/{len(self.files)}   {path.name}   '
                 f'{w}×{h} px   {size_kb:.1f} KB   {self.image.mode}   '
                 f'{scale * 100:.0f} %')

    # --- akcie ---

    def next_image(self):
        if self.files:
            self.index = (self.index + 1) % len(self.files)
            self.load_current()

    def prev_image(self):
        if self.files:
            self.index = (self.index - 1) % len(self.files)
            self.load_current()

    def zoom_in(self):
        if self.image:
            self.zoom = min(self.current_scale() * 1.25, 10.0)
            self.show()

    def zoom_out(self):
        if self.image:
            self.zoom = max(self.current_scale() / 1.25, 0.05)
            self.show()

    def fit(self):
        if self.image:
            self.zoom = None
            self.show()

    def rotate(self):
        if self.image:
            self.image = self.image.rotate(-90, expand=True)
            self.show()

    def toggle_fullscreen(self):
        self.fullscreen = not self.fullscreen
        self.root.attributes('-fullscreen', self.fullscreen)

    def escape(self):
        if self.fullscreen:
            self.toggle_fullscreen()
        else:
            self.root.destroy()


def main():
    root = tk.Tk()
    viewer = ImageViewer(root)
    if len(sys.argv) > 1:
        path = Path(sys.argv[1]).resolve()
        root.after(100, lambda: viewer.load_path(path))
    root.mainloop()


if __name__ == '__main__':
    main()
```


## Unix words

```python
import requests

url = 'https://raw.githubusercontent.com/janbodnar/Python-Skolenie/refs/heads/master/data/unix-words.txt'

response = requests.get(url, timeout=10)
response.raise_for_status()

print(type(response.content))

content = response.text

all_words = content.splitlines()

words_q = [word for word in all_words if word.startswith(('q', 'Q'))]
words_x = [word for word in all_words if word.startswith(('x', 'X'))]


print('q words', len(words_q), words_q[50:80])
print('x words', len(words_x), words_x[20:50])
```




## test CSV priklad

```
id,first_name,last_name,occupation
1,John,Doe,gardener
2,Lucia,Smith,teacher
3,Tomas,Novak,programmer
4,Jana,Martincekova,teacher
```

### Reader

```python
import csv
from dataclasses import dataclass

@dataclass
class User:
    _id: int
    first_name: str
    last_name: str
    occupation: str


filename = 'users.csv'

users = []

with open(filename, 'r') as f:

    reader = csv.reader(f)
    next(reader)

    for row in reader:
        _id = int(row[0])
        first_name = row[1]
        last_name = row[2]
        occupation = row[3]

        u = User(_id, first_name, last_name, occupation)

        users.append(u)


for user in users:
    print(user)

print('-------------------------')

teachers = [user for user in users if user.occupation == 'teacher']
print(teachers)
```


## DictReader

```python
import csv
from dataclasses import dataclass

@dataclass
class User:
    _id: int
    first_name: str
    last_name: str
    occupation: str


filename = 'users.csv'

users = []

with open(filename, 'r') as f:

    reader = csv.DictReader(f)

    for row in reader:
        _id = int(row['id'])
        first_name = row['first_name']
        last_name = row['last_name']
        occupation = row['occupation']

        u = User(_id, first_name, last_name, occupation)

        users.append(u)


for user in users:
    print(user)

print('-------------------------')

teachers = [user for user in users if user.occupation == 'teacher']
print(teachers)
```



## Different delimiter

```python
import csv

with open('items.csv', newline='', encoding='utf-8') as f:

    words = []

    reader = csv.reader(f, delimiter='|')

    for row in reader:
        words.extend(row)


    print(words)
```



## Read CSV numbers

```python
import csv

with open('numbers.csv', newline='') as f:

    values = []

    reader = csv.reader(f)

    for row in reader:
        # print(row)

        for val in row:
            values.append(int(val))


    print(values)
    print(sum(values), max(values), min(values))
```







## Opakovanie

```python
# using slicing, print 60, 70, 80
# using slicing, replace 10, 20, 30 with 1, 2, 3
nums = [10, 20, 30, 40, 50, 60, 70, 80, 90]

# using slicing, print the last three values
# using slicing, print every second value
# using slicing, remove 35 and 45 from the list
nums2 = [5, 15, 25, 35, 45, 55, 65, 75, 85, 95]

# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

# find the largest number in the whole structure
# create a flat list of all numbers
data3 = [[3, 17, 8], [22, 5], [9, 14, 1, 6]]

# print randomly three words from the list
# sort words in ascending and descending orders
words1 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

# print one random word from the list
# shuffle the list and print it
words5 = ['forest', 'sun', 'ice', 'mountain', 'river', 'owl', 'cloud', 'stone']

# generate n random integers between 1 and 100
# print them together with their minimum, maximum and sorted order
n = 10

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10, -4, -6]

# select values divisible by 3
# select values greater than 10 and smaller than 50
# count how many values are even
vals2 = [3, 12, 7, 45, 18, 60, 9, 22, 51, 33, 4, 27]

# create a new list of cleaned words
words2 = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

# split the sentence into words without punctuation
# print the number of words
sentence = 'Hello, world! Python is great; learning it is fun.'

# filter words starting with 'w'
# filter words having 3 chars and starting with 's'
# transform words into uppercase and print them
words3 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words4 = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

# zapis udaje do suboru users.csv v tvare meno,vek
users = [('John', 34), ('Lucia', 27), ('Tomas', 45), ('Jana', 22)]

# pridaj tieto slova na koniec suboru words.txt
# vypis pocet riadkov v subore
words11 = ['river', 'stone']
```

## riesenia

```python
# using slicing, print 60, 70, 80
# using slicing, replace 10, 20, 30 with 1, 2, 3
nums = [10, 20, 30, 40, 50, 60, 70, 80, 90]

print(nums[5:8])
nums[:3] = [1, 2, 3]
print(nums)

# -------------------------

# using slicing, print the last three values
# using slicing, print every second value
# using slicing, remove 35 and 45 from the list
nums2 = [5, 15, 25, 35, 45, 55, 65, 75, 85, 95]

print(nums2[-3:])
print(nums2[::2])

nums2[3:5] = []
print(nums2)

# -------------------------

# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

total = 0

for nested in data:
    total += sum(nested)

print(total)

# -------------------------

# find the largest number in the whole structure
# create a flat list of all numbers
data3 = [[3, 17, 8], [22, 5], [9, 14, 1, 6]]

flat_data =  [e for nested in data3 for e in nested]
print(flat_data)
print(max(flat_data))

# -------------------------


# print randomly three words from the list
# sort words in ascending and descending orders
words1 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

import random

print(random.sample(words1, 3))

words1.sort()
print(words1)

words1.sort(reverse=True)
print(words1)


# -------------------------

# print one random word from the list
# shuffle the list and print it
words5 = ['forest', 'sun', 'ice', 'mountain', 'river', 'owl', 'cloud', 'stone']

import random

print(random.choice(words5))
random.shuffle(words5)

print(words5)

# -------------------------

# generate n random integers between 1 and 100
# print them together with their minimum, maximum and sorted order
n = 10
import random

random_vals = [random.randint(1, 100) for _ in range(10)]
print(random_vals)
print(min(random_vals), max(random_vals))
print(sorted(random_vals))

# -------------------------

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10, -4, -6]

vals_2 = [val for val in vals if val < 0 and val % 2 == 0]
print(vals_2)

vals_3 = [val for val in vals if val > 0 and val % 2 != 0]
print(vals_3)

# -------------------------

# select values greater than 10 and smaller than 50
# count how many values are even
vals2 = [3, 12, 7, 45, 18, 60, 9, 22, 51, 33, 4, 27]

vals4 = [val for val in vals2 if 10 < val < 50]
print(vals4)

print(len([val for val in vals2 if val % 2 == 0]))

# -------------------------

# create a new list of cleaned words
words2 = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

print([word.strip() for word in words2])

# -------------------------

# replace
# split the sentence into words without punctuation
# print the number of words
sentence = 'Hello, world! Python is great; learning it is fun.'
import string

print(sentence.split())

words = [part.strip(string.punctuation) for part in sentence.split()]
print(words)

# -------------------------

# filter words starting with 'w'
# filter words having 3 chars and starting with 's'
# transform words into uppercase and print them
words3 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

print([word for word in words3 if word.startswith('w')])
print([word for word in words3 if word.startswith('s') and len(word) == 3])
print([word.upper() for word in words3])

# --------------------------------


# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words4 = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

filename = 'words.txt'

with open(filename, 'w') as fd:
    for word in words4:
        fd.write(f'{word}\n')

with open(filename, 'r') as fd:
    for line in fd:
        print(line.strip())

# --------------------------------

# zapis udaje do suboru users.csv v tvare meno,vek
users = [('John', 34), ('Lucia', 27), ('Tomas', 45), ('Jana', 22)]

filename = 'users.csv'

with open(filename, 'w') as fd:

    fd.write('name,age\n')

    for name, age in users:
        row = f'{name},{age}\n'

        fd.write(row)

# --------------------------------

# pridaj tieto slova na koniec suboru words.txt
# vypis pocet riadkov v subore
words11 = ['river', 'stone']

filename = 'words.txt'

with open(filename, 'a') as fd:
    for word in words11:
        fd.write(f'{word}\n')

```



## sys arguments

```python
import sys
from faker import Faker

faker = Faker()

filename = sys.argv[1]
n_of_users = int(sys.argv[2]) + 1

with open(filename, 'w') as fd:

    headers = 'id,first_name,last_name,job,city\n'

    fd.write(headers)

    for idx in range(1, n_of_users):

        first_name = faker.first_name()
        last_name = faker.last_name()
        job = faker.job()
        city = faker.city()
        row = f'{idx};{first_name};{last_name};{job};{city}\n'

        fd.write(row)


print('users created')
```




## Python main guard

```python
"""
these are my custom utility functions
"""

def cube(e):
    """cubes a value"""
    return e * e * e


def twice(e):
    return 2 * e
```


```python
import utils


def main():

    print(utils.twice(10))

    print(utils.__doc__)
    print(utils.cube.__doc__)
    print(utils.twice.__doc__)


if __name__ == '__main__':
    main()
```



```python
from faker import Faker

faker = Faker()

filename = 'users.csv'

with open(filename, 'w') as fd:

    headers = 'id,first_name,last_name,job,city\n'

    fd.write(headers)

    for idx in range(1, 100_001):

        first_name = faker.first_name()
        last_name = faker.last_name()
        job = faker.job()
        city = faker.city()

        # row = f'{idx},{first_name},{last_name},"{job}",{city}\n'
        row = f'{idx};{first_name};{last_name};{job};{city}\n'

        fd.write(row)
```


## Arkanoid

```python
import math
import random
import tkinter as tk

W, H = 640, 520
PAD_W, PAD_H = 90, 12
PAD_Y = H - 40
BALL_R = 7
BR, BC = 6, 10                 # brick rows / cols
BRICK_W = W // BC
BRICK_H = 22
TOP = 50
COLORS = ["#e33", "#e83", "#ee3", "#3c3", "#39e", "#a5e"]
FPS = 16                       # ms per frame


class Arkanoid:
    def __init__(self, root):
        self.root = root
        root.title("Arkanoid")
        root.resizable(False, False)
        self.canvas = tk.Canvas(root, width=W, height=H, bg="#101020")
        self.canvas.pack()
        self.canvas.bind("<Motion>", self.on_mouse)
        root.bind("<Left>", lambda e: self.key(-1, True))
        root.bind("<Right>", lambda e: self.key(1, True))
        root.bind("<KeyRelease-Left>", lambda e: self.key(-1, False))
        root.bind("<KeyRelease-Right>", lambda e: self.key(1, False))
        root.bind("<space>", self.on_space)
        root.bind("<Return>", self.on_space)
        self.held = set()
        self.new_game()
        self.loop()

    def new_game(self):
        self.score = 0
        self.lives = 3
        self.level = 1
        self.state = "ready"   # ready, play, over, won
        self.speed = 5.0
        self.build_bricks()
        self.reset_ball()

    def build_bricks(self):
        self.bricks = [(c, r) for r in range(BR) for c in range(BC)]

    def reset_ball(self):
        self.px = W / 2
        self.bx, self.by = self.px, PAD_Y - BALL_R - 1
        a = math.radians(random.choice([-60, -45, 45, 60]))
        self.vx, self.vy = self.speed * math.sin(a), -self.speed * math.cos(a)
        self.state = "ready" if self.state not in ("over",) else self.state

    def on_mouse(self, e):
        self.px = min(max(e.x, PAD_W / 2), W - PAD_W / 2)

    def key(self, d, down):
        (self.held.add if down else self.held.discard)(d)

    def on_space(self, e):
        if self.state == "ready":
            self.state = "play"
        elif self.state in ("over", "won"):
            self.new_game()

    def loop(self):
        self.update()
        self.draw()
        self.root.after(FPS, self.loop)

    def update(self):
        for d in self.held:
            self.px = min(max(self.px + d * 8, PAD_W / 2), W - PAD_W / 2)
        if self.state == "ready":
            self.bx, self.by = self.px, PAD_Y - BALL_R - 1
            return
        if self.state != "play":
            return

        self.bx += self.vx
        self.by += self.vy
        # walls
        if self.bx < BALL_R:
            self.bx, self.vx = BALL_R, abs(self.vx)
        elif self.bx > W - BALL_R:
            self.bx, self.vx = W - BALL_R, -abs(self.vx)
        if self.by < BALL_R:
            self.by, self.vy = BALL_R, abs(self.vy)
        # paddle
        if (self.vy > 0 and PAD_Y - BALL_R <= self.by <= PAD_Y + PAD_H
                and abs(self.bx - self.px) <= PAD_W / 2 + BALL_R):
            off = (self.bx - self.px) / (PAD_W / 2)       # -1..1
            a = off * math.radians(65)
            self.vx, self.vy = self.speed * math.sin(a), -self.speed * math.cos(a)
            self.by = PAD_Y - BALL_R
        # bricks
        for b in self.bricks:
            c, r = b
            x0, y0 = c * BRICK_W, TOP + r * BRICK_H
            nx = min(max(self.bx, x0), x0 + BRICK_W)
            ny = min(max(self.by, y0), y0 + BRICK_H)
            if (self.bx - nx) ** 2 + (self.by - ny) ** 2 <= BALL_R ** 2:
                self.bricks.remove(b)
                self.score += 10 * (BR - r)
                # bounce on the axis of least penetration
                if abs(self.bx - nx) > abs(self.by - ny):
                    self.vx = -self.vx
                else:
                    self.vy = -self.vy
                break
        if not self.bricks:
            self.level += 1
            self.speed = min(9, self.speed + 0.7)
            self.build_bricks()
            self.reset_ball()
            self.state = "ready"
        # lost ball
        if self.by > H + BALL_R:
            self.lives -= 1
            if self.lives <= 0:
                self.state = "over"
            else:
                self.state = "ready"
                self.reset_ball()

    def draw(self):
        c = self.canvas
        c.delete("all")
        for col, r in self.bricks:
            x0, y0 = col * BRICK_W, TOP + r * BRICK_H
            c.create_rectangle(x0 + 1, y0 + 1, x0 + BRICK_W - 1, y0 + BRICK_H - 1,
                               fill=COLORS[r % len(COLORS)], outline="")
        c.create_rectangle(self.px - PAD_W / 2, PAD_Y, self.px + PAD_W / 2, PAD_Y + PAD_H,
                           fill="#ddd", outline="")
        c.create_oval(self.bx - BALL_R, self.by - BALL_R, self.bx + BALL_R, self.by + BALL_R,
                      fill="white", outline="")
        c.create_text(10, 10, anchor="nw", fill="white", font=("Consolas", 13),
                      text=f"Score: {self.score}   Lives: {self.lives}   Level: {self.level}")
        msg = {"ready": "Move: mouse or ←/→\nSpace to launch",
               "over": f"GAME OVER  ({self.score})\nSpace to restart"}.get(self.state)
        if msg:
            c.create_text(W / 2, H / 2 + 40, fill="white", justify="center",
                          font=("Consolas", 18, "bold"), text=msg)


if __name__ == "__main__":
    root = tk.Tk()
    Arkanoid(root)
    root.mainloop()
```





## Snake


```python
import random
import tkinter as tk

CELL = 20
COLS, ROWS = 30, 24
DELAY = 110  # ms per step at start


class Snake:
    def __init__(self, root):
        self.root = root
        root.title("Snake")
        root.resizable(False, False)
        self.canvas = tk.Canvas(root, width=COLS * CELL, height=ROWS * CELL, bg="#111")
        self.canvas.pack()
        self.best = 0
        root.bind("<Key>", self.on_key)
        self.reset()

    def reset(self):
        cx, cy = COLS // 2, ROWS // 2
        self.snake = [(cx, cy), (cx - 1, cy), (cx - 2, cy)]
        self.dir = (1, 0)
        self.next_dir = self.dir
        self.score = 0
        self.delay = DELAY
        self.over = False
        self.paused = False
        self.place_food()
        self.draw()
        self.root.after(self.delay, self.step)

    def place_food(self):
        free = [(x, y) for x in range(COLS) for y in range(ROWS) if (x, y) not in self.snake]
        self.food = random.choice(free)

    def on_key(self, e):
        k = e.keysym
        dirs = {"Up": (0, -1), "Down": (0, 1), "Left": (-1, 0), "Right": (1, 0),
                "w": (0, -1), "s": (0, 1), "a": (-1, 0), "d": (1, 0)}
        if k in dirs:
            d = dirs[k]
            if (d[0] + self.dir[0], d[1] + self.dir[1]) != (0, 0):  # no reversing
                self.next_dir = d
        elif k == "space" and not self.over:
            self.paused = not self.paused
            self.draw()
        elif k in ("Return", "r") and self.over:
            self.reset()

    def step(self):
        if self.over:
            return
        if not self.paused:
            self.dir = self.next_dir
            hx, hy = self.snake[0]
            head = (hx + self.dir[0], hy + self.dir[1])
            if (not 0 <= head[0] < COLS or not 0 <= head[1] < ROWS
                    or head in self.snake[:-1]):
                self.over = True
                self.best = max(self.best, self.score)
                self.draw()
                return
            self.snake.insert(0, head)
            if head == self.food:
                self.score += 10
                self.delay = max(50, self.delay - 2)
                if len(self.snake) == COLS * ROWS:
                    self.over = True
                    self.draw()
                    return
                self.place_food()
            else:
                self.snake.pop()
            self.draw()
        self.root.after(self.delay, self.step)

    def draw(self):
        c = self.canvas
        c.delete("all")
        fx, fy = self.food
        c.create_oval(fx * CELL + 2, fy * CELL + 2, (fx + 1) * CELL - 2, (fy + 1) * CELL - 2,
                      fill="#e33", outline="")
        for i, (x, y) in enumerate(self.snake):
            c.create_rectangle(x * CELL + 1, y * CELL + 1, (x + 1) * CELL - 1, (y + 1) * CELL - 1,
                               fill="#6f6" if i == 0 else "#3a3", outline="")
        c.create_text(8, 8, anchor="nw", fill="white", font=("Consolas", 12),
                      text=f"Score: {self.score}   Best: {self.best}")
        if self.over:
            c.create_text(COLS * CELL // 2, ROWS * CELL // 2, fill="white", justify="center",
                          font=("Consolas", 22, "bold"),
                          text="GAME OVER\nEnter / R to restart")
        elif self.paused:
            c.create_text(COLS * CELL // 2, ROWS * CELL // 2, fill="white",
                          font=("Consolas", 22, "bold"), text="PAUSED")


if __name__ == "__main__":
    root = tk.Tk()
    Snake(root)
    root.mainloop()
```















## Rectangle & Circle

```python
import math

class Circle:

    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return self.radius * self.radius * math.pi

    def perimeter(self):
        return 2 * math.pi * self.radius

    def set_radius(self, radius):
        self.radius = radius

    def get_radius(self):
        return self.radius


class Rectangle:

    def __init__(self, width, height):
        self.width = width
        self.height = height

    def set_width(self, width):
        self.width = width

    def get_width(self):
        return self.width

    def set_height(self, height):
        self.height = height

    def get_height(self):
        return self.height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

r = Rectangle(10, 10)

print(r.area())
print(r.perimeter())

r.set_width(20)
print(r.area())
print(r.perimeter())

c = Circle(10)
print(c.area())
print(c.perimeter())

c.set_radius(5)
print(c.get_radius())
print(c.area())
print(c.perimeter())

c.set_radius(25)
print(c.get_radius())
print(c.perimeter())
print(c.area())
```




## Methods

```python
import math

class Circle:

    def __init__(self, radius=1):
        self.radius = radius

    def area(self):
        return self.radius * self.radius * math.pi

    def perimeter(self):
        return 2 * math.pi * self.radius

    def set_radius(self, radius):
        self.radius = radius

    def get_radius(self):
        return self.radius


c = Circle(10)
print(c.area())
print(c.perimeter())

c.set_radius(5)
print(c.get_radius())
print(c.area())
print(c.perimeter())

c.set_radius(25)
print(c.get_radius())
print(c.perimeter())
print(c.area())
```



## Classes

```python
class Dog:

    def __init__(self, name, age):

        self.name = name
        self.age = age

class Cat:

    def __init__(self, name, age):

        self.name = name
        self.age = age

missy = Cat('Missy', 3)
lucky = Cat('Lucky', 4)

print(missy.name, missy.age)
print(lucky.name, lucky.age)


rex = Dog('Rex', 6)
lajka = Dog('Lajka', 8)

print(rex.name, rex.age)
print(lajka.name, lajka.age)
```



```python
# using slicing, print 60, 70, 80
# using slicing, replace 10, 20, 30 with 1, 2, 3
nums = [10, 20, 30, 40, 50, 60, 70, 80, 90]

# date string 'YYYYMMDD' -> print year, month, day by slicing
date = '20261204'

# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

# print randomly three words from the list
# sort words in ascending and descending orders
words1 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10, -4, -6]

# create a new list of cleand words
words2 = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

# filter words starting with 'w'
# filter words having 3 chars and starting with 's'
# transform words into uppercase and print them
words3 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

# check whether each word is a palindrome
# A palindrome is a word, number, phrase or sequence 
# that reads the same forwards and backwards.
words8 = ['level', 'sky', 'radar', 'water', 'noon']

# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words4 = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']
```


## Riesenia

```python
# using slicing, print (60, 70, 80)
# using slicing, replace 10, 20, 30 with 1, 2, 3
nums = [10, 20, 30, 40, 50, 60, 70, 80, 90]

print(nums[5:8])
nums[:3] = [1, 2, 3]

print(nums)

# --------------------------------------------

# date string 'YYYYMMDD' -> print year, month, day by slicing
date = '20261204'

year = date[:4] 
month = date[4:6]
day = date[6:]

print(year, month, day)

# ---------------------------------------------------

# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

total = 0

for nested in data:
    total += sum(nested)

print(total)

# --------------------------------------------

# print randomly three words from the list
# sort words in ascending and descending orders
import random
words1 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

three_random_words = random.sample(words1, 3)
print(three_random_words)

words1.sort()
print(words1)

words1.sort(reverse=True)
print(words1)

# --------------------------------------------

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10, -4, -6]

vals1 = list(filter(lambda val: val < 0 and val % 2 == 0, vals))
print(vals1)

vals2 = list(filter(lambda val: val > 0 and val % 2 == 1, vals))
print(vals2)

# --------------------------------------------

# create a new list of cleand words
words2 = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

cleaned_words = list(map(lambda word: word.strip(), words2))
print(cleaned_words)

# --------------------------------------------

# filter words starting with 'w'
# filter words having 3 chars and starting with 's'
# transform words into uppercase and print them
words3 = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']

words_w = list(filter(lambda word: word.startswith('w'), words3))
print(words_w)

words_3l_s = list(filter(lambda word: word.startswith('s') and len(word) == 3, words3))
print(words_3l_s)

words_upper = list(map(lambda word: word.upper(), words3))
print(words_upper)

# --------------------------------------------

# check whether each word is a palindrome
# A palindrome is a word, number, phrase or sequence 
# that reads the same forwards and backwards.
words8 = ['level', 'sky', 'radar', 'water', 'noon']

for word in words8:
    reversed_word = ''.join(list(reversed(word)))
    if reversed_word == word:
        print(word,  'is a palindrome')

for word in words8:
    if word == word[::-1]:
        print(word,  'is a palindrome')

# -------------------------------------------------

# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words4 = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

filename = 'words.txt'

with open(filename, 'w') as fd:
    for word in words4:
        fd.write(f'{word}\n')


with open(filename, 'r') as fd:
    lines = fd.readlines()
    lines_cleaned = list(map(lambda line: line.strip(), lines))

    print(lines_cleaned)

```









## appending mode

```python
filename = 'words2.txt'

with open(filename, 'a') as fd:

    fd.write('atom\n')
    fd.write('film\n')
    fd.write('forest\n')
```


## writelines

```python
words = ['sky\n', 'water\n', 'small\n', 'tower\n']

filename = 'words4.txt'

with open(filename, 'w') as fd:

    fd.writelines(words)
```

## reading with for loop

```python
filename = 'words.txt'

with open(filename, 'w') as fd:

    for line in fd:
        print(line.rstrip())
```


## readlines function

```python
filename = 'words.txt'

with open(filename, 'r') as fd:
    
    lines = fd.readlines()
    lines_cleaned = list(map(lambda line: line.strip(), lines))

    print(lines_cleaned)
```


## map function

```python
vals = [1, -2, 3, 4, 0, -2, 3, 9, -1]

vals_doubled = list(map(lambda e: 2*e, vals))

print(vals)
print(vals_doubled)

words = ['sky', 'atom', 'car', 'war', 'blue', 'small', 'water']

words_uppered = list(map(lambda word: word.upper(), words))
print(words_uppered)
```


## filter fun with lambda

```python
vals = [1, -2, 3, 4, 0, -2, 3, 9, -1]

negs = list(filter(lambda e: e < 0 , vals))
print(negs)

posit = list(filter(lambda e: e > 0, vals))
print(posit)
```

```python
words = ['sky', 'atom', 'car', 'war', 'blue', 'small', 'water']

words_w = list(filter(lambda word: word.startswith('w'), words))
print(words_w)

words_size_3 = list(filter(lambda word: len(word) == 3, words))
print(words_size_3)
```



## filter fun

```python
def is_negative(e):
    return e < 0

def is_positive(e):
    return e > 0

vals = [1, -2, 3, 4, 0, -2, 3, 9, -1]

negs = list(filter(is_negative, vals))
print(negs)

posit = list(filter(is_positive, vals))
print(posit)
```





## def keyword

```python
def cel_to_fahr(c):
    return c * 9/5 + 32

f1 = cel_to_fahr(100)
f2 = cel_to_fahr(0)
f3 = cel_to_fahr(30)

print(f1, f2, f3)


print(cel_to_fahr(100))
print(cel_to_fahr(0))
print(cel_to_fahr(30))


# print(sum(int(val) for val in '1,2;3,4,5'.replace(';', ',').split(',')))
```


## indexing

```python
# print 11 using indexing operation
vals = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))
print(vals[3][3][3][1])
```

## del keyword

```python
# delete.py

numbers = [0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

del numbers[2:7:2]
print(numbers)
```


## Slicing

```python
names = ["Anna", "Ben", "Cleo", "Dan", "Eva"]

print(names[1:3])
print(names[0:2])
print(names[2:5])


print(names[:2])
print(names[2:])
print(names[:])
```


## Opakovanie

```python
# print 'John Doe is 45 years old gardener' with fstring
name = "John Doe"
age = 45
occupation = "gardener"

# generate a random integer in range -5, 5
# using conditionals, print positive value, zero, negative value

# cut the message into words and count them
msg = 'there is an old falcon in the sky'

# transform the values into integers, create vals2 list
vals = ['1', '2', '3', '4', '5', '6', '7', '8', '9']

# generate a list of 100 random values in range 1..100
import random
...

# calculate the sum of sequence 100, 120, 140, ... 1000
...

# calculate the sum of integers
data = '1,2,3,4,5,6,7,8,9,10'

# filter out all strings
# filter out all numbers
items = ['sky', 2, 3, 4.5, 'blue', True, None, 3, [1, 2, 3]]

# transform the words into uppercase
# filter out words starting with c
# filter out words starting with w or c
# print first, second, last, last but one element
words = ['sky', 'blue', 'coin', 'tower', 'cup', 'war', 'water', 'cotton', 'grow']


# calculate the sum of integers
data2 = '1,2,3;4,5,6;7,8,9;10'
...
```


```python
# print 'John Doe is 45 years old gardener' with fstring
name = "John Doe"
age = 45
occupation = "gardener"

print(name + ' is ' + str(age) + ' years old ' + occupation)

print(f'{name} is {age} years old {occupation}')


# -------------------------------------

import random

r = random.randint(-5, 5)

print(r)

if r > 0:
    print('positive value')
elif r < 0:
    print('negative value')
else:
    print('zero value')


# --------------------------------------

# cut the message into words and count them
msg = 'there is an old falcon in the sky'

words = msg.split()
print(words)
print(len(words))

# --------------------------------------

# transform the values into integers, create vals2 list
vals = ['1', '2', '3', '4', '5', '6', '7', '8', '9']
vals2 = []

for val in vals:
    vals2.append(int(val))

print(vals)
print(vals2)

vals3 = tuple(map(int, vals))
print(vals3)

# --------------------------------------

# generate a list of 100 random values in range 1..100
import random

random_vals = []

for _ in range(1, 101):
    r = random.randint(1, 100)
    random_vals.append(r)

print(random_vals)
print(len(random_vals))


print(list(range(1, 101)))

# --------------------------------------


# calculate the sum of sequence 100, 120, 140, ... 1000

total = 0

for val in range(100, 1020, 20):
    total += val
print(total)


print(list(range(100, 1020, 20)))

# --------------------------------------

# calculate the sum of integers
data = '1,2,3,4,5,6,7,8,9,10'

vals = data.split(',')
print(vals)

total = 0
for val in vals:
    total += int(val)

print(total)

print(sum(int(val) for val in vals))


# ----------------------------------------------
# filter out all strings
# filter out all numbers
items = ['sky', 2, 3, 4.5, 'blue', True, None, 3, [1, 2, 3]]

strings = []
integers = []
numbers = []

for item in items:

    if type(item) == str:
        strings.append(item)

    elif type(item) == int:
        integers.append(item)

for item in items:

    if type(item) == int or type(item) == float:
        numbers.append(item)

print(strings)
print(integers)
print(numbers)



# ----------------------------------------
# transform the words into uppercase
# filter out words starting with c
# filter out words starting with w or c
words = ['sky', 'blue', 'coin', 'tower', 'cup', 'war', 'water', 'cotton', 'grow']

for word in words:
    print(word.upper())

print('-----------------------------')

for word in words:
    if word.startswith('c'):
        print(word)

print('-----------------------------')

for word in words:
    # if word.startswith('c') or word.startswith('w'):
    if word.startswith(('c', 'w')):
        print(word)

# ----------------------------------------

# calculate the sum of integers
data2 = '1,2,3;4,5,6;7,8,9;10'

data4 = data2.replace(';', ',')
print(data4)

vals = data4.split(',')
print(vals)

print(sum(int(val) for val in vals))

```


















## sorted/reversed

```python
scores = [72, 95, 88, 61]

scores_sorted = sorted(scores, reverse=True)
print(scores_sorted)

print(scores)

print('-----------------------------')

scores_reversed = list(reversed(scores))
print(scores_reversed)

print(scores)
```

## sort/reverse

```python
scores = [72, 95, 88, 61]
scores.reverse()
print(scores)

scores.sort(reverse=True)
print(scores)

words = ['sky','atom', 'cup', 'war', 'ocean']
words.sort()

print(words)
```




```python
# string_basics.py

name = "Alice"

for c in name:
    print(c)

print('--------------------------')

print(len(name))

print(name[0], name[-1])
print(name[1], name[-2])
print(name[2], name[-3])
print(name[3], name[-4])
print(name[4], name[-5])
# print(name[5])

print('--------------------------')

vals = [11, 22, 33, 44, 55]

print(vals[0], vals[-1])
print(vals[1], vals[-2])
print(vals[2], vals[-3])
print(vals[3], vals[-4])
print(vals[4], vals[-5])
```



## Banker's rounding

```python
import math

values = [0.5, 1.5, 2.5, 3.5]

half_up = [math.floor(v + 0.5) for v in values]
half_even = [round(v) for v in values]

print(sum(values))     # 8.0  (true sum)
print(sum(half_up))    # 10   (biased upward)
print(sum(half_even))  # 8    (unbiased)
```











## Rich table


```python
#!/usr/bin/env python
"""Render a nicely styled, coloured table in the terminal with rich."""

from rich import box
from rich.console import Console
from rich.table import Table
from rich.text import Text

languages = [
    # name, first appeared, typing, paradigm, popularity (0-100), change %
    ("Python", 1991, "dynamic", "multi-paradigm", 98, 2.4),
    ("JavaScript", 1995, "dynamic", "multi-paradigm", 92, -0.8),
    ("TypeScript", 2012, "static", "multi-paradigm", 81, 3.9),
    ("Rust", 2015, "static", "systems", 64, 5.1),
    ("Go", 2009, "static", "concurrent", 61, 0.7),
    ("Java", 1995, "static", "object-oriented", 72, -1.9),
    ("C#", 2000, "static", "object-oriented", 66, 0.2),
    ("Haskell", 1990, "static", "functional", 18, -0.4),
]


def popularity_bar(value: int, width: int = 12) -> Text:
    """Return a small coloured bar chart for a 0-100 value."""
    filled = round(value / 100 * width)
    colour = "green" if value >= 75 else "yellow" if value >= 50 else "red"
    bar = Text("█" * filled, style=colour)
    bar.append("░" * (width - filled), style="grey35")
    bar.append(f" {value:>3}", style="bold")
    return bar


def change_cell(change: float) -> Text:
    """Return a coloured trend indicator."""
    if change > 0:
        return Text(f"▲ {change:+.1f}%", style="bold green")
    if change < 0:
        return Text(f"▼ {change:+.1f}%", style="bold red")
    return Text("● 0.0%", style="dim")


def build_table() -> Table:
    table = Table(
        title="[bold magenta]Programming Languages Overview[/]",
        caption="[dim]Popularity figures are illustrative sample data[/]",
        box=box.ROUNDED,
        header_style="bold white on dark_blue",
        border_style="bright_blue",
        row_styles=["", "on grey11"],  # zebra striping
        show_lines=False,
        padding=(0, 1),
    )

    table.add_column("Language", style="bold cyan", no_wrap=True)
    table.add_column("Year", justify="center", style="yellow")
    table.add_column("Typing", justify="center")
    table.add_column("Paradigm", style="italic", no_wrap=True)
    table.add_column("Popularity", no_wrap=True)
    table.add_column("Trend", justify="right")

    typing_styles = {"static": "bold blue", "dynamic": "bold orange3"}

    ranked = sorted(languages, key=lambda r: r[4], reverse=True)
    for name, year, typing, paradigm, pop, change in ranked:
        table.add_row(
            name,
            str(year),
            Text(typing, style=typing_styles[typing]),
            paradigm,
            popularity_bar(pop),
            change_cell(change),
        )

    avg = sum(r[4] for r in languages) / len(languages)
    table.add_section()
    table.add_row(
        "[bold]Average[/]", "", "", "", popularity_bar(round(avg)), "",
        style="bold",
    )
    return table


def main() -> None:
    console = Console()
    console.print()
    console.print(build_table())
    console.print()


if __name__ == "__main__":
    main()
```




```python
import locale


val = 111_123_234.25
val2 = "1234567.89"

locale.setlocale(locale.LC_ALL, 'sk_SK')

num = locale.format_string("%d", val, grouping=True) # use thousand separators
print(num)

num2 = locale.atof(val2) # parse
print(num2)

locale.setlocale(locale.LC_ALL, 'en_US')

num = locale.format_string("%d", val, grouping=True)
print(num)

num2 = locale.atof(val2)
print(num2)
```




## Escaping characters

```python
msg = "He said: \"Hello there!\""
print(msg)

msg = 'He said: "Hello there!"'
print(msg)

msg = 'John\'s dog'
print(msg)

msg = "John's dog"
print(msg)
```




```python
name = "john doe"
numbers = [4, 9, 2, 7]

print(name.upper())
numbers.sort()
print(numbers)

print(f"Name: {name.title()}")
print(f"Largest number: {max(numbers)}")
print(f"Number of items: {len(numbers)}")
```


```python
name = "Peter"
age = 23
occupation = 'programmer'

print("%s is %d years old %s" % (name, age, occupation))
print("{1} is {2} years old {0}".format(occupation, name, age))
print(f"{name} is {age} years old {occupation}")
```


```python
j = 5
j *= 0 + 1
print(j)

i = 5
i = i * 0 + 1
print(i)
```



```python
msg = 'an old falcon'

c = "t"

if c in msg:
    print(c, 'is present in the message')
else:
    print(c, 'is not present in the message')
```



## Opakovanie

```python
# print 'John Doe is 45 years old gardener' in 3 ways
name = "John Doe"
age = 45
occupation = "gardener"

# print an old falcon 12 times in a column
# use while loop, for loop, and an operator
msg = 'and old falcon'

# generate 10 random values in range 1..100
import random
...

# calculate sum using for loop
# calculate min, max, sum, len using builtin functions
vals = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
total1 = 0
for val in vals:
    pass
...


# calculate the sum of sequence 55, 60, 65 .. 155
...

# calculate 5 powered to 10 using an operator and a function
x = 5
n = 10

# calculate the sum of values
vals2 = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10']
total2 = 0
...

# calculate the sum of characters in the list
words = ['sky', 'blue', 'coin', 'tower', 'cup', 'war']
total3 = 0

# using input function ask user for two numbers and calculate
# its product
n1 = input("Enter first value:")
...
```


```python
# print 'John Doe is 45 years old gardener' in 3 ways
name = "John Doe"
age = 45
occupation = "gardener"

print(name, 'is', age, 'years old', occupation)
print(name + ' is ' + str(age) + ' years old ' + occupation)
print(f'{name} is {age} years old {occupation}')
```


```python
# print an old falcon 12 times in a column
# use while loop, for loop, and an operator
msg = 'and old falcon'

i = 1

while i <= 12:
    print(msg)
    i += 1

for _ in range(1, 13):
    print(msg)

msg2 = 'and old falcon' + '\n'
print(msg2 * 12)
```

```python
# generate 10 random values in range 1..100
import random

for _ in range(10):
    r = random.randint(1, 100)
    print(r)
```

```python
# calculate sum using for loop
# calculate min, max, sum, len using builtin functions
vals = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

total1 = 0
for val in vals:
    total1 += val

print(total1)

print(min(vals))
print(max(vals))
print(sum(vals))
print(len(vals))
```

```python
# calculate the sum of sequence 55, 60, 65 .. 155

print(sum(range(55, 160, 5)))

total = 0

for val in range(55, 160, 5):
    total += val
    
print(total)
```

```python
# calculate 5 powered to 10 using an operator and a function
x = 5
n = 10

print(x ** n)
print(pow(x, n))
```

```python
# calculate the sum of values
vals2 = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10']
total2 = 0

for val in vals2:
    total2 += int(val)

print(total2)

print(sum(int(val) for val in vals2))
```

```python
# calculate the sum of characters in the list
words = ['sky', 'blue', 'coin', 'tower', 'cup', 'war']
total3 = 0

for word in words:
    total3 += len(word)

print(total3)

print(sum(len(word) for word in words))
```

```python
# using input function ask user for two numbers and calculate
# its product
n1 = input("Enter first value:")
n2 = input("Enter second value:")

product = int(n1) * int(n2)

print('The product is', product)
```





## Decimal

```python
import decimal

import math

x = decimal.Decimal("0.1")
y = decimal.Decimal("0.2")
z = decimal.Decimal("0.3")

print(z == decimal.Decimal("0.1") + decimal.Decimal("0.2"))

print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(math.isclose(0.1 + 0.2, 0.3))

```


## input function

```python
x = input("Enter first number: ")
y = input("Enter second number: ")

print("addition:", x + y)
```



## Unary operator

```python
x = 10
y = 30

z = x + y

print(z)

x = -10
print(-(-(-x)))
```


## While loop

```python
i = 10

msg = 'an old falcon'

while i >= 1:
    print(msg)
    i -= 1
```


## Ternary operator

```python
age = 31

adult = True if age >= 18 else False
print(f'Adult: {adult}')

if age >= 18:
    adult = True
else:
    adult = False

print(f'Adult: {adult}')
```



## Podmienky

```python
x = 0


if x > 0:
    print('positive value')
elif x < 0:
    print('negative value')
else:
    print('zero value')
# elif x == 0:
#     print('zero value')


# if x > 0:
#     print('positive value')
# 
# if x < 0:
#     print('negative value')
# 
# if x == 0:
#     print('zero value')
```




















```python
import os
import queue
import subprocess
import threading
import tkinter as tk
from tkinter import filedialog, messagebox, ttk


def format_size(num_bytes):
    for unit in ("B", "KB", "MB", "GB", "TB"):
        if num_bytes < 1024 or unit == "TB":
            return f"{num_bytes:.1f} {unit}" if unit != "B" else f"{num_bytes} B"
        num_bytes /= 1024


class LargeFileFinder(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Large File Finder")
        self.geometry("850x500+200+150")

        self.results = []          # list of (size, path)
        self.msg_queue = queue.Queue()
        self.stop_event = threading.Event()
        self.scanning = False

        self._build_ui()

    def _build_ui(self):
        top = ttk.Frame(self, padding=8)
        top.pack(fill="x")

        ttk.Label(top, text="Folder:").grid(row=0, column=0, sticky="w")
        self.folder_var = tk.StringVar(value="C:\\")
        ttk.Entry(top, textvariable=self.folder_var).grid(row=0, column=1, sticky="ew", padx=4)
        ttk.Button(top, text="Browse...", command=self.browse).grid(row=0, column=2)

        ttk.Label(top, text="Min size (MB):").grid(row=1, column=0, sticky="w", pady=(6, 0))
        self.size_var = tk.StringVar(value="100")
        ttk.Entry(top, textvariable=self.size_var, width=10).grid(row=1, column=1, sticky="w", padx=4, pady=(6, 0))

        self.scan_btn = ttk.Button(top, text="Scan", command=self.toggle_scan)
        self.scan_btn.grid(row=1, column=2, pady=(6, 0))
        top.columnconfigure(1, weight=1)

        columns = ("size", "path")
        frame = ttk.Frame(self, padding=(8, 0))
        frame.pack(fill="both", expand=True)
        self.tree = ttk.Treeview(frame, columns=columns, show="headings")
        self.tree.heading("size", text="Size")
        self.tree.heading("path", text="Path")
        self.tree.column("size", width=100, anchor="e", stretch=False)
        self.tree.column("path", width=700)
        scroll = ttk.Scrollbar(frame, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=scroll.set)
        self.tree.pack(side="left", fill="both", expand=True)
        scroll.pack(side="right", fill="y")
        self.tree.bind("<Double-1>", self.open_in_explorer)

        self.status_var = tk.StringVar(value="Ready. Double-click a result to show it in Explorer.")
        ttk.Label(self, textvariable=self.status_var, anchor="w", padding=8).pack(fill="x")

    def browse(self):
        folder = filedialog.askdirectory(initialdir=self.folder_var.get() or "C:\\")
        if folder:
            self.folder_var.set(os.path.normpath(folder))

    def toggle_scan(self):
        if self.scanning:
            self.stop_event.set()
            return

        folder = self.folder_var.get()
        if not os.path.isdir(folder):
            messagebox.showerror("Error", "Please choose a valid folder.")
            return
        try:
            min_bytes = float(self.size_var.get()) * 1024 * 1024
        except ValueError:
            messagebox.showerror("Error", "Min size must be a number.")
            return

        self.results.clear()
        self.tree.delete(*self.tree.get_children())
        self.stop_event.clear()
        self.scanning = True
        self.scan_btn.config(text="Stop")

        threading.Thread(target=self.scan, args=(folder, min_bytes), daemon=True).start()
        self.after(100, self.poll_queue)

    def scan(self, folder, min_bytes):
        scanned = 0
        for dirpath, _dirnames, filenames in os.walk(folder):
            if self.stop_event.is_set():
                break
            for name in filenames:
                path = os.path.join(dirpath, name)
                try:
                    if os.path.islink(path):
                        continue
                    size = os.path.getsize(path)
                except OSError:
                    continue  # no permission / file vanished
                scanned += 1
                if size >= min_bytes:
                    self.msg_queue.put(("file", size, path))
            self.msg_queue.put(("progress", scanned, dirpath))
        self.msg_queue.put(("done", scanned, None))

    def poll_queue(self):
        finished = False
        try:
            while True:
                kind, a, b = self.msg_queue.get_nowait()
                if kind == "file":
                    self.results.append((a, b))
                elif kind == "progress":
                    self.status_var.set(f"Scanned {a} files... {b}")
                elif kind == "done":
                    finished = True
        except queue.Empty:
            pass

        self.refresh_tree()

        if finished:
            self.scanning = False
            self.scan_btn.config(text="Scan")
            state = "Stopped" if self.stop_event.is_set() else "Done"
            self.status_var.set(f"{state}. Found {len(self.results)} large files.")
        else:
            self.after(200, self.poll_queue)

    def refresh_tree(self):
        self.tree.delete(*self.tree.get_children())
        for size, path in sorted(self.results, reverse=True)[:1000]:
            self.tree.insert("", "end", values=(format_size(size), path))

    def open_in_explorer(self, _event):
        selected = self.tree.selection()
        if not selected:
            return
        path = self.tree.item(selected[0], "values")[1]
        if os.path.exists(path):
            subprocess.run(["explorer", "/select,", os.path.normpath(path)])


if __name__ == "__main__":
    LargeFileFinder().mainloop()
```



## ISS info

```python
import json
import requests

url = 'http://api.open-notify.org/iss-now.json'
# url = 'http://api.open-notify.org/iss-now.json'

resp = requests.get(url)
data = resp.json()  # Directly parse JSON response

print(data)
print(data['timestamp'])
print(data['iss_position'])
print(data['message'])
```



## CPU info

`pip install py-cpuinfo`

```python
import cpuinfo

# Get full CPU info dictionary
info = cpuinfo.get_cpu_info()

print(cpuinfo.platform.machine())

# Print specific, human-readable details
print(f"Processor Brand: {info.get('brand_raw')}")
print(f"Architecture:    {info.get('arch')}")
print(f"Bits:            {info.get('bits')}")
print(f"Vendor ID:       {info.get('vendor_id_raw')}")
print(f"Clock Speed:     {info.get('hz_actual_friendly')}")
```

## System ARGV

```python
from faker import Faker
import sys


faker = Faker()
filename = sys.argv[1]
number_of_rows = sys.argv[2]

with open(filename, 'w') as fd:

    header = 'id,first_name,last_name,job,city,salary\n'
    fd.write(header)

    for i in range(1, int(number_of_rows)):

        idx = i
        first_name = faker.first_name()
        last_name = faker.last_name()
        job = faker.job()
        city = faker.city()
        salary = faker.random_int(850, 5000, 50)

        row = f'{idx},{first_name},{last_name},"{job}",{city},{salary}\n'
        fd.write(row)
```



## Faker, CSV of 100k users

```python
from faker import Faker


faker = Faker()

filename = 'users.csv'

with open(filename, 'w') as fd:

    header = 'id,first_name,last_name,job,city,salary\n'
    fd.write(header)

    for i in range(1, 100_000):

        idx = i
        first_name = faker.first_name()
        last_name = faker.last_name()
        job = faker.job()
        city = faker.city()
        salary = faker.random_int(850, 5000, 50)

        row = f'{idx},{first_name},{last_name},"{job}",{city},{salary}\n'
        fd.write(row)
```


## Faker, 10 users

```python
from faker import Faker


faker = Faker()


for i in range(1, 11):

    idx = i
    first_name = faker.first_name()
    last_name = faker.last_name()
    job = faker.job()
    city = faker.city()
    salary = faker.random_int(850, 5000, 50)

    row = f'{idx},{first_name},{last_name},{job},{city},{salary}'
    print(row)
```



```python
# pick 3 random values and print them and their sum
# create a sorted tuple (ASC)
vals = (3, 1, 2, 5, 9, 8, -3, -4)

import random 

rand_vals = random.sample(vals, 3)

print(rand_vals)
print(sum(rand_vals))

sorted_vals = tuple(sorted(vals))
print(sorted_vals)

# calculate sum of values
vals2 = ((1, 2), (3, 4), (5, 6), (7, 8), (9, 10))

vals2 = ((1, 2), (3, 4), (5, 6), (7, 8), (9, 10))

total = 0 
for nested in vals2:
    total += sum(nested)
    # for val in nested:
        # total += val

print(total)


# sum values of sequence 15, 20, 25 ... 555

print(sum(range(15, 560, 5)))


i = 15
total = 0

while i <= 555:
    total += i
    i += 5

print(total)

# calculate sum
data = "1;2;3;4;5"

total = 0

parts = data.split(';')

for part in parts:
    total += int(part)

print(total)


# filter words starting with w
# filter words starting with w or c
# create a new list with all words in uppercase
# randomly shuffle the words
# write these words into a column of file 'words.txt'
words = ['coin', 'sky', 'small', 'water', 'red', 'war', 'cup', 'black']

words_w = list(filter(lambda word: word.startswith('w'), words))
print(words_w)

words_cw = list(filter(lambda word: word.startswith('w') or word.startswith('c'), words))
print(words_cw)

words_upper = list(map(lambda word: word.upper(), words))
print(words_upper)

import random
random.shuffle(words)
print(words)


filename = 'words.txt'

with open(filename, 'w') as fd:

    for word in words:
        fd.write(f'{word}\n')

# create function random_name that returns a random name from a tuple:
# ('John', 'Paul', 'Norbert', 'Simona', 'Robert', 'Lucia', 'George', 'Thomas')

import random

def random_name():
    names = ('John', 'Paul', 'Norbert', 'Simona', 
            'Robert', 'Lucia', 'George', 'Thomas')

    random_name = random.choice(names)    
    return random_name


print(random_name())
print(random_name())
print(random_name())
print(random_name())
print(random_name())

# calculate # of words, # of unique words, remove punctuation chars
text = '''There are three falcons in the sky. The sun is shining. The birds
are singing. The singing is wonderful.'''

text2 = text.replace('.', '')
print(text2)

words = text2.split()
print(len(words))
print(len(set(words)))
```

## Table example

```
id,first_name,last_name,email,salary
1,Kristine,Mcmahon,hawkinsdiane@example.net,42478
2,Robert,Montgomery,asmith@example.com,58191
3,Christine,Austin,smedina@example.com,87948
4,Joshua,Cruz,mary33@example.com,68633
5,Nicole,Todd,bradleybryant@example.com,42254
6,Nicholas,Kline,jenniferevans@example.com,70166
7,Tracy,Walton,kenneth19@example.com,91830
8,Cindy,Pena,murphydeanna@example.org,60064
9,Joshua,Serrano,davidphillips@example.net,72239
10,Joseph,Robinson,sandra06@example.net,87451
11,Jeremiah,Martinez,allensamuel@example.net,99810
12,Stacy,Williams,paul24@example.net,86304
13,Jared,Meyers,justin57@example.org,83477
14,Melissa,Adams,paulward@example.net,46041
15,Randy,Davidson,elizabethnelson@example.com,52902
16,Cristian,Williams,garzakimberly@example.org,37350
17,Shane,Walker,ebradshaw@example.com,61962
18,Chase,Norris,shelby44@example.net,74557
19,Claudia,Wilkinson,carrielong@example.org,61686
20,Gregory,Cooke,jameswalton@example.com,52627
```

`pip install rich`


```python
import csv
from pathlib import Path

from rich import box
from rich.console import Console
from rich.table import Table
from rich.text import Text

CSV_PATH = Path(__file__).with_name("users.csv")


def main() -> None:
    console = Console()

    with CSV_PATH.open(newline="", encoding="utf-8") as f:
        rows = list(csv.DictReader(f))

    table = Table(
        title="Users",
        box=box.SIMPLE_HEAD,
        header_style="bold cyan",
        title_style="bold cyan",
        caption=f"{len(rows)} users",
        caption_style="dim",
    )
    table.add_column("ID", justify="right", style="dim")
    table.add_column("First name")
    table.add_column("Last name")
    table.add_column("Email", style="dim")
    table.add_column("Salary", justify="right", style="green")

    for row in rows:
        raw = (row["salary"] or "").strip()
        try:
            salary_cell = Text(f"{int(raw):,}")
        except ValueError:
            salary_cell = Text(f"{raw or '?'} (invalid)", style="bold red")
        table.add_row(
            row["id"],
            row["first_name"],
            row["last_name"],
            row["email"],
            salary_cell,
        )

    console.print(table)


if __name__ == "__main__":
    main()

```



## Arkanoid

```python
"""Arkanoid clone in Python + tkinter.

Controls: mouse or Left/Right arrows move the paddle, Space launches the ball
(and pauses/resumes), R restarts.
"""

import math
import random
import tkinter as tk

WIDTH, HEIGHT = 640, 480
PADDLE_W, PADDLE_H = 90, 12
PADDLE_Y = HEIGHT - 40
PADDLE_SPEED = 9
BALL_R = 7
BALL_SPEED = 6
BRICK_ROWS, BRICK_COLS = 6, 10
BRICK_W, BRICK_H = 58, 20
BRICK_GAP = 4
BRICK_TOP = 50
ROW_COLORS = ["#e74c3c", "#e67e22", "#f1c40f", "#2ecc71", "#3498db", "#9b59b6"]
FPS_MS = 16


class Arkanoid:
    def __init__(self, root):
        self.root = root
        root.title("Arkanoid")
        root.resizable(False, False)
        self.canvas = tk.Canvas(root, width=WIDTH, height=HEIGHT, bg="#10101c",
                                highlightthickness=0)
        self.canvas.pack()

        self.keys = set()
        root.bind("<KeyPress>", lambda e: self.keys.add(e.keysym))
        root.bind("<KeyRelease>", lambda e: self.keys.discard(e.keysym))
        root.bind("<space>", self.on_space)
        root.bind("r", lambda e: self.new_game())
        root.bind("R", lambda e: self.new_game())
        self.canvas.bind("<Motion>", self.on_mouse)

        self.new_game()
        self.loop()

    # ---------- setup ----------
    def new_game(self):
        self.canvas.delete("all")
        self.score = 0
        self.lives = 3
        self.level = 1
        self.state = "ready"  # ready | playing | paused | over | won
        self.build_level()

    def build_level(self):
        self.canvas.delete("all")
        self.bricks = {}
        left = (WIDTH - (BRICK_COLS * (BRICK_W + BRICK_GAP) - BRICK_GAP)) / 2
        rows = min(BRICK_ROWS + self.level - 1, 9)
        for r in range(rows):
            for c in range(BRICK_COLS):
                x = left + c * (BRICK_W + BRICK_GAP)
                y = BRICK_TOP + r * (BRICK_H + BRICK_GAP)
                color = ROW_COLORS[r % len(ROW_COLORS)]
                item = self.canvas.create_rectangle(
                    x, y, x + BRICK_W, y + BRICK_H, fill=color, outline="")
                self.bricks[item] = (x, y, x + BRICK_W, y + BRICK_H, rows - r)

        self.paddle_x = WIDTH / 2
        self.paddle = self.canvas.create_rectangle(0, 0, 0, 0, fill="#ecf0f1", outline="")
        self.ball = self.canvas.create_oval(0, 0, 0, 0, fill="#ffffff", outline="")
        self.hud = self.canvas.create_text(10, 10, anchor="nw", fill="#bdc3c7",
                                           font=("Consolas", 12))
        self.msg = self.canvas.create_text(WIDTH / 2, HEIGHT / 2 + 40, fill="#ffffff",
                                           font=("Consolas", 18, "bold"), justify="center")
        self.reset_ball()
        self.draw()

    def reset_ball(self):
        self.state = "ready" if self.state not in ("over", "won") else self.state
        self.bx = self.paddle_x
        self.by = PADDLE_Y - BALL_R - 1
        angle = math.radians(random.uniform(-35, 35))
        self.vx = BALL_SPEED * math.sin(angle)
        self.vy = -BALL_SPEED * math.cos(angle)

    # ---------- input ----------
    def on_mouse(self, e):
        if self.state in ("ready", "playing"):
            self.paddle_x = e.x

    def on_space(self, _e):
        if self.state == "ready":
            self.state = "playing"
        elif self.state == "playing":
            self.state = "paused"
        elif self.state == "paused":
            self.state = "playing"
        elif self.state in ("over", "won"):
            self.new_game()

    # ---------- game loop ----------
    def loop(self):
        self.update()
        self.draw()
        self.root.after(FPS_MS, self.loop)

    def update(self):
        if self.state in ("ready", "playing"):
            if "Left" in self.keys:
                self.paddle_x -= PADDLE_SPEED
            if "Right" in self.keys:
                self.paddle_x += PADDLE_SPEED
            self.paddle_x = max(PADDLE_W / 2, min(WIDTH - PADDLE_W / 2, self.paddle_x))

        if self.state == "ready":
            self.bx = self.paddle_x
            self.by = PADDLE_Y - BALL_R - 1
            return
        if self.state != "playing":
            return

        self.bx += self.vx
        self.by += self.vy

        # walls
        if self.bx < BALL_R:
            self.bx, self.vx = BALL_R, abs(self.vx)
        elif self.bx > WIDTH - BALL_R:
            self.bx, self.vx = WIDTH - BALL_R, -abs(self.vx)
        if self.by < BALL_R:
            self.by, self.vy = BALL_R, abs(self.vy)

        # paddle: bounce angle depends on where the ball hits
        px1, px2 = self.paddle_x - PADDLE_W / 2, self.paddle_x + PADDLE_W / 2
        if (self.vy > 0 and PADDLE_Y - BALL_R <= self.by <= PADDLE_Y + PADDLE_H
                and px1 - BALL_R <= self.bx <= px2 + BALL_R):
            offset = (self.bx - self.paddle_x) / (PADDLE_W / 2)  # -1..1
            angle = math.radians(offset * 60)
            speed = min(math.hypot(self.vx, self.vy) * 1.01, BALL_SPEED * 1.8)
            self.vx = speed * math.sin(angle)
            self.vy = -speed * math.cos(angle)
            self.by = PADDLE_Y - BALL_R

        self.hit_bricks()

        # fell off the bottom
        if self.by > HEIGHT + BALL_R:
            self.lives -= 1
            if self.lives <= 0:
                self.state = "over"
            else:
                self.state = "ready"
                self.reset_ball()

    def hit_bricks(self):
        for item, (x1, y1, x2, y2, pts) in list(self.bricks.items()):
            # closest point on the brick to the ball centre
            cx = max(x1, min(self.bx, x2))
            cy = max(y1, min(self.by, y2))
            dx, dy = self.bx - cx, self.by - cy
            if dx * dx + dy * dy > BALL_R * BALL_R:
                continue
            # bounce on the axis with the smaller penetration
            if abs(dx) > abs(dy):
                self.vx = abs(self.vx) if dx > 0 else -abs(self.vx)
            else:
                self.vy = abs(self.vy) if dy > 0 else -abs(self.vy)
            self.canvas.delete(item)
            del self.bricks[item]
            self.score += pts * 10
            if not self.bricks:
                self.level += 1
                self.state = "ready"
                self.build_level()
            return  # one brick per frame is enough

    # ---------- drawing ----------
    def draw(self):
        c = self.canvas
        c.coords(self.paddle, self.paddle_x - PADDLE_W / 2, PADDLE_Y,
                 self.paddle_x + PADDLE_W / 2, PADDLE_Y + PADDLE_H)
        c.coords(self.ball, self.bx - BALL_R, self.by - BALL_R,
                 self.bx + BALL_R, self.by + BALL_R)
        c.itemconfig(self.hud, text=f"Score: {self.score}   Lives: {self.lives}   Level: {self.level}")
        text = {
            "ready": "Press SPACE to launch",
            "paused": "PAUSED\nPress SPACE to resume",
            "over": f"GAME OVER\nScore: {self.score}\nSPACE or R to restart",
            "playing": "",
        }.get(self.state, "")
        c.itemconfig(self.msg, text=text)


if __name__ == "__main__":
    root = tk.Tk()
    Arkanoid(root)
    root.mainloop()
```





## list big files

```python
"""Find the top N largest files in common user folders (Documents, Desktop, ...)."""

import heapq
import os
import sys
from pathlib import Path

TOP_N = 5


def common_places():
    home = Path.home()
    names = ["Documents", "Desktop", "Downloads", "Pictures", "Videos", "Music"]
    return [home / n for n in names if (home / n).is_dir()]


def human(size):
    for unit in ("B", "KB", "MB", "GB", "TB"):
        if size < 1024 or unit == "TB":
            return f"{size:.1f} {unit}" if unit != "B" else f"{size} B"
        size /= 1024


def largest_files(roots, n=TOP_N):
    heap = []  # min-heap of (size, path), keeps only the n largest
    for root in roots:
        # onerror=None: silently skip folders we cannot read
        for dirpath, _dirs, files in os.walk(root, onerror=None):
            for name in files:
                path = os.path.join(dirpath, name)
                try:
                    if os.path.islink(path):
                        continue
                    size = os.path.getsize(path)
                except OSError:
                    continue
                if len(heap) < n:
                    heapq.heappush(heap, (size, path))
                elif size > heap[0][0]:
                    heapq.heapreplace(heap, (size, path))
    return sorted(heap, reverse=True)


def main():
    # Optional: pass your own folders as arguments
    roots = [Path(a) for a in sys.argv[1:]] or common_places()
    if not roots:
        print("No folders to scan.")
        return

    print("Scanning:")
    for r in roots:
        print(f"  {r}")
    print()

    results = largest_files(roots)
    if not results:
        print("No files found.")
        return

    print(f"Top {len(results)} largest files:")
    for i, (size, path) in enumerate(results, 1):
        print(f"{i}. {human(size):>10}  {path}")


if __name__ == "__main__":
    main()

```





## map function

```python
words = ['cup', 'sky', 'work', 'coin', 'atom', 'spy', 'lake', 'forest', 'town', 'war']

upper_words = list(map(lambda word: word.upper(), words))
print(upper_words)
print(words)

from math import sqrt

vals = [4, 9, 21, 49, 81, 36]

vals_sqr = list(map(lambda val: sqrt(val), vals))
print(vals_sqr)
```



## filtering

```python
words = ['cup', 'sky', 'work', 'coin', 'atom', 'spy', 'lake', 'forest', 'town', 'war']

words_cw = list(filter(lambda word: word.startswith('w') or word.startswith('c') , words))
print(words_cw)

words_cw = list(filter(lambda word: word.startswith(('w', 'c')), words))
print(words_cw)
```




Using `filter` with lambda:

```python
vals = [1, -2, 3, 0, 9, -5]


positives = list(filter(lambda e: e > 0, vals))
print(positives)

negatives = list(filter(lambda e: e < 0, vals))
print(negatives)
```



Using `filter` function

```python
vals = [1, -2, 3, 0, 9, -5]

def is_positive(e):
    if e > 0:
        return True

def is_negative(e):
    if e < 0:
        return True


positives = list(filter(is_positive, vals))
print(positives)

negatives = list(filter(is_negative, vals))
print(negatives)
```



Using loops:

```python
vals = [1, -2, 3, 0, 9, -5]

pos = []
neg = []

for val in vals:
    if val > 0:
        pos.append(val)

    if val < 0:
        neg.append(val)


print(pos)
print(neg)
```





## Play audio

```python
from playsound3 import playsound

playsound("aesop_cat_mice.mp3")                 # blocks until finished
sound = playsound("song.mp3", block=False)
sound.stop()
```


The `words.txt`:

```
war
sky
cloud
terminal
computer
snake
coin
pen 
contemporary
small 
fack
back
bottom
rock
pencil
spectacles
plant
```

The `thermopylae.txt`:

```
The Battle of Thermopylae was fought between an alliance of Greek city-states, 
led by King Leonidas of Sparta, and the Persian Empire of Xerxes I over the 
course of three days, during the second Persian invasion of Greece.
```

```python

# print unique values
# sort values in ascending & descenging orders
# sum values using while loop

vals = [-2, 0, 1, 9, 3, -5, 7, 2, 8, 1, 2, 9, 3]

vals = [-2, 0, 1, 9, 3, -5, 7, 2, 8, 1, 2, 9, 3]


total = 0
i = 0
n = len(vals)

while i < n:
    total = total + vals[i]
    i += 1

print(total)
print(sum(vals))


print(set(vals))

vals.sort()
print(vals)

vals.sort(reverse=True)
print(vals)

# print min, max, avg, sum, median of values
# sort values in ascending & descending orders
vals2 = (4, 2, -8, 2, 1, 9, 8, 4, 3 -1)

import statistics

print(min(vals2))
print(max(vals2))
print(statistics.mean(vals2))
print(sum(vals2))
print(statistics.median(vals2))

print(sorted(vals2))
print(sorted(vals2, reverse=True))

# pick and print a random word
# print all words in UPPERCASE
words = ['sky', 'blue', 'small', 'back', 'water']

import random

n = len(words)

r = random.randint(0, n-1)
print(words[r])

print('----------------------------------')

print(random.choice(words))


for word in words:
    print(word.upper())



# sum these values
data = '1,2,3,4,5,6,7,8,9,10'

parts = data.split(',')
total = 0

for part in parts:
    total += int(part)

print(total)

# create a list of 100 random values 1-100
# print first 10 values
# print last 10 values
import random 

random_vals = []

for _ in range(100):
    r = random.randint(1, 101)
    random_vals.append(r)

print(random_vals[:11])
print(random_vals[-10:])


# read words.txt and count the number of words 

filename = 'words.txt'
cleaned_words = []


with open(filename, 'r') as fd:

    lines = fd.readlines()

    for line in lines:
        cleaned_line = line.strip()

        if cleaned_line != '':
            cleaned_words.append(cleaned_line)

    print(lines)
    print(len(lines))

    print(cleaned_words)
    print(len(cleaned_words))


# read thermopylae.txt and count the number of words
# and unique words
filename = 'thermopylae.txt'

with open(filename, 'r') as fd:
    content = fd.read()

    content2 = content.replace(',', '').replace('.', '')

    print(content2)
    words = content2.split()

    print(len(words))
    print(len(set(words)))
```





## Reading files

```python
filename = 'words.txt'

with open(filename, 'r') as fd:

    for line in fd:
        print(line.strip())
```


## Tetris 

```python
import arcade
import random
import time

# Constants
SCREEN_WIDTH = 300
SCREEN_HEIGHT = 600
SCREEN_TITLE = "Tetris"

BOARD_WIDTH = 10
BOARD_HEIGHT = 20
BLOCK_SIZE = 30

# Colors for each piece type
COLORS = {
    "I": arcade.color.CYAN,
    "O": arcade.color.YELLOW,
    "T": arcade.color.PURPLE,
    "S": arcade.color.GREEN,
    "Z": arcade.color.RED,
    "J": arcade.color.BLUE,
    "L": arcade.color.ORANGE,
}

# Piece shapes (relative offsets)
SHAPES = {
    "I": [(0, 0), (1, 0), (2, 0), (3, 0)],
    "O": [(0, 0), (1, 0), (0, 1), (1, 1)],
    "T": [(1, 0), (0, 1), (1, 1), (2, 1)],
    "S": [(1, 0), (2, 0), (0, 1), (1, 1)],
    "Z": [(0, 0), (1, 0), (1, 1), (2, 1)],
    "J": [(0, 0), (0, 1), (1, 1), (2, 1)],
    "L": [(2, 0), (0, 1), (1, 1), (2, 1)],
}


class Tetromino:
    def __init__(self, kind):
        self.kind = kind
        self.color = COLORS[kind]
        self.blocks = [list(b) for b in SHAPES[kind]]
        self.x = BOARD_WIDTH // 2 - 2
        self.y = BOARD_HEIGHT - 2

    def cells(self):
        return [(self.x + bx, self.y + by) for bx, by in self.blocks]

    def rotate(self):
        # Rotate 90 degrees clockwise around piece origin
        new_blocks = []
        for bx, by in self.blocks:
            # (x,y) -> (y, -x) relative; shift to keep non-negative
            new_blocks.append([by, -bx])
        # normalize
        min_x = min(b[0] for b in new_blocks)
        min_y = min(b[1] for b in new_blocks)
        for b in new_blocks:
            b[0] -= min_x
            b[1] -= min_y
        self.blocks = new_blocks


class TetrisWindow(arcade.Window):
    def __init__(self):
        super().__init__(SCREEN_WIDTH, SCREEN_HEIGHT, SCREEN_TITLE)
        arcade.set_background_color(arcade.color.BLACK)
        self.board = [[None for _ in range(BOARD_WIDTH)] for _ in range(BOARD_HEIGHT)]
        self.current = None
        self.next_piece = random.choice(list(SHAPES.keys()))
        self.score = 0
        self.game_over = False
        self.drop_interval = 0.5
        self.last_drop = time.time()
        self.spawn_piece()

    def spawn_piece(self):
        kind = self.next_piece
        self.next_piece = random.choice(list(SHAPES.keys()))
        self.current = Tetromino(kind)
        if not self.valid_position(self.current):
            self.game_over = True

    def valid_position(self, piece, dx=0, dy=0, blocks=None):
        if blocks is None:
            blocks = piece.blocks
        for bx, by in blocks:
            x = piece.x + bx + dx
            y = piece.y + by + dy
            if x < 0 or x >= BOARD_WIDTH or y < 0:
                return False
            if y < BOARD_HEIGHT and self.board[y][x] is not None:
                return False
        return True

    def lock_piece(self):
        for x, y in self.current.cells():
            if 0 <= y < BOARD_HEIGHT and 0 <= x < BOARD_WIDTH:
                self.board[y][x] = self.current.color
        self.clear_lines()
        self.spawn_piece()

    def clear_lines(self):
        new_board = [row for row in self.board if any(c is None for c in row)]
        cleared = BOARD_HEIGHT - len(new_board)
        while len(new_board) < BOARD_HEIGHT:
            new_board.append([None for _ in range(BOARD_WIDTH)])
        self.board = new_board
        self.score += cleared * 100

    def on_draw(self):
        self.clear()
        # Draw board
        for y in range(BOARD_HEIGHT):
            for x in range(BOARD_WIDTH):
                color = self.board[y][x]
                if color is not None:
                    arcade.draw_rect_filled(
                        arcade.rect.XYWH(
                            x * BLOCK_SIZE + BLOCK_SIZE / 2,
                            y * BLOCK_SIZE + BLOCK_SIZE / 2,
                            BLOCK_SIZE - 2,
                            BLOCK_SIZE - 2,
                        ),
                        color,
                    )
        # Draw current piece
        if self.current is not None and not self.game_over:
            for x, y in self.current.cells():
                arcade.draw_rect_filled(
                    arcade.rect.XYWH(
                        x * BLOCK_SIZE + BLOCK_SIZE / 2,
                        y * BLOCK_SIZE + BLOCK_SIZE / 2,
                        BLOCK_SIZE - 2,
                        BLOCK_SIZE - 2,
                    ),
                    self.current.color,
                )
        # Score
        arcade.draw_text(f"Score: {self.score}", 10, SCREEN_HEIGHT - 20, arcade.color.WHITE, 14)
        if self.game_over:
            arcade.draw_text("GAME OVER", SCREEN_WIDTH / 2, SCREEN_HEIGHT / 2,
                            arcade.color.RED, 32, anchor_x="center")

    def on_update(self, delta_time):
        if self.game_over or self.current is None:
            return
        now = time.time()
        if now - self.last_drop >= self.drop_interval:
            self.last_drop = now
            if self.valid_position(self.current, dy=-1):
                self.current.y -= 1
            else:
                self.lock_piece()

    def on_key_press(self, key, modifiers):
        if self.game_over:
            return
        if key == arcade.key.LEFT:
            if self.valid_position(self.current, dx=-1):
                self.current.x -= 1
        elif key == arcade.key.RIGHT:
            if self.valid_position(self.current, dx=1):
                self.current.x += 1
        elif key == arcade.key.DOWN:
            if self.valid_position(self.current, dy=-1):
                self.current.y -= 1
        elif key == arcade.key.UP:
            # Try rotation
            old_blocks = [list(b) for b in self.current.blocks]
            self.current.rotate()
            if not self.valid_position(self.current):
                self.current.blocks = old_blocks
        elif key == arcade.key.SPACE:
            while self.valid_position(self.current, dy=-1):
                self.current.y -= 1
            self.lock_piece()


def main():
    window = TetrisWindow()
    arcade.run()


if __name__ == "__main__":
    main()
```





```json
{
    "terminal.integrated.defaultProfile.windows": "Command Prompt",
    "editor.fontFamily": "'JetBrains Mono', 'Cascadia Code', Consolas, 'Courier New', monospace",
    "editor.minimap.enabled": false,
    "editor.rulers": [
        80
    ],
    "editor.stickyScroll.enabled": false,
    "editor.renderWhitespace": "all",
}
```




## Bar chart with matplotlib

```python
#!/usr/bin/env python3
"""
Bar chart of the world's top 10 military spenders in 2025.

Data source: SIPRI Fact Sheet "Trends in World Military Expenditure, 2025"
(April 2026), figures in billions of current US dollars.
"""

import matplotlib.pyplot as plt

countries = [
    "USA", "China", "Russia", "Germany", "India",
    "UK", "Ukraine", "Saudi Arabia", "France", "Japan",
]

spending = [954, 336, 190, 114, 92.1, 89.0, 84.1, 83.2, 68.0, 62.2]

fig, ax = plt.subplots(figsize=(11, 6))

bars = ax.bar(countries, spending, color="steelblue", edgecolor="black",
              linewidth=0.6)

# Highlight the top spender
bars[0].set_color("firebrick")
bars[0].set_edgecolor("black")

# Value labels above each bar
ax.bar_label(bars, labels=[f"${v:g}B" for v in spending],
             padding=3, fontsize=9)

ax.set_title("Top 10 Military Spenders in 2025", fontsize=14,
             fontweight="bold")
ax.set_xlabel("Country", fontsize=11)
ax.set_ylabel("Military expenditure (billion USD)", fontsize=11)
ax.set_ylim(0, max(spending) * 1.1)

ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
ax.yaxis.grid(True, linestyle="--", alpha=0.5)
ax.set_axisbelow(True)

fig.text(0.99, 0.01, "Source: SIPRI, April 2026", ha="right",
         fontsize=8, color="gray")

plt.tight_layout()
plt.savefig("military_spenders.png", dpi=150, bbox_inches="tight")
plt.show()
```



## Generating random values

```python
# Vytvor zoznam 100 prvkov nahodnych cisiel v rozsahu 1-100

import random

random_values = []

for _ in range(100):
    r = random.randint(1, 100)
    random_values.append(r)

print(random_values)
```


## Indexing

```python
# print 11
mix = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))

print(mix[3][3][3][1])
```



## Matrix multiplication

```python
import numpy as np

a1 = np.array([1, 2, 3])
a2 = a1 * 3

print("a1 : ", a1)
print("a2 : ", a2)
```



## Integer notations

```python
# print in decimal, binary, octal and hexadecimal notation
x = 17_551

print(f"Decimal:     {x:d}")
print(f"Binary:      {x:b}")     # or bin(x)
print(f"Octal:       {x:o}")     # or oct(x)
print(f"Hexadecimal: {x:x}")     # or hex(x)
print(f"Hexadecimal: {x:X}")     # or hex(x)
```






## Opakovanie

```python
# print message John Doe is 34 years old gardener with fstring
name = "John Doe"
age = 34
occupation = "gardener"

msg = f'{name} is {age} years old {occupation}'
print(msg)

# print all negative values
# print all positive values
nums = [1, 2, 3, -4, 5, 6, -7, 8, 9, -10]

print('negative values:')
for num in nums:
    if num < 0:
        print(num)

print('positive values:')
for num in nums:
    if num > 0:
        print(num)

# print word falcon 8 times in a row
# print word falcon 10 times in a column
word = 'falcon'

for _ in range(8):
    print(word, end=' ')

print('\n------------------------')

for _ in range(10):
    print(word)

print('------------------------')

print((word + ' ') * 8)

print((word + '\n') * 10)

# calculate sum of vals with for loop
vals = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
total = 0

for val in vals:
    total += val

print(total)

# calculate sum of values <55...755>
total = 0

for i in range(55, 756):
    total = total + i

print(total)

# print 5 random values in range <1..100>
# with while loop
import random

i = 0

while i < 5:
    r = random.randint(1, 100)
    print(r)

    i += 1

print('-----------------------------------')

for _ in range(5):
    r = random.randint(1, 100)
    print(r)


# print 1, 4, last, last but one chars
# print falcon & sky from the string
msg = "an old falcon in the sky"

print(msg[0])
print(msg[3])
print(msg[-1])
print(msg[-2])

print(msg[7:14])
print(msg[-3:])

# use input function to ask 2 values from user
# and calculate and print their addition, subtraction, multiplication
x = int(input("Enter first value: "))
y = int(input("Enter second value: "))

print('addition: ', x + y)
print('subtraction: ', x - y)
print('multiplication: ', x * y)
```












```python
# membership.py

items = ("coin", "book", "pencil", "spoon", "paper")

if "coin" in items:
    print("There is a coin in the tuple")
else:
    print("There is no coin in the tuple")

if "bowl" not in items:
    print("There is no bowl in the tuple")
else:
    print("There is a bowl in the tuple")

print('--------------------------------')

if 'a' in 'apple':
    print('a is there')
else:
    print('a is not there')

if 'z' not in 'apple':
    print('z is not there')
else:
    print('z is there')
```














```python
x = input('Enter first number: ')
y = input('Enter second number: ')

print('Addition: ', int(x) + int(y))
```



```python
import numpy as np

A = np.array([[1, 2],
              [3, 4]])

B = np.array([[5, 6],
              [7, 8]])

print("A @ B (matrix product):")
print(A @ B)
```


```python
import statistics


salaries = [980, 1200, 1350, 990, 1250, 1890, 2000, 1400, 1200, 1400, 780, 990, 1200]

print(min(salaries))
print(max(salaries))
print(sum(salaries))
print(len(salaries))

print(statistics.mean(salaries))
print(statistics.median(salaries))
```






## Pandas

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.arange(0, 1200, 2), columns=['A'])
print(df)
# df.index = df.index + 1

series = df['A']

# Common descriptive statistics in pandas
print('count:', series.count())
print('sum:', series.sum())
print('mean:', series.mean())
print('median:', series.median())
print('minimum:', series.min())
print('maximum:', series.max())
print('standard deviation:', series.std())
print('variance:', series.var())
print('25th percentile:', series.quantile(0.25))
print('75th percentile:', series.quantile(0.75))
print('range:', series.max() - series.min())

# A compact overview of the main statistics
print(series.describe())
```



## Generate user data

```python
from faker import Faker

faker = Faker()

file_name = 'test_users.csv'

with open(file_name, 'w') as fd:

    headers = 'id,first_name,last_name,city,salary\n'
    fd.write(headers)


    for idx in range(1, 100_001):

        first_name = faker.first_name()
        last_name = faker.last_name()
        city = faker.city()
        salary = faker.random_int(850, 5000)

        row = f'{idx},{first_name},{last_name},{city},{salary}\n'
        fd.write(row)


print('file created OK')
```





```python
mix = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))
```


https://python-fiddle.com/examples/matplotlib

## Read CSV file


```python
import csv


minimum_salary = 50_000
maximum_salary = 80_000

with open("users.csv", newline="", encoding="utf-8") as users_file:
	users = csv.DictReader(users_file)

	for user in users:
		salary = int(user["salary"])
		if minimum_salary <= salary <= maximum_salary:
			print(
				f"{user['first_name']} {user['last_name']} "
				f"({user['email']}) earns ${salary:,}."
			)

```





## fstrings

```python
meno = input('Zadaj svoje meno: ')
povolanie = input('Zadaj svoje povolanie: ')
vek = input('Zadaj svoj vek: ')



msg = f'Meno: {meno} ; Povolanie: {povolanie}; Vek: {vek}'

print(msg)
```


```python
x = input('Enter first number:')
y = input('Enter second number:')

# '11'
print(int(x) + int(y))
```


## Riesenie

```python
# using list comprehensions, select all a) positive values, b) negative values
# c) positive and even values
vals = (1, 2, -3, -4, 0, 1, 0, 2, 9)

positives = [val for val in vals if val > 0]
print(positives)

negatives = [val for val in vals if val < 0]
print(negatives)

positive_even = [val for val in vals if val > 0 and val % 2 == 0]
print(positive_even)

# generate 100 random values between 1-100
# a) print first, second, last, last but one elements
# b) calculate sum, min, max, len of the numbers
import random 

rand_vals = []

for _ in range(100):

    random_val = random.randint(1, 100)
    rand_vals.append(random_val)


print(rand_vals[0], rand_vals[1], rand_vals[-1], rand_vals[-2])
print(rand_vals)

print(sum(rand_vals), min(rand_vals), max(rand_vals), len(rand_vals))


# using list comprehensions, select words a) with lenght 4, b) starting with 'c'
# c) starting with 'c' or 'w'
words = ['sky', 'blue', 'nord', 'war', 'small', 'cup', 'colour', 'water']

words_len4 = [word for word in words if len(word) == 4]
print(words_len4)

words_start_c = [word for word in words if word.startswith('c')]
print(words_start_c)

words_start_c_or_w = [word for word in words if word.startswith('c') or word.startswith('w')]
print(words_start_c_or_w)


# read words.txt 
# a) print all words
# b) print all cleaned words
# c) print all cleaned words starting with 'w' or 'c'

filename = 'words.txt'

with open(filename, 'r') as fd:

    lines = fd.readlines()
    print(lines)

    words_cleaned = [line.strip() for line in lines]
    print(words_cleaned)

    words_cleaned_w_c = [word for word in words_cleaned if word.startswith('w') or word.startswith('c')]
    print(words_cleaned_w_c)


# install matplotlib and using AI, create a pie chart

import matplotlib.pyplot as plt

# Dáta pre koláčový graf
labels = ['Jablká', 'Banány', 'Čerešne', 'Hrušky']
sizes = [35, 25, 20, 20]
colors = ['#ff9999','#66b3ff','#99ff99','#ffcc99']
explode = (0.1, 0, 0, 0)  # Zvýraznenie prvého rezu (Jablká)

# Vytvorenie grafu
fig, ax = plt.subplots()
ax.pie(sizes, explode=explode, labels=labels, colors=colors, autopct='%1.1f%%',
        shadow=True, startangle=90)

ax.axis('equal')  # Zabezpečí, že graf bude kruhový
plt.title('Predaj ovocia')


plt.savefig('piechart.png')

# Zobrazenie grafu
# plt.show()
```



## Opakovanie

The `words.txt` file:

```
back
small
rock
blue
cup
cloud
past
water
```


```python
# using list comprehensions, select all a) positive values, b) negative values
# c) positive and even values
vals = (1, 2, -3, -4, 0, 1, 0, 2, 9)


# generate 100 random values between 1-100
# a) print first, second, last, last but one elements
# b) calculate sum, min, max, len of the numbers
import random 

rand_vals = []


# using list comprehensions, select words a) with lenght 4, b) starting with 'c'
# c) starting with 'c' or 'w'
words = ['sky', 'blue', 'nord', 'war', 'small', 'cup', 'colour', 'water']


# read words.txt 
# a) print all words
# b) print all cleaned words
# c) print all cleaned words starting with 'w' or 'c'


# install matplotlib and using AI, create a pie chart
```













https://visualstudio.microsoft.com/downloads/?q=build+tools

## DeepSeek example

```python
import os
from openai import OpenAI

api_key = os.getenv("DEEPSEEK_API_KEY")
url = 'https://api.deepseek.com'

client = OpenAI(api_key=api_key, base_url=url)

prompt = 'Is Pluto a planet?'

response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": prompt}]
)

print(response.choices[0].message.content)
```



## Pandas & CSV

```python
# import csv
import pandas

filename = 'users.csv'

df = pandas.read_csv(filename)

salaries = df['salary']

print('Mean:', salaries.mean())
print('Min :', salaries.min())
print('Max :', salaries.max())
print('Sum :', salaries.sum())
```


## list comprehensions

```python
a = [1, "2", "3", 4, 5, 6]

b = [int(e) for e in a]

print(b)
print(sum(b))
print(a)


words = ["sky", "blue", "cup", "cold", "mark"]
words_upper = [word.upper() for word in words]
words_titled = [word.title() for word in words]

print(words_upper)
print(words_titled)
```


## Name clash

```python
vals = [1, 2, 3, 4, 5]

# sum = 0 je chyba
suma = 0 

for val in vals:
    suma += val

print(suma)

print(sum(vals))
```

## Arcade game

```python
import arcade

# --- Game Constants ---
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
SCREEN_TITLE = "Arkanoid with Arcade"

PADDLE_WIDTH = 100
PADDLE_HEIGHT = 15
BALL_RADIUS = 8

BRICK_WIDTH = 65
BRICK_HEIGHT = 20
BRICK_SPACING = 5
BRICK_ROWS = 5
BRICK_COLS = 10

class ArkanoidGame(arcade.Window):
    def __init__(self):
        super().__init__(SCREEN_WIDTH, SCREEN_HEIGHT, SCREEN_TITLE)
        arcade.set_background_color(arcade.color.EERIE_BLACK)
        
        # Sprite lists
        self.paddle_list = None
        self.ball_list = None
        self.brick_list = None
        
        # Individual sprites
        self.paddle = None
        self.ball = None

    def setup(self):
        """ Initialize or restart the game. """
        self.paddle_list = arcade.SpriteList()
        self.ball_list = arcade.SpriteList()
        self.brick_list = arcade.SpriteList()

        # Set up the paddle
        self.paddle = arcade.SpriteSolidColor(PADDLE_WIDTH, PADDLE_HEIGHT, arcade.color.ELECTRIC_BLUE)
        self.paddle.center_x = SCREEN_WIDTH // 2
        self.paddle.center_y = 50
        self.paddle_list.append(self.paddle)

        # Set up the ball
        self.ball = arcade.SpriteCircle(BALL_RADIUS, arcade.color.WHITE)
        self.ball.center_x = SCREEN_WIDTH // 2
        self.ball.center_y = 100
        self.ball.change_x = 4  # Initial horizontal speed
        self.ball.change_y = 4  # Initial vertical speed
        self.ball_list.append(self.ball)

        # Set up the bricks
        x_offset = (SCREEN_WIDTH - (BRICK_COLS * (BRICK_WIDTH + BRICK_SPACING))) // 2
        
        for row in range(BRICK_ROWS):
            for column in range(BRICK_COLS):
                brick = arcade.SpriteSolidColor(BRICK_WIDTH, BRICK_HEIGHT, arcade.color.CRIMSON)
                brick.center_x = x_offset + column * (BRICK_WIDTH + BRICK_SPACING) + (BRICK_WIDTH // 2)
                brick.center_y = SCREEN_HEIGHT - 60 - row * (BRICK_HEIGHT + BRICK_SPACING)
                self.brick_list.append(brick)

    def on_draw(self):
        """ Render the screen. """
        self.clear()
        self.paddle_list.draw()
        self.ball_list.draw()
        self.brick_list.draw()

    def on_mouse_motion(self, x, y, dx, dy):
        """ Move paddle with the mouse. """
        self.paddle.center_x = x
        
        # Prevent the paddle from moving off-screen
        if self.paddle.left < 0:
            self.paddle.left = 0
        if self.paddle.right > SCREEN_WIDTH:
            self.paddle.right = SCREEN_WIDTH

    def on_update(self, delta_time):
        """ Game logic and physics. """
        # Move the ball
        self.ball.center_x += self.ball.change_x
        self.ball.center_y += self.ball.change_y

        # Bounce off walls (left, right, top)
        if self.ball.left < 0 or self.ball.right > SCREEN_WIDTH:
            self.ball.change_x *= -1
        if self.ball.top > SCREEN_HEIGHT:
            self.ball.change_y *= -1
            
        # Ball fell through the bottom (Game Over / Restart)
        if self.ball.bottom < 0:
            self.setup()

        # Bounce off the paddle
        if arcade.check_for_collision(self.ball, self.paddle):
            self.ball.bottom = self.paddle.top  # Prevent ball getting stuck inside paddle
            self.ball.change_y *= -1

        # Bounce off bricks and destroy them
        hit_list = arcade.check_for_collision_with_list(self.ball, self.brick_list)
        if len(hit_list) > 0:
            self.ball.change_y *= -1  # Simple vertical bounce 
            for brick in hit_list:
                brick.remove_from_sprite_lists()

        # You win! Restart game when all bricks are gone
        if len(self.brick_list) == 0:
            self.setup()

if __name__ == "__main__":
    game = ArkanoidGame()
    game.setup()
    arcade.run()
```


## Fetch page

```python
# pip install requests

import requests

url = "https://example.com"

try:
    # Send a GET request to the URL
    response = requests.get(url)
    
    # Raise an exception for bad status codes (4xx or 5xx)
    response.raise_for_status()
    
    # Print the HTML content of the page
    print(response.text)
    
except requests.exceptions.RequestException as e:
    print(f"An error occurred while fetching the page: {e}")
```



## Opakovanie

`words.txt` file:

```
small
rock
nice
raw
atom
car
cup
cloud
water
```


```python

# sum values 355, 340, 345 ..., 550, 555

# filter negative values
# filter negative values that are even
vals = (-9, -8, 4, -2, 0, 1, 9, -4, 5, -5, 6)

# transform words into an uppercase list
# sort words in descending order
words = ['sky', 'town', 'map', 'cool', 'cup', 'snow', 'war']

# pick a random value from words
# pick tree random values from words
words = ['sky', 'town', 'map', 'cool', 'cup', 'snow', 'war']

# create a custom function that calculates absolute value of a number

# clean words (create a list of cleaned words)
words = [' sky  ', '\ntown\t\t', '  map', 'cool', '  cup\n', '  snow', 'war']

# calculate sum of values
values = [1, 2, 3, '4', '5', 6, 7, 8, 9, 10]

# read words from words.txt in a list and clean them
filename = 'words.txt'
with open(filename, 'r') as file:
    ...

# using AI, create a script that will get a home page of https://example.com
# install & use requests library

# using AI, create a simple arkanoid game
# use and install arcade library
```

## Riesenie

```python
# sum values 355, 340, 345 ..., 550, 555

total = 0

for n in range(355, 560, 5):
    total += n

print(total)


# filter negative values
# filter negative values that are even
vals = (-9, -8, 4, -2, 0, 1, 9, -4, 5, -5, 6)

negatives = list(filter(lambda e: e < 0, vals))
print(negatives)

negatives_even = list(filter(lambda e: e < 0 and e % 2 == 0, vals))
print(negatives_even)

# transform words into an uppercase list
# sort words in descending order
words = ['sky', 'town', 'map', 'cool', 'cup', 'snow', 'war']

words_upper = list(map(lambda word: word.upper(), words))
print(words_upper)

words.sort(reverse=True)
print(words)

# pick a random value from words
# pick three random values from words
words = ['sky', 'town', 'map', 'cool', 'cup', 'snow', 'war']

import random

random_word = random.choice(words)
print(random_word)

random_words_3 = random.sample(words, 3)
print(random_words_3)


# create a custom function that calculates absolute value of a number

def absolute(e):

    if e < 0:
        return -e
    else:
        return e

print(absolute(-5))
print(absolute(5))
print(absolute(-15))


# clean words (create a list of cleaned words)
words = [' sky  ', '\ntown\t\t', '  map', 'cool', '  cup\n', '  snow', 'war']

words_cleaned = list(map(lambda word: word.strip(), words))
print(words)
print(words_cleaned)


# calculate sum of values
values = [1, 2, 3, '4', '5', 6, 7, 8, 9, 10]
# print(sum(values))

values_cleaned = list(map(lambda e: int(e), values))
print(sum(values_cleaned))


# read words from words.txt in a list and clean them
filename = 'words.txt'
with open(filename, 'r') as file:
    words = file.readlines()
    print(words)

    words_cleaned = list(map(lambda word: word.strip(), words))
    print(words_cleaned)
```



`echo %DEEPSEEK_API_KEY%`

## Filter, map file

`words.txt`:

```
small
rock
nice
raw
atom
car
cup
cloud
water
```

```python
filename = 'words.txt'

with open(filename, 'r') as file:

    words = file.readlines()
    print(words)

    words_cleaned = list(map(lambda word: word.strip(), words))
    print(words_cleaned)

    words_3 = list(filter(lambda word: len(word) == 3, words_cleaned))
    print(words_3)
```

## filter function

```python
# filter, map

# def is_negative(e):
#     return e < 0

# def is_positive(e):
#     return e > 0

vals = (1, 0, -1, -3, 9, 5, 6, 7, -8)

negatives = list(filter(lambda e: e < 0, vals))
print(negatives)

positives = list(filter(lambda e: e > 0, vals))
print(positives)

print(vals)

words = ['war', 'water', 'cup', 'cloud', 'sky', 'forest']

words_len_3 = list(filter(lambda word: len(word) == 3 ,words))
print(words_len_3)
```

## map function

```python
# filter, map

# def times10(e):
#     return e * 10

vals = [1, 2, 3, 4, 5]

vals2 = list(map(lambda e: e * 10, vals))
print(vals2)

words = ['war', 'water', 'cup', 'cloud', 'sky', 'forest']

words_uppercase = list(map(lambda word: word.upper(), words))
print(words_uppercase)


# print('falcon'.upper())
# print('The Milky Way'.lower())
```


## Random sample

```python
import random

words = ['sky', 'cup', 'war', 'auto', 'plant', 'cup', 'cloud', 'car']

res = random.choices(words, k=3, weights=[100, 5, 3, 1, 1, 10, 8, 1])
print(res)
```


## implicitne parametre funkcii

```python
# print(1, end=' ')
# print(2, end=' ')
# print(3, end=' ')
# print(4, end=' ')
# print(5, end=' ')
# print(6, end=' ')

print(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, sep=', ')
print('sky', 'blue', 'sink', 'pen', 'rock', sep='|')
```



## Opakovanie

```python
# vypis John Doe is 34 years old gardener pomocou fstringu
name = "John Doe"
age = 34
occupation = 'gardener'

# vypis 1, 3, predposledny a posledny prvok
# zotried slova zostupne a vzostupne
words = ['small', 'rock', 'nice', 'atom', 'car', 'cup', 'cloud', 'water']

# zaokruhli na 3 desatinne miesta
vals3 = (47.32342, 11.21221325, 24.23222, 32.2345, 32.3266)

# spocitaj celkovy pocet znakov v slovach
words = ['small', 'rock', 'nice', 'atom', 'car']

# vypocitaj sumu pomocou for loopu
# vypocitaj sumu, min, max, average, velkost pomocou built-in funkcii
data = [2, 1, 4, 0, -1, 2, -9, 6, 7, -2, 1, -6]

# vypis frazu 9 krat
msg = 'an old falcon'

# spocitaj pocet samohlasok
msg = 'an old falcon in the sky'

# vypis slova zacinajuce na r
# vypis slova konciace na r
# vypis slova zacinajuce na w alebo w
words = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

# vypíš pre každé číslo, či je kladné, záporné, nula
vals = (-2, 0, 1, 3, -4, 5, -9)

# vypis cisla zo zoznamu
items = [2, -3, ('cool', 'hot'), 4.5, 6, 'small', True]

# vygeneruj zoznam 100 nahodnych cisiel v rozsahu 1-100
rand_vals = []

# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

import random

# vygeneruj zoznam 100 nahodnych cisiel v rozsahu 1-100
rand_vals = []

for _ in range(100):
    random_val = random.randint(1, 100)
    rand_vals.append(random_val)

print(rand_vals)
```



## Riesenia

```python
# vypis John Doe is 34 years old gardener pomocou fstringu
name = "John Doe"
age = 34
occupation = 'gardener'

print(f'{name} is {age} years old {occupation}')

# vypis 1, 3, predposledny a posledny prvok
# zotried slova zostupne a vzostupne
words = ['small', 'rock', 'nice', 'atom', 'car', 'cup', 'cloud', 'water']

print(words[0])
print(words[2])
print(words[-2])
print(words[-1])

# zaokruhli na 3 desatinne miesta
vals3 = (47.32342, 11.21221325, 24.23222, 32.2345, 32.3266)

for val in vals3:
    print(round(val, 3))

# spocitaj celkovy pocet znakov v slovach
words = ['small', 'rock', 'nice', 'atom', 'car']

# for loop, len, total
total = 0

for word in words:
    total = total + len(word)

print(total)


# vypocitaj sumu pomocou for loopu
# vypocitaj sumu, min, max, average, velkost pomocou built-in funkcii
data = [2, 1, 4, 0, -1, 2, -9, 6, 7, -2, 1, -6]

# for loop, suma, 

suma = 0

for number in data:
    suma += number

print(suma)

print(sum(data))
print(min(data))
print(max(data))
print(sum(data)/len(data))
print(len(data))

# vypis frazu 9 krat
msg = 'an old falcon'

for _ in range(9):
    print(msg)

# spocitaj pocet samohlasok
msg = 'an old falcon in the sky'

total = 0

for c in msg:
    if c == 'a':
        total += 1
    elif c == 'e':
        total += 1
    elif c == 'i':
        total += 1
    elif c == 'o':
        total += 1
    elif c == 'u':
        total += 1

print(total)


# vypis slova zacinajuce na r
# vypis slova konciace na r
# vypis slova zacinajuce na c alebo w
words = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

for word in words:
    if word.startswith('r'):
        print(word)


for word in words:
    if word.endswith('r'):
        print(word)

for word in words:
    if word.startswith('c') or word.startswith('w'):
        print(word)


# vypíš pre každé číslo, či je kladné, záporné, nula
vals = (-2, 0, 1, 3, -4, 5, -9)

for val in vals:
    
    if val < 0:
        print(f'{val}: negative value')
    elif val > 0:
        print(f'{val}: positive value')
    elif val == 0:
        print(f'{val}: zero')


# vypis cisla zo zoznamu
items = [2, -3, ('cool', 'hot'), 4.5, 6, 'small', True]

for item in items:
    if type(item) == int or type(item) == float:
        print(item)

# zapis tieto slova do suboru words.txt do jedneho stlpca
# nacitaj tieto slova zo suboru spat do zoznamu
words = ['small', 'rock', 'nice', 'raw', 'atom', 'car', 'cup', 'cloud', 'water']

# with open('words.txt', 'w') as file:
#     for word in words:
#         file.write(word + '\n')

# Ctrl + /

with open('words.txt', 'r') as file:
    words = file.readlines()

print(words)
```












## input & elif

```python
# A, B, C, D, E, FX
grade = input('Enter your math grade:')


if grade == 'A':
    print('excellent')
elif grade == 'B':
    print('good')
elif grade == 'C':
    print('OK')
elif grade == 'D':
    print('could be better')
elif grade == 'E':
    print('ehm...')
elif grade == 'FX':
    print('failed')
else:
    print('not a valid grade')



print('end of program')
```



## input funkcia

```python
name = input('Enter your name:')

print(f'hello {name}')
```


## elif

```python

vals = (-2, 0, 1, 3, -4, 5, -9)

for val in vals:

    if val > 0:
        print(val, 'positive value')
    elif val < 0:
        print(val, 'negative value')
    elif val == 0:
        print(val, 'zero')
```


## type function

```python
result = 3 + 4.5   # 7.5 — result is a float
print(result)
print(type(result)) # <class 'float'>


word = 'sky'
print(type(word))

n = 34
print(type(n))

x = 5.6
print(type(x))
```



## Rounding

```python
import math

# 100 m is 0.1 km
distance = 0.1
# 9.87 s converted to hours
time = 9.87 / 3600

speed = distance / time

print(math.ceil(speed))
print(math.floor(speed))

print(f'The average speed of a sprinter is {speed} km/h')
print(f'The average speed of a sprinter is {round(speed, 2)} km/h')
```


```python
# spocitaj cisla od 355 ... 785 s krokovanim 5
# 355 + 360 + 365 + ... + 785

total = 0

for number in range(355, 790, 5):
    total = total + number


print(total)
```


## membership operators

```python
# membership.py

items = ("coin", "book", "pencil", "spoon", "paper")

if "coin" in items:
    print("There is a coin in the tuple")
else:
    print("There is no coin in the tuple")

if "bowl" not in items:
    print("There is no bowl in the tuple")
else:
    print("There is a bowl in the tuple")


word = 'falcon'

if 'f' in word:
    print('f is there')
else:
    print('f is not there')

if 'c' not in word:
    print('c is not there')
else:
    print('c is there')
```


## or operator

```python
print(True or True)
print(True or False)
print(False or True)
print(False or False)

words = ['apple', 'banana', 'sky', 'war', 'cup', 'coin']

for word in words:
    if word.startswith('w') or word.startswith('c'):
        print(word)
```


## Pretypovanie

```python
print(5 + 4)
print('hello' + ' there')

print(5 * 4)
print('falcon\n' * 4)


# 3 -> "3"
print(str(3) + ' falcons')

a = 3
b = '4'

# '4' -> 4
print(a + int(b))
```


## Opakovanie

```python

# vypis slovo 'falcon' 15 krat
word = 'falcon'
...

# spoj slova dokopy a vypis
w1 = 'an'
w2 = 'old'
w3 = 'falcon'
...

# vypis tri nahodne cisla
import random
...

# vypis pomocou fstringu 'John Doe is 34 years old gardener'
name = 'John Doe'
age = 34
occupation = 'gardener'
...

# vypis slova pomocou for cyklu a pocet ich znakov
words = ['small', 'rock', 'nice', 'atom', 'car']
...
```



## Riesenia

```python
# vypis slovo 'falcon' 15 krat
word = 'falcon'

for i in range(15):
    print(word)

# -----------------------------

i = 0

while i < 15:
    print(word)
    i += 1

# -----------------------------

word = 'falcon\n'

print(word * 15)


# spoj slova dokopy a vypis
w1 = 'an'
w2 = 'old'
w3 = 'falcon'

word = w1 + ' ' + w2 + ' ' + w3
print(word)

word = f'{w1} {w2} {w3}'
print(word)


# vypis tri nahodne cisla od 1 - 100
import random

r1 = random.randint(1, 100)
r2 = random.randint(1, 100)
r3 = random.randint(1, 100)

print(r1, r2, r3)

# vypis pomocou fstringu 'John Doe is 34 years old gardener'
name = 'John Doe'
age = 34
occupation = 'gardener'

msg = f"{name} is {age} years old {occupation}"
print(msg)


# vypis slova pomocou for cyklu a pocet ich znakov
words = ['small', 'rock', 'nice', 'atom', 'car']

for word in words:
    print(word, len(word))

```




















## Control characters

```python
msg = 'and\nold\nfalcon'
print(msg)

msg = 'and\told\tfalcon'
print(msg)
```

## Quotes and genitive

```python
print("There are many stars.")
print("He said, \"Which one is your favourite?\"")
print('He said, "Which one is your favourite?"')

print('This is Tom\'s Lucy\'s cat')
print("This is Tom's and Lucy's cat")
```

## Formatting strings

```python
name = 'Jozef'
age = 45
occupation = 'driver'

print('%s is %d years old and he is a %s' % (name, age, occupation))
print('{} is {} years old and he is a {}'.format(name, age, occupation))
print(f'{name} is {age} years old and he is a {occupation}')
```



## Builtins

```python
x = 55
y = -100

print(abs(x))
print(abs(y))

word = 'falcon'
print(len(word))

words = ['sky','water', 'coin']
print(len(words))

print(pow(2,2))
print(pow(2,3))
print(pow(2,5))

print(round(5.6732, 2))
print(round(5.6721, 3))

# min, max, sum
vals = [1, 2, 3, 4, 5]

print(min(vals))
print(max(vals))
print(sum(vals))
```







## Recap

```python
# output with fstring: John Doe is 34 years old gardener
name = 'John Doe'
age = 34
occupation = 'gardener'

# print min, max, sum, len of values
vals = (1, -2, -5, 0, 9, 11, 3)

# using for loop calculate sum of values
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)


import random

# create a list of 100 random integers
# calculate sum
# print first 10 elements
# print last 10 elements
rand_vals = []

# print randomly three words from the list
# sort words in ascending and descending orders
# filter words starting with 'w'
# filter words having 3 chars and starting with 's'
# transform words into uppercase and print them
# write these words into a file
words = ['sky', 'blue', 'war', 'warm', 'north', 'car', 'sly', 'water', 'atom', 'yard']
```


## filter & map

```python
# map - transforming dataq
# filter - filtering data

def is_negative(e):
    return e < 0

def is_positive(e):
    ...

def is_even(e):
    ...

def is_odd(e):
    ...

vals = [1, 2, -3, -4, 5]

negs = list(filter(is_negative, vals))
print(negs)

pos = list(filter(...))
print(pos)

odds = ...
evens = ...
```


https://www.youtube.com/watch?v=EB7dQv1ALCU&t=23s

## VS Code settings

```json
{
    "terminal.integrated.defaultProfile.windows": "Command Prompt",
    "editor.fontFamily": "'JetBrains Mono', 'Cascadia Code', Consolas, 'Courier New', monospace",
    "editor.minimap.enabled": false,
    "editor.rulers": [
        80
    ],
}
```






## print 11

```python
mix = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))
```

## Formatting output

```csv
id,first_name,last_name,email,salary
1,Kristine,Mcmahon,hawkinsdiane@example.net,42478
2,Robert,Montgomery,asmith@example.com,58191
3,Christine,Austin,smedina@example.com,87948
4,Joshua,Cruz,mary33@example.com,68633
5,Nicole,Todd,bradleybryant@example.com,42254
6,Nicholas,Kline,jenniferevans@example.com,70166
7,Tracy,Walton,kenneth19@example.com,91830
8,Cindy,Pena,murphydeanna@example.org,60064
9,Joshua,Serrano,davidphillips@example.net,72239
10,Joseph,Robinson,sandra06@example.net,87451
```

```python
from rich.console import Console
from rich.table import Table
import csv

console = Console()

table = Table(title="Employee Records", show_header=True, header_style="bold magenta")

# Open and read data from users.csv
with open("users.csv", mode="r", encoding="utf-8") as file:
    reader = csv.reader(file)
    headers = next(reader)
    
    # Add columns dynamically based on CSV headers
    for header in headers:
        table.add_column(
            header.replace("_", " ").title(), 
            justify="right" if header in ["id", "salary"] else "left"
        )
    
    # Add rows and format the salary column with commas and a dollar sign
    for row in reader:
        if len(row) >= 5:
            row[4] = f"${int(row[4]):,}"
        table.add_row(*row)

console.print(table)
```



## Bar chart

```python
import matplotlib.pyplot as plt

# Data
categories = ["A", "B", "C", "D", "E"]
values = [5, 7, 3, 8, 6]

# Create bar chart
plt.bar(categories, values, color="skyblue")

# Add labels and title
plt.title("Simple Bar Chart")
plt.xlabel("Categories")
plt.ylabel("Values")

# Display the chart
plt.show()
```

















```python
from google import genai
from google.genai import types
import os

api_key = os.getenv("AI_STUDIO_API_KEY")
client = genai.Client(api_key=api_key)
model = "gemini-3.1-flash-lite"


local_file = 'obchod.pdf'
doc_data = open(local_file, 'rb').read()

prompt = "Summarize this document"
response = client.models.generate_content(
    model=model,
    contents=[
        types.Part.from_bytes(
            data=doc_data,
            mime_type='application/pdf',
        ),
        prompt
    ]
)

print(response.text)
```




## Modern wat to work with files


```python
try: 

    with open('data.txt', 'r') as f:

        lines = f.readlines()

        for line in lines:
            print(line.rstrip())


except IOError as e:

    print(f'Error opening file: {e}')
```


## FileNotFoundError

```python
file_name = input('Enter the name of the file to read: ')

try:

    with open(file_name, 'r') as file:
        data = file.read()

        print(data)

except FileNotFoundError:
    print(f"Error: The file '{file_name}' was not found.")
    print("Please check the file name and try again.")
```






# Priklady


```python
# in the examples, use random and list comprehensions


# select a random colour from the list of colours
# select two random colours from the list of colours
# select colours which have 4 letters in their name
colours = ['red', 'green', 'blue', 'yellow', 
           'orange', 'purple', 'pink', 'brown', 'black', 'white']

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10]

# select words that start with the letter 's'
# select words that contain the letter 'f'
# select words that start end end with the letter 'r'
# select words that start with the letter 's' and end with the letter 'n'
words = ['sky', 'cloud', 'rain', 'cup', 'tree', 'leaf', 'flower', 'grass',
         'sun', 'wind', 'storm', 'snow', 'fog', 'hail', 'thunder']

```

## Riesenia

```python
import random

# select a random colour from the list of colours
# select two random colours from the list of colours
# select colours which have 4 letters in their name
colours = ['red', 'green', 'blue', 'yellow', 
           'orange', 'purple', 'pink', 'brown', 'black', 'white']


random_colour = random.choice(colours)
print(random_colour)

random_colours = random.sample(colours, k=2)
print(random_colours)

colours_len_4 = [colour for colour in colours if len(colour) == 4]
print(colours_len_4)

# select negative values that are even
# select positive values that are odd
vals = [1, -2, -3, 4, -5, 6, -7, 8, -9, 10]

res = [val for val in vals if val < 0 and val % 2 == 0]
print(res)

res2 = [val for val in vals if val > 0 if val % 2 == 1]
print(res2)


# select words that start with the letter 's'
# select words that contain the letter 'f'
# select words that start with 'f' end with the letter 'r'
# select words that start with the letter 's' and end with the letter 'n'
words = ['sky', 'cloud', 'rain', 'cup', 'tree', 'leaf', 'flower', 'grass',
         'sun', 'wind', 'storm', 'snow', 'fog', 'hail', 'thunder']


words_s = [word for word in words if word.startswith('s')]
print(words_s)

words_contains_f = [word for word in words if 'f' in word]
print(words_contains_f)

words_f_r = [word for word in words if word.startswith('f') and word.endswith('r')]
print(words_f_r)

words_s_n = [word for word in words if word.startswith('s') and word.endswith('n')]
print(words_s_n)
```



## Simple HTML page

```html
<!DOCTYPE html>

<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Môj prvý HTML dokument</title>

    <style>

        h1 {
            color: blue;
            font-size: 44px;
            font-family: Arial, sans-serif;
        }

        p {
            color: green;
            border: 1px solid black;
        }


    </style>

</head>


<body>

    <h1>
        Môj prvý HTML dokument
    </h1>

    <p>
        
        Ahoj! Toto je môj prvý HTML dokument.
    </p>

    <p>
        Je to veľmi zaujímavé.
    </p>


</body>


</html>
```


## Custom error 404 page.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>404 - Page Not Found</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen,
                Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow: hidden;
        }

        /* Animated background particles */
        body::before,
        body::after {
            content: '';
            position: fixed;
            width: 400px;
            height: 400px;
            border-radius: 50%;
            filter: blur(120px);
            opacity: 0.15;
            animation: drift 20s infinite alternate ease-in-out;
            z-index: 0;
        }

        body::before {
            background: #7b2ff7;
            top: -100px;
            left: -100px;
        }

        body::after {
            background: #00d4ff;
            bottom: -100px;
            right: -100px;
            animation-delay: -10s;
        }

        @keyframes drift {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(60px, 40px) scale(1.2); }
        }

        .container {
            text-align: center;
            position: relative;
            z-index: 1;
            animation: fadeIn 1s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .error-code {
            font-size: 160px;
            font-weight: 900;
            background: linear-gradient(135deg, #f093fb, #f5576c, #4facfe);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1;
            letter-spacing: -8px;
            position: relative;
            display: inline-block;
        }

        .error-code::after {
            content: '404';
            position: absolute;
            top: 4px;
            left: 4px;
            background: linear-gradient(135deg, #f093fb, #f5576c, #4facfe);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            opacity: 0.3;
            z-index: -1;
            filter: blur(8px);
        }

        .glitch-line {
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, #f093fb, #4facfe);
            border-radius: 2px;
            margin: 10px auto 30px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scaleX(1); }
            50% { opacity: 0.6; transform: scaleX(1.3); }
        }

        h1 {
            color: #fff;
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 12px;
        }

        .subtitle {
            color: rgba(255, 255, 255, 0.6);
            font-size: 18px;
            line-height: 1.6;
            max-width: 460px;
            margin: 0 auto 36px;
        }

        .actions {
            display: flex;
            gap: 16px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 32px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background: linear-gradient(135deg, #f093fb, #f5576c);
            color: #fff;
            box-shadow: 0 4px 20px rgba(245, 87, 108, 0.35);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 30px rgba(245, 87, 108, 0.5);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.08);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(4px);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-3px);
        }

        .btn svg {
            width: 18px;
            height: 18px;
            fill: currentColor;
            flex-shrink: 0;
        }

        .fun-fact {
            margin-top: 48px;
            padding: 16px 24px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            display: inline-block;
        }

        .fun-fact span {
            color: rgba(255, 255, 255, 0.4);
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 1px;
            display: block;
            margin-bottom: 4px;
        }

        .fun-fact p {
            color: rgba(255, 255, 255, 0.75);
            font-size: 15px;
        }

        /* Floating shapes decoration */
        .shape {
            position: fixed;
            border-radius: 50%;
            opacity: 0.06;
            z-index: 0;
            animation: float 12s infinite alternate ease-in-out;
        }

        .shape-1 {
            width: 180px;
            height: 180px;
            background: #f093fb;
            top: 20%;
            right: 10%;
            animation-delay: -4s;
        }

        .shape-2 {
            width: 120px;
            height: 120px;
            background: #4facfe;
            bottom: 25%;
            left: 8%;
            animation-delay: -8s;
        }

        .shape-3 {
            width: 80px;
            height: 80px;
            background: #f5576c;
            top: 60%;
            right: 25%;
            animation-delay: -2s;
        }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); }
            100% { transform: translateY(-30px) rotate(15deg); }
        }

        @media (max-width: 480px) {
            .error-code { font-size: 100px; }
            h1 { font-size: 24px; }
            .subtitle { font-size: 16px; }
            .btn { padding: 12px 24px; font-size: 14px; }
        }
    </style>
</head>
<body>
    <!-- Decorative shapes -->
    <div class="shape shape-1"></div>
    <div class="shape shape-2"></div>
    <div class="shape shape-3"></div>

    <div class="container">
        <div class="error-code">404</div>
        <span class="glitch-line"></span>
        <h1>Lost in Space</h1>
        <p class="subtitle">
            The page you're looking for has drifted off into the cosmos.
            Let's get you back to solid ground.
        </p>
        <div class="actions">
            <a href="/" class="btn btn-primary">
                <svg viewBox="0 0 24 24"><path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/></svg>
                Go Home
            </a>
            <a href="javascript:history.back()" class="btn btn-secondary">
                <svg viewBox="0 0 24 24"><path d="M20 11H7.83l5.59-5.59L12 4l-8 8 8 8 1.41-1.41L7.83 13H20v-2z"/></svg>
                Go Back
            </a>
        </div>
        <div class="fun-fact">
            <span>Did you know?</span>
            <p>The HTTP 404 code was invented at CERN and the first was served in 1992.</p>
        </div>
    </div>
</body>
</html>
```













````
---
name: disk-explorer
description: 'Explore disk contents using advanced coreutils commands (find, du, ls, grep, stat). Use when: locating files by name/pattern/size/date, analyzing disk usage, searching file contents, or viewing directory structures.'
argument-hint: 'path or search query (e.g. "find all .py files over 1MB in /tmp")'
user-invocable: true
---

# Disk Explorer

Find files, analyze disk usage, and explore directory 
structures using advanced coreutils commands. Don't use Powershell.
Use the find command from the coreutils package which is installed 
on the my Windows OS: It is located in 
"C:\Program Files\coreutils\bin\find.exe"

## When to Use

- **Find files by name/pattern** — Locate files matching a name, glob, or regex
- **Find files by size** — Files above/below a specific size threshold
- **Find files by date** — Recently modified, created, or accessed files
- **Disk usage analysis** — Show largest files/folders consuming space
- **Search file contents** — Find files containing specific text/patterns
- **Directory structure view** — Visualize folder hierarchy

## Prerequisites

- Coreutils (`find`, `du`, `ls`, `grep`, `stat`, `tree`) — preinstalled on most systems


## Procedure

### 1. Identify the target path and search criteria

Ask the user:
- Which directory to search (default: current working directory)
- What to find (name pattern, size range, date range, file type, content)
- Any exclusions or depth limits

### 2. Choose and run the appropriate command

#### Find files by name/pattern

```bash
# By exact name
find /path -name "filename.txt"

# By case-insensitive name
find /path -iname "*.py"

# By regex pattern
find /path -regex ".*\.\(py\|js\)$"
```

#### Find files by size

```bash
# Files larger than 100MB
find /path -type f -size +100M

# Files smaller than 1KB
find /path -type f -size -1k

# Files between 10MB and 100MB
find /path -type f -size +10M -size -100M

# Empty files
find /path -type f -empty
```

#### Find files by date

```bash
# Modified in the last 7 days
find /path -type f -mtime -7

# Modified more than 30 days ago
find /path -type f -mtime +30

# Modified in the last 24 hours (in minutes)
find /path -type f -mmin -1440

# Accessed exactly 10 days ago
find /path -type f -atime 10

# Created (born) in last 2 days (Linux 4.0+)
find /path -type f -newerBt "2 days ago"
```

#### Find by file type

```bash
# Directories only
find /path -type d

# Regular files only
find /path -type f

# Symbolic links
find /path -type l
```

#### Disk usage analysis

```bash
# Show directory sizes (human-readable)
du -sh /path/*

# Top 10 largest directories (depth 1)
du -sh /path/*/ | sort -rh | head -10

# Top 20 largest files
find /path -type f -exec du -Sh {} + | sort -rh | head -20

# Summary of total size per file extension
find /path -type f | sed 's/.*\.//' | sort | uniq -c | sort -rh
```

#### Search file contents

```bash
# Recursive grep for a string
grep -r "search_term" /path

# Case-insensitive search with line numbers
grep -rin "search_term" /path

# Search only .py files
grep -r --include="*.py" "search_term" /path

# Show files with matches (not lines)
grep -rl "search_term" /path
```

#### Directory structure view

```bash
# Tree view (if tree is installed)
tree /path -L 2

# Tree showing only directories
tree /path -d

# Indented list using find
find /path -type f | sed 's|[^/]*/|  |g'

# Full listing with sizes
ls -lhR /path | head -50
```

#### Combined / advanced queries

```bash
# Large old log files (candidates for cleanup)
find /path -name "*.log" -type f -size +10M -mtime +30

# Count files per directory
find /path -type d -exec sh -c 'echo "$1: $(find "$1" -maxdepth 1 -type f | wc -l)"' _ {} \;

# Files with permissions 777 (security risk)
find /path -type f -perm 0777

# Find and execute action (e.g., delete old temp files)
find /path -name "*.tmp" -type f -mtime +7 -delete
```

### 3. Present results

- Summarize the findings clearly (count, total size, locations)
- Highlight any anomalies (very large files, old cruft, permission issues)
- Offer to refine the search or take action (delete, move, compress)

## Tips

- Use `-maxdepth N` to limit recursion depth and speed up searches
- Use `-mount` (or `-xdev`) to stay on one filesystem (avoid network mounts)
- Combine `find` with `-exec` for batch operations (delete, chmod, chown)
- Pipe to `head` or `less` for large result sets
- For very large directories, prefer `locate` (if mlocate/plocate is installed) over `find` for speed

## Common Pitfalls

- **Escaping**: Remember to quote or escape wildcards (`find . -name "*.txt"`)
- **Permission errors**: Use `2>/dev/null` to suppress "Permission denied" noise: `find /path -type f 2>/dev/null`
````



````
---
name: currenttime
description: This skill provides the 
  current time in a specified timezone. If no timezone is provided, it defaults to UTC.
---


Run the following Python code to get the current time 
in a specified timezone. If no timezone is provided, it defaults to UTC.

```python
from datetime import datetime


timezone = 'Europe/Bratislava'

def current_datetime():
    return datetime.now()

def current_datetime_timezone(timezone):
    return datetime.now(timezone)


print("Current date and time:", current_datetime())
print("Current date and time in timezone", timezone, ":", current_datetime_timezone(timezone))
```
````













```python
import json
import requests

url = 'http://api.open-notify.org/iss-now.json'

resp = requests.get(url)

data = resp.json()
print(data)

print(data['timestamp'])
print(data['iss_position'])
print(data['message'])
```


```python
# use list comprehension the get all 3 letter words
# create upper-case list list from words starting with 'c'
words = ['sky', 'word', 'cup', 'brown', 'eleven', 'car']


words_3 = [word for word in words if len(word) == 3]
print(words_3)

words_c_upper = [word.upper() for word in words if word.startswith('c')]
print(words_c_upper)
```



## list comprehensions

```python

a = ['a', 2, [-4, 5], 'c', 12, 3, 'd', [1, 2]]

b = [e for e in a if type(e) == int]
c = [e for e in a if type(e) == str]
d = [e for e in a if type(e) == list]

print(b)
print(c)
print(d)
```


## Opakovanie

```python
# select all negative values
vals = [-1, 0, 1, 2, 3, 4, 5, -9]

# select all words starting with the letter 'c'
# select all words starting with the letter 'c' or 'w'
words = ['sky', 'cloud', 'rain', 'word', 'cup', 'sun', 'wind', 'storm']


# select all boolean values from the items tuple
items = (True, 'apple', 42, 3.14, None, False, 
         [1, 2, 3], {'key': 'value'})

# transform all the words in the list to title case
# transform all vals into positive values
```

## Riesenia

```python
# def is_negative(x):
#     return x < 0

# select all negative values
vals = [-1, 0, 1, 2, 3, 4, 5, -9]

negs = list(filter(lambda e: e < 0, vals))
print(negs)

# select all words starting with the letter 'c'
# select all words starting with the letter 'c' or 'w'
words = ['sky', 'cloud', 'rain', 'word', 'cup', 'sun', 'wind', 'storm']

words_c = list(filter(lambda word: word.startswith('c'), words))
print(words_c)

words_c_w = list(filter(lambda word: word.startswith('c') or word.startswith('w') , words))
print(words_c_w)

words_c_w = list(filter(lambda word: word.startswith(('c', 'w')) , words))
print(words_c_w)

# select all boolean values from the items tuple
items = (True, 'apple', 42, 3.14, None, False, 
         [1, 2, 3], {'key': 'value'})

bool_vals = tuple(filter(lambda item: type(item) == bool, items))
print(bool_vals)


words_titled = list(map(lambda word: word.title(), words))
print(words_titled)

vals_positive = tuple(map(lambda val: abs(val), vals))
print(vals_positive)
```




## Faker 

```python
from faker import Faker

faker = Faker('sk_SK')

file_name = 'users_sk.csv'

with open(file_name, 'w', encoding='utf-8') as file:

    header = f'id,first_name,last_name,city,phone_number,email\n'
    file.write(header)

    for i in range(1, 100_001):


        _id = i
        first_name = faker.first_name()
        last_name = faker.last_name()
        city = faker.city()
        phone = faker.phone_number()
        email = faker.safe_email()

        row = f'{_id},{first_name},{last_name},{city},{phone},{email}\n'
        file.write(row)
```



## Simple DeepSeek chat

```python
import requests
import os

api_key = os.getenv('DEEPSEEK_API_KEY')

if not api_key:
    raise ValueError("DEEPSEEK_API_KEY environment variable not set")

url = 'https://api.deepseek.com/v1/chat/completions'
model = 'deepseek-v4-flash'
prompt = 'Is pluto a planet?'

headers = {
    'Authorization': f'Bearer {api_key}',
    'Content-Type': 'application/json'
}

payload = {
    'model': model,
    'messages': [
        {'role': 'user', 'content': prompt}
    ],
    'temperature': 0.7,
    'max_tokens': 1024
}

response = requests.post(url, headers=headers, json=payload)
response.raise_for_status()

data = response.json()
print(data['choices'][0]['message']['content'])
```














## DeepSeek chat

```python
import os
from openai import OpenAI

api_key = os.getenv("DEEPSEEK_API_KEY")
url = 'https://api.deepseek.com'

client = OpenAI(api_key=api_key, base_url=url)

prompt = 'Is Pluto a planet?'

response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": prompt}]
)

print(response.choices[0].message.content)
```



## append to file

```python
filename = 'output.txt'

with open(filename, 'a') as file:

    text = 'hello there 4!\n'
    file.write(text)

print('end of program')
```


## read file

```python


filename = 'thermopylae.txt'

with open(filename, 'r') as file: 
    content = file.read()
    print(content)

print('end of program')
```



## map function with lambda

```python

vals = [1, 2, 3, 4, 5]


vals_2 = list(map(lambda e: e * 2, vals))
print(vals_2)
vals_3 = list(map(lambda e: e * e * e, vals))
print(vals_3)
```


## map function

```python
vals = [1, 2, 3, 4, 5]


def twice(e):
    return 2 * e

def cube(e):
    return e * e * e

vals_2 = list(map(twice, vals))
print(vals_2)

vals_3 = list(map(cube, vals))
print(vals_3)
```

## filter function with lambda

```python
vals = [2, -3, 4, 9, 0, 1, -2, -4]

positive_values = list(filter(lambda e: e > 0, vals))
print(positive_values)

negative_values = list(filter(lambda e: e < 0 , vals))
print(negative_values)
```


## filter function

```python
def is_positive(e):
    return e > 0

def is_negative(e):
    return e < 0

vals = [2, -3, 4, 9, 0, 1, -2, -4]

positive_values = list(filter(is_positive, vals))
print(positive_values)

negative_values = list(filter(is_negative, vals))
print(negative_values)
```


## unnamed variable

```python
word = 'falcon'

for _ in range(1, 8):
    print(word)
```


## Column selection

```
first name   last name      occupation         
John         Doe            gardener           
Roger        Roe            driver             
Paul         Novak          teacher            
Jane         Smith          accountant         
Lucia        Dorak          programmer         
Robert       Williams       soldier            
```

Shift + Alt + Mouse drag  
Ctrl + Shift + Alt + Cursor keys  



## rich table

```python
"""Simple demonstration of the rich library — creating a table."""

from rich.console import Console
from rich.table import Table
from rich import print as rprint

# ── Quick preview: rich print ──
rprint("\n[bold cyan]📦 rich[/] [green]library demo[/]\n")

# ── Create a table ──
table = Table(title="📊 Monthly Sales Report", title_style="bold magenta")

# Define columns
table.add_column("Month", style="cyan", no_wrap=True)
table.add_column("Revenue", justify="right", style="green")
table.add_column("Expenses", justify="right", style="red")
table.add_column("Profit", justify="right", style="bold yellow")
table.add_column("Status", justify="center")

# Add rows
table.add_row("January",  "$45,200", "$32,100", "$13,100", "✅")
table.add_row("February", "$42,800", "$30,500", "$12,300", "✅")
table.add_row("March",    "$51,300", "$35,200", "$16,100", "✅")
table.add_row("April",    "$38,900", "$31,800",  "$7,100", "⚠️")
table.add_row("May",      "$47,600", "$30,100", "$17,500", "✅")
table.add_row("June",     "$55,000", "$36,400", "$18,600", "✅")
table.add_row("July",     "$41,200", "$33,700",  "$7,500", "⚠️")
table.add_row("August",   "$49,800", "$32,900", "$16,900", "✅")
table.add_row("September","$53,400", "$34,600", "$18,800", "✅")
table.add_row("October",  "$48,100", "$31,200", "$16,900", "✅")
table.add_row("November", "$56,700", "$37,800", "$18,900", "✅")
table.add_row("December", "$62,300", "$40,100", "$22,200", "✅")

# Add a separator row (footer summary)
table.add_section()
table.add_row(
    "[bold]Total[/]",
    "[bold]$592,300[/]",
    "[bold]$406,400[/]",
    "[bold]$185,900[/]",
    "[bold]🟢[/]",
    end_section=True,
)

# Render the table
console = Console()
console.print(table, justify="center")

# ── Bonus: styled summary panel ──
from rich.panel import Panel
from rich.text import Text

summary = Text()
summary.append("\nTotal Revenue:  ", style="white")
summary.append("$592,300\n", style="bold green")
summary.append("Total Expenses: ", style="white")
summary.append("$406,400\n", style="bold red")
summary.append("Net Profit:     ", style="white")
summary.append("$185,900\n", style="bold yellow")
summary.append("Profit Margin:  ", style="white")
summary.append("31.4%\n", style="bold cyan")

panel = Panel(
    summary,
    title="[bold magenta]📈 Summary[/]",
    border_style="blue",
    padding=(1, 4),
)
console.print(panel, justify="center")

rprint("\n[dim]✨ Built with [link=https://rich.readthedocs.io/]rich[/][/]\n")
```



## fstring fun

```python
def cube(x):
    return x * x * x

n = 10

print(f'{n} cubed is: {cube(n)}')
```


## Opakovanie 

```python
# spocitaj pocet pismen
words = ['sky', 'power', 'auto', 'small', 'car', 'tea', 'cup']

# spocitaj cisla
vals = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10']

# spocitaj cisla
data = '1,2,3,4,5,6,7,8,9,10'

# vyber nahodne 3 cisla
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

# nahodnym sposobom preusporiadaj cisla
vals2 = (10, 20, 30, 40, 50, 60, 70, 80, 90, 100)
```


## Riesenia

```python
# spocitaj pocet pismen
words = ['sky', 'power', 'auto', 'small', 'car', 'tea', 'cup']

count = 0
for word in words:
    count += len(word)

print(f'# of characters: {count}')


# spocitaj cisla
vals = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10']

suma = 0
for val in vals:
    suma += int(val)

print(suma)


# spocitaj cisla
data = '1,2,3,4,5,6,7,8,9,10'
parts = data.split(',')
print(parts)

suma = 0
for part in parts:
    suma += int(part)

print(suma)


# vyber nahodne 3 cisla
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

three_random_vals = random.sample(vals, 3)
print(three_random_vals)

import random


# nahodnym sposobom preusporiadaj cisla
vals2 = (10, 20, 30, 40, 50, 60, 70, 80, 90, 100)
vals3 = list(vals2)

random.shuffle(vals3)
print(vals3)
```

https://docs.google.com/document/d/1K81CLCzao6z_S242dqPF8dHgHFv4g31J7EQ1PYBg9aY/edit?usp=drive_link

## random funtions

```python
import random

# print(dir(random))

vals = [1, 2, 3, 4, 5]
print(vals)
random.shuffle(vals)
print(vals)

words = ['sky', 'tower', 'small', 'blue', 'cup']
random_word = random.choice(words)
print(random_word)

random_words = random.sample(words, 3)
print(random_words)
```




## name clash

```python
suma = 0
vals = (1, 2, 3, 4, 5)

for val in vals:
    suma += val

print(suma)


print(sum(vals))
```

## Bar chart

```python
import matplotlib.pyplot as plt

# Sample data
categories = ["Apples", "Bananas", "Cherries", "Dates", "Elderberries"]
sales = [120, 90, 150, 70, 110]
colors = ["#FF6B6B", "#FFD93D", "#FF8C94", "#6BCB77", "#4D96FF"]

# Create the bar chart
plt.figure(figsize=(8, 5))
bars = plt.bar(categories, sales, color=colors, edgecolor="white", linewidth=1.5)

# Add value labels on top of each bar
for bar in bars:
    plt.text(
        bar.get_x() + bar.get_width() / 2,
        bar.get_height() + 2,
        str(bar.get_height()),
        ha="center",
        va="bottom",
        fontsize=11,
        fontweight="bold",
    )

# Labels and title
plt.xlabel("Fruit", fontsize=12)
plt.ylabel("Sales (units)", fontsize=12)
plt.title("Fruit Sales by Category", fontsize=14, fontweight="bold", pad=15)

# Remove top and right spines for a cleaner look
plt.gca().spines["top"].set_visible(False)
plt.gca().spines["right"].set_visible(False)

# Grid for readability
plt.grid(axis="y", linestyle="--", alpha=0.4)

plt.tight_layout()
# plt.show()

plt.savefig('barchart.png')
```



## dictionary iteration

```python

data = { "de": "Germany", "sk": "Slovakia", "hu": "Hungary", "ru": "Russia" }    

for k in data:
    print(k, data[k])

for v in data.values():
    print(v)

for k, v in data.items():
    
    print(f"{k} is an abbreviation for {v}")
```

## range function

```python
#  spocitaj cisla od 500 - 850

suma = 0

for cislo in range(500, 851):
    suma += cislo

print(suma)

print(sum(range(500, 851)))
```



## for vs while loop

```python
word = 'falcon'

for i in range(7):
    print(word)


print('-----------------------')

i = 0

while i < 7:
    print(word)

    i += 1
```


## Opakovanie

```python

# vypis 7 krat slovo falcon
word = 'falcon'

# spocitaj posledne tri hodnoty
data = [11, 22, 33, 44, 55, 66, 77, 88]

# vytvor zoznam 30 tich nahodnych 
# cisiel z rozsahu 1-100
random_vals = []

# spocitaj sumu pomocou for loopu
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

# spocitaj sumu pomocou while loopu
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

# spocitaj pocet samohlasok 
msg = 'and old falcon in the sky'

# spocitaj pocet slov vo vete
msg = 'There are seven falcons in the sky.'
```

Riesenia: 

```python
word = 'falcon '

print(word * 7)

i = 1 

while i <= 7:
    print(word)
    i += 1

# spocitaj posledne tri hodnoty
data = [11, 22, 33, 44, 55, 66, 77, 88]
x = data[-1]
y = data[-2]
z = data[-3]

print(x + y + z)


import random

# vytvor zoznam 30 tich nahodnych 
# cisiel z rozsahu 1-100
random_vals = []

i = 0

while i < 30:
    r = random.randint(1, 101)
    random_vals.append(r)

    i += 1

print(random_vals)

# spocitaj sumu pomocou for loopu
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

suma = 0
for val in vals:
    suma += val

print(suma)

# spocitaj sumu pomocou while loopu
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

i = 0
suma = 0

while i < len(vals):
    suma += vals[i]
    i += 1

print(suma)


# spocitaj pocet samohlasok 
msg = 'and old falcon in the sky'

count = 0

for character in msg:
    if character == 'a' or character == 'e' or character == 'e' \
        or character == 'i' or character == 'o' or character == 'u' \
        or character == 'y':
        count += 1

print(f'there are {count} vowels')

count = 0
print('----------------------------------')

for character in msg:
    if character in 'aeiouy':
        count += 1

print(f'there are {count} vowels')


# spocitaj pocet slov vo vete
msg = 'There are seven falcons in the sky.'

parts = msg.split()
print(parts)
print(len(parts))
```


## Opakovanie

```python
# napis hlasku John Doe ma 34 rokov pomocou fstringu

name = "John Doe"
age = 34

# napis slovo falcon 7 krat pomocou while loopu

# napis skript ktory zada vyzvu Enter your name a vypise Hello name!

# spocitaj sumu cisiel 1..10 pomocou while loopu
```

## Riesenia

```python
# napis hlasku John Doe ma 34 rokov pomocou fstringu

name = "John Doe"
age = 34

print(f'{name} is {age} years old')

# napis slovo falcon 7 krat pomocou while loopu
word = "falcon"
i = 0

while i < 7:

    print(word)
    i += 1

# napis skript ktory zada vyzvu Enter your name a vypise Hello name!

name = input("Enter your name: ")
print(f'Hello {name}!')

# spocitaj sumu cisiel 1..10 pomocou while loopu

i = 1
suma = 0

while i <= 10:
    suma += i
    i += 1

print(suma)
```






## Velkost retazcov

```python
s4 = "čerešňa"
print(len(s4))

s5 = "नमस्ते"
print(len(s5)) # correct is 3
```

## String formatting

```python
name = 'Peter'
age = 23
occupation = 'gardener'

# Peter is 23 years old and he is a gardener

print('%s is %d years old and he is a %s' % (name, age, occupation))
print('{} is {} years old and he is a {}'.format(name, age, occupation))
print(f'{name} is {age} years old and he is a {occupation}')
```

## not operator

```python
word = 'falcon'

character = 'f'

if character in word:
    print(f'{character} is in the word')
else:
    print(f'{character} is not in the word')

if character not in word:
    print(f'{character} is not in the word')
else:
    print(f'{character} is in the word')
```

## and operator

```python
age = 17
has_driving_licence = True

if age >= 18 and has_driving_licence == True:
    print('We can drive a car')
else:
    print('We cannot drive a car')
```


## type funkcia

```python
x = 23
print(x, type(x))

x = 'falcon'
print(x, type(x))

x = 34.5
print(x, type(x))
```

## Pretypovanie/casting

```python
x = '15'
y = '15'
print(int(x) + int(y))

n = 3
word = ' falcons'

print(str(n) + word)
```

```python
x = input("Enter a number: ")
y = input("Enter another number: ")

print('x + y is:', int(x) + int(y))
```

## input funkcia

```python
name = input("Enter your name: ")
age = input("Enter your age: ")

msg = f'{name} is {age} years old'
print(msg)
```

## Simple fstring

```python
name = 'John Doe'
age = 34

print(name, 'is', age, 'years old')

msg = f'{name} is {age} years old'
print(msg)
```

## Znak noveho riadku

```python
x = 12

print(x, end=' ')
print(x, end=' ')
print(x, end=' ')
print(x, end=' ')

print('\nand old falcon\na stormy night\na new car')
```

## Opakovanne vykovanie kodu

```python
i = 0

msg = 'and old falcon'

while i < 5:
    print(msg)
    i = i + 1
```



```python
import random

r = random.randint(-5, 5)

print(r)

if r > 0:
    print('The r variable is positive')
elif r < 0:
    print('The r variable is negative')
else:
    print('The r variable is zero')


print('end of program')
```





















```python
import sqlite3

con = sqlite3.connect('test.db')

with con:    
    
    cur = con.cursor()    
    cur.execute("SELECT * FROM cities")

    rows = cur.fetchall()

    for row in rows:
        # print(row)
        print(f'{row[0]} {row[1]} {row[2]}')
```



words.txt

```
sky
blue
small
fortune
back
alpha
current
car
belt
vase
plant
```


## Opakovanie

```python
# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

# write a script that asks for use name and 
# age and then prints out a message with the name and age

# remove all the extra spaces, create a list of words
# and sorted the words in alphabetical order, print the sorted list
text = 'there\n\t are \t\t\t14 dogs    and \n\n 7 cats in the park'

# print all the even numbers from 101 to 390

# generate 250 random values between -100 and 100 
# and add them to a list, print min, max, sum of the values

# read words.txt, clean the words and sort them in 
# alphabetical in descending order, print the sorted list**


```

Riesenia

```python
# sum the numbers in the list and print the result
data = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

suma = 0

for nested in data:
    suma += sum(nested)

print(suma)

suma = sum(sum(nested) for nested in data)
print(suma)

#------------------------------------
# write a script that asks for use name and 
# age and then prints out a message with the name and age

name = input("Enter your name: ")
age = input("Enter your age: ")

msg = f"Hello {name}, you are {age} years old."
print(msg)

#------------------------------------
# remove all the extra spaces, create a list of words
# and sorted the words in alphabetical order, print the sorted list
text = 'there\n\t are \t\t\t14 dogs    and \n\n 7 cats in the park'

# riesenie 1
text2 = text.replace('\n', ' ').replace('\t', ' ')

parts = text2.split(' ')
cleaned = [part for part in parts if part != '']
print(sorted(cleaned))

# riesenie 2
text = 'there\n\t are \t\t\t14 dogs    and \n\n 7 cats in the park'
import re

parts = re.split(r'\s+', text)
print(sorted(parts))

# ------------------------------------------

# print all the even numbers from 101 to 390

for i in range(101, 390):
    if i % 2 == 0:
        print(i, end=' ')

print()

# ------------------------------------------

# generate 250 random values between -100 and 100 
# and add them to a list, print min, max, sum of the values
import random

random.seed(42)  # Set a seed for reproducibility
# 1. riesenie
rand_vals = []
for i in range(250):
    rand_vals.append(random.randint(-100, 100))

print("Min:", min(rand_vals))
print("Max:", max(rand_vals))
print("Sum:", sum(rand_vals))
print(f'first 10 values: {rand_vals[:10]}')

print('---------------------------------')

random.seed(42)  # Set a seed for reproducibility

# 2. riesenie
rand_vals = [random.randint(-100, 100) for i in range(250)]
print("Min:", min(rand_vals))
print("Max:", max(rand_vals))
print("Sum:", sum(rand_vals))
print(f'first 10 values: {rand_vals[:10]}')

# ------------------------------------------

# read words.txt, clean the words and sort them in 
# alphabetical in descending order, print the sorted list

filename = 'words.txt'

with open(filename, 'r') as file:
    content = file.read()
    print(content)
    # print(repr(content))
    words = content.split('\n')
    words = [word for word in words if word != '']
    words.sort(reverse=True)
    print(words)
```

https://github.com/janbodnar/AI-Skolenie  
https://www.facebook.com/profile.php?id=61590475374227

`words.txt`

```
small
up
Door
rock
Sick
war
water
Old
moat
```

## Opakovanie

```python
# calcuate sum
data = "1,2,3,4;5,6;7,8,9,10"

# filter all positive and even values
# use list comprehension
vals = (-2, -3, 0, 1, 2, 9, 0, -6, 3, 2, 8, 7)

# filter all words with 3 letters with list comprehension
words = ['sky', 'time', 'glow', 'small', 'archon', 'car', 'cup']

# clean the words, and print all that start with letter c
# use list comprehensions
words = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

# read all words from words.txt, transform into small letters 
# and sort them


```

Riesenia

```python
words = [' sky', 'time ', ' glow', 'small\n\n', '\tarchon', ' car\r', 'cup']

words_cleaned = [word.strip() for word in words]
print(words_cleaned)
words_c = [word for word in words_cleaned if word.startswith('c')]
print(words_c)

# -----------------------------------------

# read all words from words.txt, transform into small letters 
# and sort them

# absolute paths
# filename = 'C:\\Users\\Admin\\Documents\\pyprogs\\test\\words.txt'
# filename = r'C:\Users\Admin\Documents\pyprogs\test\words.txt'
# filename = 'C:/Users/Admin/Documents/pyprogs/test/words.txt'

# relative paths
filename = 'data/words.txt'

words = []

with open(filename, 'r') as file:
    
    for line in file:
        words.append(line.strip())

    print(words)
    words2 = [word.lower() for word in words]
    print(sorted(words2))

```


`https://github.com/dolph/dictionary/blob/master/unix-words`

## Sentiment analysis

DeepSeek:

```python
import json
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.deepseek.com",
    api_key=os.environ.get("DEEPSEEK_API_KEY"),
)

slovak_movie_reviews = {
    1: "Príbeh bol úplne pútavý a herecké výkony brilantné. Nemohol som sa odtrhnúť ani na sekundu!",
    2: "Tempo bolo mimoriadne pomalé a postavy nemali žiadnu hĺbku. Nudil som sa už v polovici.",
    3: "Hoci vizuálne efekty boli ohromujúce, dej pôsobil predvídateľne a bez inšpirácie.",
    4: "Toto je filmové dielo, ktoré mi dojalo srdce. Každá scéna bola dokonalosť!",
    5: "Dialógy boli trápne a humor úplne zlyhal. Určite to nestojí za ten humbug.",
    6: "Bol to priemerný film – nie dobrý, ale ani úplná katastrofa. Niektoré časti ma bavili.",
    7: "Chemia medzi hlavnými postavami bola elektrizujúca a soundtrack fenomenálny!",
    8: "Film začal skvele, ale v druhej polovici sa úplne rozpadol. Veľké sklamanie.",
    9: "Vizualne ohromujúci film, ktorý dokonale spája akciu a emócie. Určite odporúčam!",
    10: "Premisa bola zaujímavá, ale realizácia bola slabá. Nedokázalo ma to zaujať."
}

reviews_text = "\n".join(f"{key}: {value}" for key, value in slovak_movie_reviews.items())

content = (
    "Rate the sentiment of each movie review on a scale of 0 to 1. "
    'Reply with a JSON object in the format {"1": 0.9, "2": 0.2, ...}. '
    "No explanation, just the JSON.\n\n"
    + reviews_text
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": content}],
    response_format={"type": "json_object"},
)

results = json.loads(response.choices[0].message.content)
for key, value in slovak_movie_reviews.items():
    print(key, results[str(key)], value)
```



Ollama: 

```python
import ollama

slovak_movie_reviews = {
    1: "Príbeh bol úplne pútavý a herecké výkony brilantné. Nemohol som sa odtrhnúť ani na sekundu!",
    2: "Tempo bolo mimoriadne pomalé a postavy nemali žiadnu hĺbku. Nudil som sa už v polovici.",
    3: "Hoci vizuálne efekty boli ohromujúce, dej pôsobil predvídateľne a bez inšpirácie.",
    4: "Toto je filmové dielo, ktoré mi dojalo srdce. Každá scéna bola dokonalosť!",
    5: "Dialógy boli trápne a humor úplne zlyhal. Určite to nestojí za ten humbug.",
    6: "Bol to priemerný film – nie dobrý, ale ani úplná katastrofa. Niektoré časti ma bavili.",
    7: "Chemia medzi hlavnými postavami bola elektrizujúca a soundtrack fenomenálny!",
    8: "Film začal skvele, ale v druhej polovici sa úplne rozpadol. Veľké sklamanie.",
    9: "Vizualne ohromujúci film, ktorý dokonale spája akciu a emócie. Určite odporúčam!",
    10: "Premisa bola zaujímavá, ale realizácia bola slabá. Nedokázalo ma to zaujať."
}

for key, value in slovak_movie_reviews.items():
    
    content = 'On the scale of 0 to 1, write the sentiment of the following movie review, use only a number:\n'
    content += value

    response = ollama.chat(
        model='granite4.1:3b',
        messages=[
            {
                'role': 'user',
                'content': content,
            }
        ],
        options={
            'temperature': 0.7,
            'top_p': 0.9,
        }
    )

    # Extract the text content from the Ollama response dictionary
    output = response['message']['content']
    print(key, value, output)
```

```python
from dataclasses import dataclass

@dataclass
class User:
    id: int
    first_name: str
    last_name: str
    email: str
    salary: int

user = User(1, 'John', 'Doe', 'john.doe@example.com', 50000)
print(user)

user2 = User(2, 'Jane', 'Smith', 'jane.smith@example.com', 60000)
print(user2)
```


```python

# calculat the number of vowels, consonants, punctuation, spaces and total
# characters in a given text.
text= """
There are three coins in a box. One of them is a two-headed coin, 
and the other two are normal coins. You pick a coin at random and flip it three
times. All three flips come up heads. What is the probability that you picked
the two-headed coin?
"""

# pick 10 random words from the list and add them to random_words list
# generate a comma-separated string of the random words and print it

# print 20 random words, withou duplicates, sorted alphabetically
words = ['sky', 'cloud', 'rain', 'sun', 'snow', 
         'wind', 'storm', 'thunder', 'lightning', 'fog', 
         'cup', 'table', 'chair', 'book', 'pen', 'phone',
         'computer', 'keyboard', 'mouse', 'monitor', 'printer', 
         'desk', 'window', 'door', 'wall', 'floor', 'ceiling', 'roof', 
         'garden', 'tree', 'flower', 'grass', 'bush', 'leaf', 
         'branch', 'root', 'fruit',
         'car', 'bus', 'train', 'plane', 'boat', 'bicycle', 'motorcycle', 
         'truck', 'subway', 'tram', 'taxi', 'ship', 'ferry',
         'dog', 'cat', 'bird', 'fish', 'hamster', 'rabbit', 'turtle', 
         'snake', 'lizard', 'frog', 'insect', 'spider', 'ant', 'bee', 
         'butterfly']
"""
```

```python
from collections import Counter
import string

text = """
There are three coins in a box. One of them is a two-headed coin, 
and the other two are normal coins. You pick a coin at random and flip it three
times. All three flips come up heads. What is the probability that you picked
the two-headed coin?
"""

vowels = set('AEIOUYaeiouy')

def categorize(char):
    if char in vowels:         return 'vowels'
    if char in string.punctuation: return 'punctuation'
    if char in string.whitespace:  return 'spaces'
    return 'consonants'

counts = Counter(categorize(c) for c in text)

print(f"Vowels:       {counts['vowels']}")
print(f"Consonants:   {counts['consonants']}")
print(f"Punctuation:  {counts['punctuation']}")
print(f"Spaces:       {counts['spaces']}")
print(f"Total:        {len(text)}")
```


```
# pick 10 random words from the list and add them to random_words list
# generate a comma-separated string of the random words and print it

# print 20 random words, withou duplicates, sorted alphabetically
words = ['sky', 'cloud', 'rain', 'sun', 'snow', 
         'wind', 'storm', 'thunder', 'lightning', 'fog', 
         'cup', 'table', 'chair', 'book', 'pen', 'phone',
         'computer', 'keyboard', 'mouse', 'monitor', 'printer', 
         'desk', 'window', 'door', 'wall', 'floor', 'ceiling', 'roof', 
         'garden', 'tree', 'flower', 'grass', 'bush', 'leaf', 
         'branch', 'root', 'fruit',
         'car', 'bus', 'train', 'plane', 'boat', 'bicycle', 'motorcycle', 
         'truck', 'subway', 'tram', 'taxi', 'ship', 'ferry',
         'dog', 'cat', 'bird', 'fish', 'hamster', 'rabbit', 'turtle', 
         'snake', 'lizard', 'frog', 'insect', 'spider', 'ant', 'bee', 
         'butterfly']



import random

begin_index = 0
end_index = len(words) - 1
random_words = []

for _ in range(10):
    random_index = random.randint(begin_index, end_index)
    random_words.append(words[random_index])

print(', '.join(random_words))
print(sorted(random_words))
```


```python
text= """
There are three coins in a box. One of them is a two-headed coin, 
and the other two are normal coins. You pick a coin at random and flip it three
times. All three flips come up heads. What is the probability that you picked
the two-headed coin?
"""

import string

vowels = 'AEIOUYaeiouy'
consonants = 'BCDFGHJKLMNPQRSTVWXZbcdfghjklmnpqrstvwxz'

number_of_vowels = 0
number_of_consonants = 0
number_of_punctuation = 0
number_of_spaces = 0
total_characters = 0

for char in text:

    total_characters += 1
    if char in string.vowels:
        number_of_vowels += 1
    elif char in string.punctuation:
        number_of_punctuation += 1
    elif char in string.whitespace:
        number_of_spaces += 1
    elif char in consonants:
        number_of_consonants += 1

print(f'Number of vowels: {number_of_vowels}')
print(f'Number of consonants: {number_of_consonants}')
print(f'Number of punctuation: {number_of_punctuation}')
print(f'Number of spaces: {number_of_spaces}')
print(f'Total characters: {total_characters}')
```


## Random vals

```python
from random import randint

# import random
# random.randint

random_vals = []

for i in range(100):
    random_vals.append(randint(-100, 100))

print(random_vals)
print(sum(random_vals))

negatives = []
positives = []

# for loop

for val in random_vals:

    if val > 0:
        positives.append(val)
    elif val < 0:
        negatives.append(val)
    else: 
        print('zero not included')

print(negatives)
print(positives)

# filter 

negs = list(filter(lambda e: e < 0, random_vals))
posi = list(filter(lambda e: e > 0, random_vals))

print(sum(negs))
print(sum(posi))
```


## Sum 

```python
# calculate sum, min, max
data = '1,2,3,4,5,6,7,8,9,10'
parts = data.split(',')

numbers = []

# riesenie pomocou for
suma = 0
for part in parts:
    num = int(part)
    suma += num
    numbers.append(num)

print(suma)
print(numbers)

# calculate sum, min, max
data = '1,2,3,4,5,6,7,8,9,10'

data2 = list(map(lambda e: int(e), data.split(',')))

print(sum(data2))
print(min(data2))
print(max(data2))
```


## Opakovanie

```python
# calculate sum values with while loop
vals = (1, 2, 3, 4, '5', 6, '7', 8, 9, 10)

# add 3 more users and calculate sum of salaries wit while loop
users = [{'id': 1, 'name': 'Alice', 'salary': 4500}, 
         {'id': 2, 'name': 'Bob', 'salary': 5500}, 
         {'id': 3, 'name': 'Charlie', 'salary': 3000},
         {'id': 4, 'name': 'Tom', 'salary': 2050]

# calcuate sum of even numbers in vals with filter
vals = (23,42,32, 56, 72, 91, 12, 15, 28, 49)

# convert to celsius with map
# formulas: C = (F - 32) * 5/9
fahrenheits = (32, 68, 100, 212, 451)

# calculate character frequency in text with dictionary
text = 'there are seven falcons in the sky and they are flying high'

# generate users with faker, id, first name, last name, email, salary into users.csv file

# read the csv file with csv module and display the data in a table format with prettytable
```


## Riesenia

```python
# calculate sum values with while loop

suma = 0
vals = (1, 2, 3, 4, '5', 6, '7', 8, 9, 10)

i = 0
n = len(vals)

while i < n:
    if type(vals[i]) == str:
        suma += int(vals[i]) 
    else:
        suma += vals[i]

    i += 1

print(suma)
print(sum(map(lambda e: int(e), vals)))


# add 3 more users and calculate sum of salaries with while loop

users = [{'id': 1, 'name': 'Alice', 'salary': 4500}, 
         {'id': 2, 'name': 'Bob', 'salary': 5500}, 
         {'id': 3, 'name': 'Charlie', 'salary': 3000},
         {'id': 4, 'name': 'Tom', 'salary': 2050}]

users.append({'id': 5, 'name': 'Lucia', 'salary': 1230})
users.append({'id': 6, 'name': 'Martin', 'salary': 2330})
users.append({'id': 7, 'name': 'Marcel', 'salary': 1390})

i = 0
n = len(users)
salaries_sum = 0 

while i < n:
    user = users[i]
    salary = user['salary']
    salaries_sum += salary

    i += 1

print(f'The sum of salaries is: {salaries_sum}')


# calcuate sum of even numbers in vals with filter
vals = (23,42,32, 56, 72, 91, 12, 15, 28, 49)
print(sum(filter(lambda e: e % 2 == 0, vals)))

# convert to celsius with map
# formulas: C = (F - 32) * 5/9
fahrenheits = (32, 68, 100, 212, 451)

celsius = list(map(lambda f: round((f - 32) * 5/9, 3), fahrenheits))
print(celsius)

# -------------------------------------------

# calculate letter frequency in text with dictionary
text = 'there are seven falcons in the sky and they are flying high'

freq = {}

for letter in text: 
    if letter == ' ':
        continue
    if letter not in freq:
        freq[letter] = 1
    else:
        freq[letter] += 1

print(freq)

# -------------------------------------------

import faker 

fake = faker.Faker()

filename = 'users.csv' 

with open(filename, 'w') as file:

    file.write("id,first_name,last_name,email,salary\n")
    for i in range(1, 1001):
        uid = i
        first_name  = fake.first_name()
        last_name = fake.last_name()
        email = fake.email()
        salary = fake.random_int(min=30000, max=100000)
        file.write(f"{uid},{first_name},{last_name},{email},{salary}\n")

# -------------------------------------------

import pandas as pd

df = pd.read_csv('users.csv')

print(df.head())
print(df.tail())
```



## Generate fake data

```python

from faker import Faker

fake = Faker()

filename = 'users.csv'

with open(filename, 'w') as file:
    file.write("uid,first_name,last_name,email,city,country\n")  # Write CSV header
    for i in range(1, 100_001):
        uid = i
        first_name = fake.first_name()
        last_name = fake.last_name()
        email = fake.email()
        city = fake.city()
        country = fake.country()

        csv_line = f"{uid},{first_name},{last_name},{email},{city},{country}\n"
        file.write(csv_line)


print(f"Generated {filename} with 100,000 user records.")
```


## Check word count

```python
import sys


# main.py filename firstletter

filename = sys.argv[1]
firstletter = sys.argv[2]

matched_words = []

try:
    with open(filename, 'r') as fd:

        for word in fd:

            if word.lower().startswith(firstletter.lower()):
                matched_words.append(word.strip())
except FileNotFoundError:
    print(f'file {filename} not found')

except Exception as e:
    print(f'an error occurred: {e}')


print(f'there are {len(matched_words)} words starting with {firstletter}')

print('the first 10 words are:')
print(matched_words[0:10])
```

## Check word frequency

```python
import sys


# main.py filename

filename = sys.argv[1]

freq_words = {}

try:
    with open(filename, 'r') as fd:

        for word in fd:
            
            firstletter = word[0]
            if firstletter in freq_words:
                freq_words[firstletter] += 1
            else:
                freq_words[firstletter] = 1

except FileNotFoundError:
    print(f'file {filename} not found')

except Exception as e:
    print(f'an error occurred: {e}')


for key, value in freq_words.items():
    print(f'{key}: {value}')
```


## filter/map

```python


# map/filter

def is_positive(e):

    return e > 0

def is_negative(e):
    
    return e < 0


vals = [3, 4, -2, -1, 5, 33, 0, -5]

positives = list(filter(is_positive, vals))
positives = list(filter(lambda e: e > 0, vals))
print(positives)

negatives = tuple(filter(is_negative, vals))
negatives = tuple(filter(lambda e: e < 0, vals))
print(negatives)


def is_even(e):
    
    return e % 2 == 0


vals = [3, 4, -2, -1, 5, 33, 0, -5]

# custom def function
evens = list(filter(is_even, vals))
print(evens)

# lambda
odds = list(filter(lambda e: e % 2 != 0, vals))
print(odds)


words = ["bad", "cloud", "dog", "war", "water", "cup", "ocean", "small"]

# words_c_w = list(filter(lambda word: word[0] == "c" or word[0] == "w", words))
words_c_w = list(filter(lambda word: word.startswith(("c", "w")), words))
print(words_c_w)


# def twice(e):

#     return e * 2

vals = [4, -3, 0, 1, -4, 0, 9, 3, 2, -3, 6]

vals_doubled = list(map(lambda e: 2*e, vals))
print(vals_doubled)
print(vals)


words = ['cup', "Water", "MOON", 'ALpha', 'smaLL']
words_small = list(map(lambda e: e.lower(), words))
print(words_small)
```


## Passwords

```python
"""
password_checker.py

Checks whether a user-supplied password meets strong-password criteria
and can generate a cryptographically strong password on request.
"""

import secrets
import string
import re


# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------

MIN_LENGTH = 12

SPECIAL_CHARS = "!@#$%^&*()-_=+[]{}|;:,.<>?"

RULES = [
    ("At least 12 characters",          lambda p: len(p) >= MIN_LENGTH),
    ("At least one uppercase letter",   lambda p: bool(re.search(r"[A-Z]", p))),
    ("At least one lowercase letter",   lambda p: bool(re.search(r"[a-z]", p))),
    ("At least one digit",              lambda p: bool(re.search(r"\d", p))),
    ("At least one special character",  lambda p: any(c in SPECIAL_CHARS for c in p)),
]


# ---------------------------------------------------------------------------
# Core functions
# ---------------------------------------------------------------------------

def check_password(password: str) -> tuple[bool, list[str]]:
    """
    Evaluate *password* against every rule in RULES.

    Returns
    -------
    passed : bool
        True when every rule is satisfied.
    failures : list[str]
        Human-readable descriptions of every rule that was NOT met.
    """
    failures = [desc for desc, test in RULES if not test(password)]
    return (len(failures) == 0), failures


def generate_password(length: int = 16) -> str:
    """
    Return a cryptographically strong random password that satisfies all
    rules.  Uses :func:`secrets.choice` so each character is drawn from
    the OS CSPRNG (e.g. /dev/urandom on Linux/macOS).

    The function guarantees at least one character from every required
    category, then fills the remainder with characters drawn from the full
    alphabet and finally shuffles the result so the mandatory characters
    are not always at predictable positions.
    """
    if length < MIN_LENGTH:
        length = MIN_LENGTH

    alphabet = string.ascii_letters + string.digits + SPECIAL_CHARS

    while True:
        # Seed with one character from each mandatory category …
        chars = [
            secrets.choice(string.ascii_uppercase),
            secrets.choice(string.ascii_lowercase),
            secrets.choice(string.digits),
            secrets.choice(SPECIAL_CHARS),
        ]
        # … then fill the rest from the full alphabet …
        chars += [secrets.choice(alphabet) for _ in range(length - len(chars))]

        # … shuffle so the mandatory chars are not always at index 0-3 …
        secrets.SystemRandom().shuffle(chars)

        password = "".join(chars)

        # Final sanity-check (should always pass, but belt-and-braces).
        passed, _ = check_password(password)
        if passed:
            return password


# ---------------------------------------------------------------------------
# Display helpers
# ---------------------------------------------------------------------------

RESET  = "\033[0m"
GREEN  = "\033[32m"
RED    = "\033[31m"
YELLOW = "\033[33m"
BOLD   = "\033[1m"


def print_result(password: str) -> bool:
    passed, failures = check_password(password)

    print()
    print(f"{BOLD}Password analysis{RESET}")
    print("-" * 40)

    for desc, test in RULES:
        ok = test(password)
        mark = f"{GREEN}✔{RESET}" if ok else f"{RED}✗{RESET}"
        print(f"  {mark}  {desc}")

    print("-" * 40)
    if passed:
        print(f"{GREEN}{BOLD}✔ Strong password — all rules satisfied.{RESET}")
    else:
        print(f"{RED}{BOLD}✗ Weak password — {len(failures)} rule(s) not met.{RESET}")
    print()
    return passed


# ---------------------------------------------------------------------------
# Entry point
# ---------------------------------------------------------------------------

def main() -> None:
    print(f"\n{BOLD}=== Password Strength Checker ==={RESET}")
    print("Rules:", ", ".join(f"({i+1}) {d}" for i, (d, _) in enumerate(RULES)))
    print()

    while True:
        print("Options:")
        print("  [1] Test a password")
        print("  [2] Generate a strong password")
        print("  [3] Quit")
        choice = input("\nChoice: ").strip()

        if choice == "1":
            import getpass
            pwd = getpass.getpass("Enter password to test (input hidden): ")
            if not pwd:
                print(f"{YELLOW}No password entered.{RESET}\n")
                continue
            passed = print_result(pwd)
            if not passed:
                suggest = input("Generate a strong password instead? [y/N]: ").strip().lower()
                if suggest == "y":
                    new_pwd = generate_password()
                    print(f"\n{GREEN}Generated password:{RESET} {BOLD}{new_pwd}{RESET}\n")

        elif choice == "2":
            try:
                raw = input("Desired length (default 16): ").strip()
                length = int(raw) if raw else 16
            except ValueError:
                print(f"{YELLOW}Invalid length; using 16.{RESET}")
                length = 16
            pwd = generate_password(length)
            print(f"\n{GREEN}Generated password:{RESET} {BOLD}{pwd}{RESET}")
            print_result(pwd)

        elif choice == "3":
            print("Bye!")
            break

        else:
            print(f"{YELLOW}Please enter 1, 2, or 3.{RESET}\n")


if __name__ == "__main__":
    main()
```


##

```
ValueError: Exceeds the limit (4300 digits) for integer string conversion; use sys.set_int_max_str_digits() to increase the limit
```

```python
try:
    f = 3

    for _ in range(100):
        f = f ** 2
        print(f)

except OverflowError as err:
    print('Overflowed after', f, err)
```

## Opakovanie 

`thermopylae.txt`

```
The Battle of Thermopylae was fought between an alliance of Greek city-states,
led by King Leonidas of Sparta, and the Persian Empire of Xerxes I over the
course of three days, during the second Persian invasion of Greece.
```

```python

# negatives & positives, calculate number, sum, min, max
# no for loops, only while loops
data = """
-1,0,4,-4,4,-1,0,4,-4,5,
-1,0,4,-7,5,-9,-1,0,4,-4,
-1,0,4,-5,3,-1,0,4,-4,5,
-1,0,4,-2,5,5,0,4,9,5
"""

negatives = []
positives = []

data2 = data.replace("\n", "")

parts = data2.split(",")

i = 0
n = len(parts)

while i < n:

    current_element = int(parts[i])

    if current_element > 0:
        positives.append(current_element)
    if current_element < 0:
        negatives.append(current_element)

    i += 1

print(positives, negatives)

print(len(positives))
print(min(positives))
print(max(positives))

print(len(negatives))
print(min(negatives))
print(max(negatives))
```

```python
# negatives & positives, calculate number, sum, min, max
# no for loops, only while loops
data = """
-1,0,4,-4,4,-1,0,4,-4,5,
-1,0,4,-7,5,-9,-1,0,4,-4,
-1,0,4,-5,3,-1,0,4,-4,5,
-1,0,4,-2,5,5,0,4,9,5
"""


# calculate the sum of negative values
vals = (1, 2, 3, 4, 5, -8, -9, -10, 4, 3, 
        -2, 1, 0, -1, -2, -3, -4, -5, -6, -7, -8)


# calculate the sum of uniq values
vals2 = (1, 1, 1, 2, 2, 1, 3, 4, 4, 4, 5, 5, 5, 5, 6, 7, 8, 9, 10)

# create a tuple of words that have length 3
words = ['sky', 'bye', 'hello', 'world', 'python', 'programming', 'blue', 
         'to', 'be', 'or', 'not', 'to', 'be', 'that', 'is', 'the', 'question']

# read the file and count the number of words in the file
file_name = 'thermopylae.txt'
```

## Riesenia

```python
# calculate the sum of negative values

negatives = []
vals = (1, 2, 3, 4, 5, -8, -9, -10, 4, 3, 
        -2, 1, 0, -1, -2, -3, -4, -5, -6, -7, -8)

for val in vals:
    if val < 0:
        negatives.append(val)

print(negatives)
print(sum(negatives))
print(sum(e for e in vals if e < 0))

# -----------------------------------

# calculate the sum of uniq values
uniques = []
vals2 = (1, 1, 1, 2, 2, 1, 3, 4, 4, 4, 5, 5, 5, 5, 6, 7, 8, 9, 10)

for val in vals2:
    if val in uniques:
        continue
    else:
        uniques.append(val)

print(sum(uniques))

uniques = set(vals2)
print(sum(uniques))

# -----------------------------------

words = ['sky', 'bye', 'hello', 'world', 'python', 'programming', 'blue', 
         'to', 'be', 'or', 'not', 'to', 'be', 'that', 'is', 'the', 'question']

words_3 = []

for word in words:
    if len(word) == 3:
        words_3.append(word)

print(words_3)
words_3_t = tuple(words_3)
print(words_3_t)


# ------------------------------------

# read the file and count the number of words in the file
file_name = 'thermopylae.txt'

words = []
with open(file_name, 'r') as fd:

    for line in fd:
        row_words = line.strip().split(' ')
        words.extend(row_words)

print(words)
words_cleaned = []

for word in words:
    if word.count('.') > 0:
        word = word.replace('.', '')
    if word.count(',') > 0:
        word = word.replace(',', '')
    words_cleaned.append(word)

print(words_cleaned)
```


## Task slices


```python
letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g']

first_three = ...
last_two = ...
every_second = ...

assert (first_three, last_two, every_second) == (['a', 'b', 'c'], ['f', 'g'], ['a', 'c', 'e', 'g'])
print('passed')
```


```python
data = '1,2,3,4,5'

mysum = sum(int(val) for val in data.split(','))

assert mysum == 15
print('passed')
```



data.csv

```
1,2,3,4,5,6,7,8,9,10
11,12,13,14,15,16,17,18,19,20
21,22,23,24,25,26,27,28,29,30
31,32,33,34,35,36,37,38,39,40
41,42,43,44,45,46,47,48,49,50
```

Using csv module 

## calculate sum

```python
import csv

file_name = 'data.csv'

# read -> string
# readlines -> list of rows
# for -> line by line

cleaned_data = []

with open(file_name, mode='r') as file:

    csv_reader = csv.reader(file)
    
    for row in csv_reader:
        for e in row:
            cleaned_data.append(int(e.strip()))

print(sum(cleaned_data))
```

Manual operation

```python

file_name = 'data.csv'

cleaned_values = []


# read -> string
# readlines -> list of rows
# for -> line by line

with open(file_name, mode='r') as file:

    for line in file:
        line_cleaned = line.strip()

        vals = line_cleaned.split(',')
        # print(vals)

        for val in vals:
            cleaned_values.append(int(val))


print(sum(cleaned_values))
```


## open function

```python
file_name = 'words.txt'

cleaned_words = []

with open(file_name, mode='r+') as file:
    
    lines = file.readlines()
    print(lines)

    for line in lines:
        cleaned_line = line.strip()
        cleaned_words.append(cleaned_line)

print(cleaned_words)
```

```python
file_name = 'words.txt'

cleaned_words = []

with open(file_name, mode='r+') as  file:

    for line in file:
        cleaned_words.append(line.rstrip())

print(cleaned_words)
```

## Functions

```python
def g():
    def f():
        print ("f() inner function")
    f()

g()

print(type(g))
print(g.__name__)
print(g.__doc__)
```


## While loop

```python

# print all vowels from the text using while loop
# y is a vowel
msg = 'there are three falcons in the sky'

vowels = 'AEIOUYaeiouy'
# vowels = ('A', 'E', 'I', 'O', 'U', 'Y', 'a', 'e', 'i', 'o', 'u', 'y')

string_len = len(msg)
i = 0 

unique_vowels = set()

while i < string_len:
    if msg[i] in vowels:
        print(msg[i], end=' ')
        unique_vowels.add(msg[i])

    i += 1

print()
print(unique_vowels)
```

## Opakovanie

```python
# calculate sum
data = "1,2,3,4,5,6,7,8,9,10"

# calculate sum
data = "1,2,3;4,5;6;7,8,9,10"

# print words starting with 's'
# print words with length == 4
words = ['apple', 'banana', 'small', 'cherry', 'date', 'elderberry', 'war', 
         'peace', 'love', 'happiness', 'sadness', 'joy', 'anger', 
         'fear', 'surprise', 'disgust', 'sorrow', 'sad','happy']

# prints words starting with a in case insensitive way
words = ['Apple', 'ALPINE', 'small', 'car', 'dog', 'cat', 
         'soup', 'salad', 'atom', 'soda', 'art']

# print users older than 30
users = [
    {'first_name': 'John', 'last_name': 'Doe', 'age': 30},
    {'first_name': 'Jane', 'last_name': 'Smith', 'age': 25},
    {'first_name': 'Alice', 'last_name': 'Johnson', 'age': 28},
    {'first_name': 'Bob', 'last_name': 'Brown', 'age': 35},
    {'first_name': 'Charlie', 'last_name': 'Davis', 'age': 42},
]

users = [
    {'first_name': 'John', 'last_name': 'Doe', 'age': 30},
    {'first_name': 'Jane', 'last_name': 'Smith', 'age': 25},
    {'first_name': 'Alice', 'last_name': 'Johnson', 'age': 28},
    {'first_name': 'Bob', 'last_name': 'Brown', 'age': 35},
    {'first_name': 'Charlie', 'last_name': 'Davis', 'age': 42},
]

for user in users:
    if user['age'] > 30:
        print(user)

    if user.get('age') > 30:
        print(user)
```

Riesenia

```python
# calculate sum
data = "1,2,3,4,5,6,7,8,9,10"

suma = 0
vals = data.split(",")

for val in vals:
    suma += int(val)

print(suma)


calculate sum

suma = 0

data = "1,2,3;4,5;6;7,8,9,10"
data2 = data.replace(';', ',')

vals = data2.split(',')
for val in vals:
    suma += int(val)


print(suma)

# print words starting with 's'
# print words with length == 4
words = ['apple', 'banana', 'small', 'cherry', 'date', 'elderberry', 'war', 
         'peace', 'love', 'happiness', 'sadness', 'joy', 'anger', 
         'fear', 'surprise', 'disgust', 'sorrow', 'sad','happy']

for word in words:
    if word.startswith('s'):
        print(word)

print('-------------------')

for word in words:
    if len(word) == 4:
        print(word)

# prints words starting with a in case insensitive way
words = ['Apple', 'ALPINE', 'small', 'car', 'dog', 'cat', 
         'soup', 'salad', 'atom', 'soda', 'art']

for word in words:
    if word[0] == 'a' or word[0] == 'A':
        print(word)
```


## Ollama

```
ollama pull granite4.1:3b
```

## startswith/endswith

```python
words = ['war', 'water', 'cup', 'boy', 'cloud', 'warm']

for word in words:
    if word.startswith('w'):
        print(word)

# print('war'.startswith('w'))
# print('war'.endswith('c'))

for word in words:
    if word.endswith('r'):
        print(word)
```

## Slovniky

```python

#!/usr/bin/python

# looping.py

domains = { "de": "Germany", "sk": "Slovakia", "hu": "Hungary",
    "us": "United States", "no": "Norway" }

for key in domains:
    print(key, domains[key])

print('--------------------------')

for val in domains.values():
    print(val)

print('--------------------------')


for k, v in domains.items():
    print(k, v)
```



## Opakovanie

```python

# calculate sum of values, using for loop
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# calculate sum of values
data2 = [1, 2, 3, '4', 5, '6', 7, 8, '9', 10]

# calculate sum 

data3 = (
    (1, 2, 3), 
    (4, 5, 6), 
    (7, 8, 9), 
    (10, 11, 12), 
    (13, 14, 5),
    (15, 16, 17), 
    (18, 19, 20), 
    (21, 22, 23), 
    (24, 25, 26), 
    (27, 28, 29), 
    (30, 31, 32), 
    (33, 34, 35), 
    (36, 37, 38), 
    (39, 40, 41), 
    (42, 43, 44), 
    (45, 46, 47), 
    (48, 49, 50), 
    (51, 52, 53), 
    (54, 55, 56), 
    (57, 58, 59)
    )

# create a list of negative an positive numbers from 
# the list
data4 = (3, -2, -5, 7, -1, 0, 6, 3, -4, 2)

# print messages in form John is 25 years old
people = [("John", 25), ("Jane", 30), ("Doe", 22)]

# create a list of 100 random integers between 1 and 100
# verify with len, calculate min, max, and average

```

## Riesenia

```python

# calculate sum of values, using for loop
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

print(sum(data))

suma = 0 

for num in data:
    suma += num

print(suma)

# calculate sum of values
data2 = [1, 2, 3, '4', 5, '6', 7, 8, '9', 10]

suma = 0
for num in data2:
    if type(num) == str:
        suma += int(num)
    else:
        suma += num

print(suma)

# calculate sum 
data3 = (
    (1, 2, 3), 
    (4, 5, 6), 
    (7, 8, 9), 
    (10, 11, 12), 
    (13, 14, 5),
    (15, 16, 17), 
    (18, 19, 20), 
    (21, 22, 23), 
    (24, 25, 26), 
    (27, 28, 29), 
    (30, 31, 32), 
    (33, 34, 35), 
    (36, 37, 38), 
    (39, 40, 41), 
    (42, 43, 44), 
    (45, 46, 47), 
    (48, 49, 50), 
    (51, 52, 53), 
    (54, 55, 56), 
    (57, 58, 59)
    )

suma = 0

for nested in data3:
    for e in nested:
        suma += e
    # suma += sum(nested)
    # print(nested)

print(suma)
print(len(data3))


data4 = (3, -2, -5, 7, -1, 0, 6, 3, -4, 2)

positive = []
negative = []

for e in data4:
    if e < 0:
        negative.append(e)
    elif e > 0:
        positive.append(e)

print(positive)
print(negative)

# print messages in form John is 25 years old
people = [("John", 25), ("Jane", 30), ("Doe", 22)]

for e in people:
    msg = f'{e[0]} is {e[1]} years old'
    print(msg)

print('-----------------------------')

for name, age in people:
    msg = f'{name} is {age} years old'
    print(msg)

import random

# create a list of 100 random integers between 1 and 100
# verify with len, calculate min, max, and average
random_numbers = []

for _ in range(100):
    r = random.randint(1, 100)
    random_numbers.append(r)


print(len(random_numbers))    
print(min(random_numbers))
print(max(random_numbers))
print(sum(random_numbers)/len(random_numbers))
```


## modifying lists

```python
actors = ["Jack Nicholson", "Antony Hopkins", "Adrien Brody"]

print(actors)

actors.remove("Jack Nicholson")
print(actors)

actors.append('Paul Johnson')
print(actors)
```


## uloha

vypis 11

```python
mix = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))
```


vypis blue a big

```python
words = ("sun", "moon", ("cat", "dog", ("red", "blue", ("fast", "slow", "big"))))
```


## Rich table

```python
from rich.console import Console
from rich.table import Table

# 1. Initialize the Console object
console = Console()

# 2. Define a dictionary of users
# Using IDs as keys and user details as values
users_data = {
    "USR001": {"name": "Alice Vance", "email": "alice@cyber.net", "role": "Lead Engineer"},
    "USR002": {"name": "Bob Burnquist", "email": "bob@skate.org", "role": "Contributor"},
    "USR003": {"name": "Charlie Day", "email": "charlie@paddys.pub", "role": "Maintenance"},
    "USR004": {"name": "Diana Prince", "email": "diana@themyscira.gov", "role": "Security"},
}

# 3. Create a Table instance
table = Table(title="System User Registry", show_header=True, header_style="bold magenta")

# 4. Define the columns
table.add_column("ID", style="dim", width=8)
table.add_column("Name", style="cyan")
table.add_column("Email", style="green")
table.add_column("Role", justify="right")

# 5. Iterate through the dictionary and add rows to the table
for user_id, info in users_data.items():
    table.add_row(
        user_id, 
        info["name"], 
        info["email"], 
        info["role"]
    )

# 6. Render the table to the console
console.print(table)
```


## rounding

```python

import math

val = math.sin(1)

print(f'{val:.2f}')
print(f'{val:.5f}')
print(f'{val:.9f}')

print(round(val))
print(round(val, 2))
print(round(val, 3))
print(round(val, 4))
```


## fstrings

```python
name = input("Enter your name: ")
age = input("Enter your age: ")

msg = 'Hello, ' + name + ', you are ' + str(age) + ' years old.'
print(msg)

msg = f'Hello {name}! You are {age} years old.'
print(msg)
```

## adding script

```python

import sys

print(sys.argv)

suma = 0

for arg in sys.argv[1:]:
    suma += int(arg)

print("the sum of script integer arguments is:", suma)
```


## File attributes

`python file_attribures.py words.txt`

```python
#!/usr/bin/env python3
"""
file_attributes.py – Read and display detailed attributes of a file or
directory. Usage: python file_attributes.py <path>
"""

import os
import sys
import stat
import time
import hashlib
import platform
from pathlib import Path


def format_size(size_bytes: int) -> str:
    """Convert bytes to a human-readable string."""
    for unit in ("B", "KB", "MB", "GB", "TB"):
        if size_bytes < 1024:
            return f"{size_bytes:.2f} {unit}"
        size_bytes /= 1024
    return f"{size_bytes:.2f} PB"


def format_time(ts: float) -> str:
    """Convert a Unix timestamp to a readable local datetime string."""
    return time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(ts))


def get_permissions(mode: int) -> str:
    """Return a Unix-style permission string, e.g. -rwxr-xr-x."""
    return stat.filemode(mode)


def get_checksum(path: Path, algorithm: str = "sha256") -> str:
    """Compute a checksum of the file content."""
    h = hashlib.new(algorithm)
    try:
        with open(path, "rb") as f:
            for chunk in iter(lambda: f.read(65536), b""):
                h.update(chunk)
        return h.hexdigest()
    except (OSError, PermissionError) as e:
        return f"<unavailable: {e}>"


def read_attributes(path_str: str) -> None:
    path = Path(path_str).resolve()

    if not path.exists():
        print(f"Error: '{path}' does not exist.")
        sys.exit(1)

    s = path.stat()
    mode = s.st_mode

    print("=" * 60)
    print(f"  FILE ATTRIBUTES: {path.name}")
    print("=" * 60)

    # --- Basic info ---
    print("\n[General]")
    print(f"  Full path    : {path}")
    print(f"  Name         : {path.name}")
    print(f"  Stem         : {path.stem}")
    print(f"  Suffix/Ext   : {path.suffix or '(none)'}")
    print(f"  Parent dir   : {path.parent}")

    # --- Type ---
    print("\n[Type]")
    if path.is_symlink():
        print(f"  Type         : Symbolic link → {os.readlink(path)}")
    elif path.is_dir():
        print("  Type         : Directory")
    elif path.is_file():
        print("  Type         : Regular file")
    else:
        print("  Type         : Special / other")

    # --- Size ---
    print("\n[Size]")
    if path.is_file():
        print(f"  Size         : {format_size(s.st_size)}  ({s.st_size:,} bytes)")
    else:
        print("  Size         : N/A (not a regular file)")

    # --- Timestamps ---
    print("\n[Timestamps]")
    print(f"  Modified     : {format_time(s.st_mtime)}")
    print(f"  Accessed     : {format_time(s.st_atime)}")
    print(f"  Metadata chg : {format_time(s.st_ctime)}")

    # macOS has birth time via st_birthtime
    if hasattr(s, "st_birthtime"):
        print(f"  Created      : {format_time(s.st_birthtime)}")

    # --- Permissions ---
    print("\n[Permissions]")
    print(f"  Mode (octal) : {oct(stat.S_IMODE(mode))}")
    print(f"  Mode (string): {get_permissions(mode)}")
    print(f"  Readable     : {os.access(path, os.R_OK)}")
    print(f"  Writable     : {os.access(path, os.W_OK)}")
    print(f"  Executable   : {os.access(path, os.X_OK)}")

    # --- Ownership (Unix only) ---
    if platform.system() != "Windows":
        import pwd, grp
        try:
            owner = pwd.getpwuid(s.st_uid).pw_name
        except KeyError:
            owner = str(s.st_uid)
        try:
            group = grp.getgrgid(s.st_gid).gr_name
        except KeyError:
            group = str(s.st_gid)
        print(f"  Owner        : {owner} (uid={s.st_uid})")
        print(f"  Group        : {group} (gid={s.st_gid})")

    # --- Filesystem info ---
    print("\n[Filesystem]")
    print(f"  Inode        : {s.st_ino}")
    print(f"  Device       : {s.st_dev}")
    print(f"  Hard links   : {s.st_nlink}")

    # --- Checksum (files only) ---
    if path.is_file():
        print("\n[Checksum]")
        print(f"  MD5          : {get_checksum(path, 'md5')}")
        print(f"  SHA-256      : {get_checksum(path, 'sha256')}")

    print("\n" + "=" * 60)


if __name__ == "__main__":
    if len(sys.argv) < 2:
        # Default to the script itself if no argument is given
        target = __file__
        print(f"No path provided. Using script itself as demo: {target}\n")
    else:
        target = sys.argv[1]

    read_attributes(target)
```


mix = (1, 2, 3, (4, 5, 6, (7, 8, 9, (10, 11, 12))))

## Lambdas

```python
nums = [1, 2, 3, 4, 5, 6]

print(min(nums))
print(max(nums))


# def get_price(c):
#     return c.price    

from dataclasses import dataclass

@dataclass(frozen=True)
class Car:
    name: str
    price: int
    production_year: int

cars = [
    Car("Audi", 52642, 2018), Car("Mercedes", 57127, 2019), Car("Skoda", 9000, 2015),
    Car("Volvo", 29000, 2017), Car("Bentley", 350000, 2020), Car("Citroen", 21000, 2016),
    Car("Hummer", 41400, 2014), Car("Volkswagen", 21601, 2013)
]

n = min(cars, key=lambda c: c.production_year)
print(n)

n = max(cars, key=lambda c: c.production_year)
print(n)
```

sorting

```python

# cut name into first_name and last_name
users = [
  {'first_name': 'John', 'last_name': 'Doe', 'date_of_birth': 1987},
  {'first_name': 'Jane', 'last_name': 'Doe', 'date_of_birth': 1996},
  {'first_name': 'Robert', 'last_name': 'Brown', 'date_of_birth': 1977},
  {'first_name': 'Lucia', 'last_name': 'Smith', 'date_of_birth': 2002},
  {'first_name': 'Patrick', 'last_name': 'Dempsey', 'date_of_birth': 1994}
]

users.sort(reverse=False, key=lambda user: user['last_name'])

for user in users:
    print(user)
```

## Sum of CSV data


```python
data = '1,2,3,4,5,6,7,8,9,10'

# parts = data.split(',')
# print(parts)

# nums = [int(part) for part in parts]

# print(sum(nums))

print(sum(int(e) for e in data.split(',')))
```



## Fetch web page


```python
import requests

def fetch_homepage():
    """
    Fetches the homepage of https://something.com
    """
    url = "https://something.com"
    
    try:
        response = requests.get(url)
        response.raise_for_status()  # Raises an HTTPError for bad responses (4xx or 5xx)
        
        print(f"Status Code: {response.status_code}")
        print(f"Response Headers: {dict(response.headers)}")
        print("\nPage Content:")
        print(response.text)
        
        return response.text
        
    except requests.exceptions.RequestException as e:
        print(f"An error occurred while fetching the page: {e}")
        return None

if __name__ == "__main__":
    fetch_homepage()
```


## Bar chart

```python
import matplotlib.pyplot as plt

# Simple dataset
categories = ['Apple', 'Banana', 'Cherry', 'Date']
values = [10, 15, 7, 12]

# Create bar chart
plt.bar(categories, values)

# Add labels and title
plt.xlabel('Fruits')
plt.ylabel('Quantity')
plt.title('Fruit Quantities')

# Save the chart as PNG
plt.savefig('bar_chart.png')

print("Bar chart saved as bar_chart.png")
```


## OPenRouter test file

```python
from openai import OpenAI
import os


client = OpenAI(
  base_url="https://openrouter.ai/api/v1",
  api_key=os.getenv("OPENROUTER_API_KEY"),
)

# First API call with reasoning
response = client.chat.completions.create(
  model="x-ai/grok-4.1-fast:free",
  messages=[
          {
            "role": "user",
            "content": "How many r's are in the word 'strawberry'?"
          }
        ],
  extra_body={"reasoning": {"enabled": True}}
)

# Extract the assistant message with reasoning_details
response = response.choices[0].message

# Preserve the assistant message with reasoning_details
messages = [
  {"role": "user", "content": "How many r's are in the word 'strawberry'?"},
  {
    "role": "assistant",
    "content": response.content,
    "reasoning_details": response.reasoning_details  # Pass back unmodified
  },
  {"role": "user", "content": "Are you sure? Think carefully."}
]

# Second API call - model continues reasoning from where it left off
response2 = client.chat.completions.create(
  model="x-ai/grok-4.1-fast:free",
  messages=messages,
  extra_body={"reasoning": {"enabled": True}}
)

print("Final response:", response2.choices[0].message.content)
```

## Calculate total sales

```python
import re

text = """
Name      | price  | stock |
Product A |      3 | 2312  |
Product B |     12 | 120   |
Procuct C |     21 | 3450  |
Product D |     11 | 12300 |
"""


pattern = re.compile(r'\d+')

found = re.findall(pattern, text)
print(found)
```

```python
import funcy
import re

text = """
Name      | price  | stock |
Product A |      3 | 2312  |
Product B |     12 | 120   |
Procuct C |     21 | 3450  |
Product D |     11 | 12300 |
"""


pattern = re.compile(r'\d+')

found = re.findall(pattern, text)

vals = [int(val) for val in found]
print(vals)

# Using funcy to pair values
pairs = list(funcy.partition(2, vals))

total = 0
for price, stock in pairs:
    total += price * stock
print(f'Total value of products: {total}')

# n = len(vals) // 2
# products = [vals[i:i + 2] for i in range(0, len(vals), 2)]

# prices = [product[0] for product in products]
# print(prices)
# stocks = [product[1] for product in products]
# print(stocks)

# products = [{'price': price, 'stock': stock} for price, stock in zip(prices, stocks)]
# for i, product in enumerate(products):
#     product['name'] = f'Product {chr(65 + i)}'

# print(products)
```


## Calculate sum

```python
import re

text = """
Product A -> 2312 |
Product B -> 120 |
Procuct C -> 3450 |
Product D -> 12300 |
"""

pattern = re.compile(r'[0-9]+')

found = re.findall(pattern, text)

if found:
    print(f'There are {len(found)} numbers')
    print(found)
```



## Opakovanie

```python
# generate a list of 1000 users with id, first_name, last_name, salary 
# with faker

# read into users of dictionaries list
# extract salaries into salaries list 
# calculate min/max/sum/len/mean/median

# using AI model transform the CSV into SQLite SQL and 
# create a database table

# using Python, read the users from the table into a list 
# and print first 20 and last 20 users.
```




## Opakovanie

`users.csv`

```
Roger,Roe,gardener
Peter,Smith,plumber
Paul,Johnson,teacher
Mary,Johnson,teacher
Carol,Smith,doctor
John,Doe,engineer
Richard,Smith,doctor
Susan,Johnson,teacher
Alex,Johnson,engineer
Roman,Walker,programmer
Alice,Wen,artist
```


```python

# generate a list of 500 random salaries from 850 - 1550 with step 50
# calculate sum, min, max, mean, avg of the salaries

# transform to lowercase using list comprehension
words = ["skY", "NEW", "Output", "blue", "SMart", 'oceaN']

# filter even vals using list comprehension
vals = [3, 4, 2, 1, 9, 11, 10, 8, 7, 6, 3]

# using a list comprehension, generate a list of random values
# between 1 .. 100. 

# calculate sum using list comprehension
data = "1;2;3;4;5;6,7;8;9;10"

# filter out words with length 3 and ending in 't'
words2 = ["sky", "war", "put", "out", "ocean", 'os', 'season', 'arch']


# calculate sum
data = """
1,2,3,4,5
6,7,8,9,10
"""


# read the users.csv file and generate a list of dataclass objects
# filter all teachers from the list


# generate a CSV file with faker, with 1250 rows, with these 
# columns: id, first_name, last_name, email, salary
```




`words.txt`


```
sky
blue
dog
spy
Spy
corridor
prime
PRIME
SNOW
cold
warm
RISK
war
WAR
cup
CUP
```



## Opakovanie

```python
# generate a list of cubes
vals = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# filter all numbers
data = ['test', 3.0, 5, True, (1, 2), 3.14, None, {'us': 'United States'}, 
        [1, 2, 3], 'hello', 42]

# clean the words, remove leading and trailing spaces, and filter out empty strings
words = [' blue', '\nred', '',  'green', '\t\tyellow', 'purple\n', 
         'sky', 'pawn', 'rock\n', '  ', 'paper', '\t\tscissors']

# using list comprehension, generate a list of random numbers 
# from 1, 100 
# print first 10 and last 10 numbers

# calculate the sum of all numbers in the list
data2 = '1,2,3,4,5,6,7,8,9,10'

# filter users youger than 30 years old
# filter users with last name starting with 'W'
from collections import namedtuple

User = namedtuple('User', ['first_name', 'last_name', 'age', 'email'])

users = [
    User('John', 'Doe', 34, 'john.doe@example.com'),
    User('Jane', 'Smith', 28, 'jane.smith@example.com'),
    User('Alice', 'Johnson', 45, 'alice.johnson@example.com'),
    User('Bob', 'Brown', 50, 'bob.brown@example.com'),
    User('Charlie', 'Davis', 22, 'charlie.davis@example.com'),
    User('Emily', 'Wilson', 30, 'emily.wilson@example.com'),
    User('Frank', 'White', 27, 'frank.white@example.com'),
    User('Grace', 'Hall', 38, 'grace.hall@example.com'),
    User('Henry', 'Lewis', 29, 'henry.lewis@example.com'),
    User('Ivy', 'Young', 40, 'ivy.young@example.com'),
    User('Jack', 'Martin', 33, 'jack.martin@example.com'),
    User('Karen', 'King', 26, 'karen.king@example.com'),
    User('Leo', 'Scott', 35, 'leo.scott@example.com'),
    User('Mia', 'Turner', 24, 'mia.turner@example.com'),
    User('Nathan', 'Adams', 37, 'nathan.adams@example.com'),
    User('Olivia', 'Baker', 31, 'olivia.baker@example.com'),
    User('Paul', 'Carter', 42, 'paul.carter@example.com'),
    User('Quinn', 'Flores', 23, 'quinn.flores@example.com'),
    User('Ryan', 'Hill', 48, 'ryan.hill@example.com'),
    User('Sophia', 'Reed', 29, 'sophia.reed@example.com')
]
```



















## Opakovanie

`words.txt`

```
sky
blue
dog
spy
corridor
prime
snow
cold
warm
risk
war
```


```python
# print message using fstring
first_name = 'Roger'
last_name = 'Roe'
occupation = 'gardener'

# create new tuple with elements doubled
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

# compute the sum of these values
data = '1,2,3,4,5,6,7,8,9,10'

# filter words starting with 'w'
words = ['sky', 'word', 'worm', 'car', 'type', 
         'car', 'water', 'world']


# create a list of 100 random values
rvals = []

# read words.txt file and print all that 
# start either with 'w' or 'c'
```

## riesenia

```python
# print message using fstring
first_name = 'Roger'
last_name = 'Roe'
occupation = 'gardener'

print(f'{first_name} {last_name} is a {occupation}.')


# create new tuple with elements doubled
vals = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

vals_doubled = []

for val in vals:
    vals_doubled.append(val * 2)

vals_doubled_tuple = tuple(vals_doubled)
print(vals_doubled_tuple)

vals2 = tuple(map(lambda x: x * 2, vals))
print(vals2)

# compute the sum of these values
data = "1,2,3,4,5,6,7,8,9,10"

vals = []

fields = data.split(",")
print(fields)

for e in fields:
    vals.append(int(e))

print(vals)
print(sum(vals))

# print(sum(map(lambda e: int(e), fields)))
print(sum(map(int, fields)))


# filter words starting with 'w'
words = ["sky", "word", "worm", "car", "type", "car", "water", "world"]

words_w = list(filter(lambda word: word[0] == 'w', words))
print(words_w)

words_w = list(filter(lambda word: word.startswith('w'), words))
print(words_w)


words_w_c = list(filter(lambda word: word[0] == 'w' or word[0] == 'c', words))
print(words_w_c)

words_w_c = list(filter(lambda word: word[0] in ('w', 'c'), words))
print(words_w_c)

words_w_c = list(filter(lambda word: word.startswith(('w', 'c')), words))
print(words_w_c)

import random

# create a list of 100 random values, in ranage 1 - 100
rvals = []

for i in range(100):
    rvals.append(random.randint(1, 100))

print(rvals)

file_name = 'words.txt'

with open(file_name, 'r') as fd:
    
    lines = fd.readlines()
    print(lines)
    print(type(lines))

    for line in lines:
        print(line.strip())


    cleaned_lines = list(map(lambda line: line.strip(), lines))
    print(cleaned_lines)

    words_w_c = list(filter(lambda word: word.startswith(('w', 'c')), cleaned_lines))
    print(words_w_c)
```





## Funcy

```python
import funcy

# Sample list of values
vals = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Split into even and odd numbers
evens, odds = funcy.split(lambda x: x % 2 == 0, vals)

print(list(evens))
print(list(odds))
```




```sql
-- Create the 'people' table
CREATE TABLE IF NOT EXISTS people (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    first_name TEXT,
    last_name TEXT,
    occupation TEXT
);

-- Insert data into the table
INSERT INTO people (first_name, last_name, occupation) VALUES 
    ('John', 'Doe', 'gardener'),
    ('Roger', 'Doe', 'driver'),
    ('Adam', 'Novak', 'teacher'),
    ('Paul', 'Novak', 'programmer'),
    ('Roman', 'Meszaros', 'programmer'),
    ('Tomas', 'Bruzik', 'driver'),
    ('Lucia', 'Smith', 'teacher'),
    ('Jane', 'Smith', 'teacher');
```






## Functional programming

```python
# def twice(e):
#     return e * 2


vals = [1, 2, 3, 4, 5]

# vals_2 = list(map(twice, vals))
vals_2 = list(map(lambda e: e * 2, vals))

print(vals)
print(vals_2)

vals_3 = [val * 2 for val in vals]
print(vals_3)
```

```python
words = ['hello', 'one', 'world', 'python', 'rocks', 'sky', 'cupcake']

words_3c = list(filter(lambda e: len(e) == 3, words))
print(words_3c)
words_3c = [word for word in words if len(word) == 3]
print(words_3c)
```

procedural style:

```python
words_3c = []

for word in words:
    if len(word) == 3:
        words_3c.append(word)

print(words_3c)
```




```
id,first_name,last_name,occupation,salary
1,Ashley,Curtis,International aid/development worker,6300
2,Christine,Bowman,Immunologist,4200
3,Juan,Howe,Holiday representative,3700
4,Craig,Jordan,Television floor manager,3200
5,Roy,Allen,Engineering geologist,6700
6,Shelly,Rodriguez,Art gallery manager,1100
7,Latoya,Cameron,Geographical information systems officer,6300
8,Renee,Thompson,"Designer, blown glass/stained glass",6800
9,Steven,Mcmillan,Pathologist,6200
10,Jasmine,Holland,"Teacher, adult education",2200
11,Tracy,Wagner,"Solicitor, Scotland",7800
12,Bonnie,Harvey,Systems developer,2600
13,Michael,Roberts,Hydrogeologist,3400
14,Susan,Vaughn,Data processing manager,3300
15,Jessica,Miller,"Designer, exhibition/display",1200
16,Ryan,Jimenez,Chartered accountant,7300
17,Alex,Martinez,"Nurse, children's",4300
18,John,Simmons,"Scientist, audiological",7200
19,Samuel,Francis,Oncologist,1600
20,Eric,Hicks,Podiatrist,3300
21,Billy,Santos,Medical laboratory scientific officer,2800
22,Grant,Johnson,Occupational therapist,4100
23,Stephen,Jimenez,Adult nurse,900
24,Ashley,Garcia,Materials engineer,7700
25,Emily,Brown,"Scientist, research (maths)",6700
26,Catherine,Lopez,Theatre stage manager,1300
27,Jacob,Weeks,"Lecturer, further education",3400
28,Jaime,Smith,Writer,5500
29,Ryan,Hughes,Print production planner,2700
30,Nicole,Graham,Barista,6000
31,Daniel,Galvan,Personal assistant,7500
32,Sarah,Hayes,Advertising account executive,5700
33,Matthew,Hawkins,"Designer, fashion/clothing",2400
34,Bruce,Stewart,Freight forwarder,4700
35,Michele,English,Secretary/administrator,2200
36,Daniel,Martin,Games developer,3600
37,Ashley,Smith,Theme park manager,7200
38,Chris,Gonzalez,Product manager,6600
39,Kristen,Miller,Marine scientist,6800
40,Cindy,Silva,General practice doctor,4300
41,Melissa,Stone,Research scientist (physical sciences),4200
42,Jean,Wilson,Child psychotherapist,7300
43,Marcus,Carlson,Transport planner,6300
44,Scott,Gordon,"Engineer, automotive",3300
45,Susan,Wells,Lobbyist,2800
46,Victoria,French,Operational researcher,7100
47,Joseph,Henry,Farm manager,6500
48,Patrick,Collins,Nature conservation officer,5200
49,Joann,Ross,Research scientist (maths),7200
50,Bob,Romero,Operational researcher,7800
51,Wayne,Marks,Nature conservation officer,4500
52,Lori,Thompson,Environmental consultant,4200
53,Duane,Barber,Veterinary surgeon,4500
54,Emily,Lutz,Field seismologist,4600
55,Theresa,Cook,Psychiatric nurse,2800
56,Danielle,Ramos,Community education officer,4300
57,Kendra,Vazquez,"Merchandiser, retail",4800
58,Christopher,Gordon,"Engineer, broadcasting (operations)",4200
59,Gabriel,Nguyen,Theme park manager,5900
60,Chad,Thompson,"Solicitor, Scotland",3800
61,Kevin,Ramirez,Aeronautical engineer,6300
62,Chad,Bell,"Surveyor, rural practice",3200
63,Tina,Hull,Licensed conveyancer,5500
64,Kristin,Brown,Primary school teacher,1700
65,Stacy,Peterson,"Therapist, speech and language",4900
66,Cheryl,Wu,Homeopath,1400
67,Ernest,Howard,Agricultural consultant,3700
68,Teresa,Andersen,Architectural technologist,6900
69,Amber,Guzman,Haematologist,5100
70,Michelle,Porter,"Therapist, music",3900
71,Douglas,Wood,"Embryologist, clinical",1000
72,Emily,Salazar,Higher education lecturer,6600
73,Daniel,Roberts,Aeronautical engineer,5700
74,Chad,Powell,Phytotherapist,4500
75,Calvin,Roach,"Editor, commissioning",5200
76,Daniel,Rodriguez,Network engineer,2100
77,David,Bradford,Transport planner,4500
78,Stanley,Weber,Rural practice surveyor,5800
79,Whitney,Macias,Landscape architect,4800
80,Deborah,Berry,Theme park manager,5700
81,Debra,Buchanan,Lawyer,6300
82,Eric,Willis,"Psychologist, forensic",5000
83,Mark,Cox,Ecologist,6700
84,Justin,Jones,Television floor manager,1300
85,Christopher,Flores,Financial trader,3200
86,Sarah,Ward,"Accountant, chartered management",3300
87,Jared,Norris,Press sub,5300
88,Blake,Henry,"Programmer, systems",1200
89,Michael,Watkins,Hydrogeologist,4900
90,Charles,Warren,Purchasing manager,1600
91,Madison,Clark,Museum/gallery conservator,2000
92,Lisa,Mullins,Broadcast journalist,5000
93,Erik,Curry,Broadcast journalist,2500
94,Katherine,Cooper,Immunologist,3600
95,Kelly,Gonzalez,Ship broker,5400
96,Kristin,Friedman,Site engineer,4000
97,Dustin,Huynh,Pension scheme manager,2100
98,Jon,Perez,Insurance account manager,3800
99,Anthony,Duncan,Geographical information systems officer,7500
100,John,Andrews,"Clinical scientist, histocompatibility and immunogenetics",3700
```




```sql
CREATE TABLE users(id INTEGER PRIMARY KEY, first_name TEXT, last_name TEXT, occupation TEXT, salary INT);
```



## SQL INJECTION

```python
import sqlite3

name = 'Bratislava'
population = 432000

con = sqlite3.connect('test.db')

with con:

    cur = con.cursor()    

    # DO NOT DO THIS, IT IS DANGEROUS, SQL INJECTION
    # print(f"UPDATE cities SET population={population} WHERE name='{name}'")
    # cur.execute(f"UPDATE cities SET population={population} WHERE name='{name}'")
    # cur.execute("UPDATE cities SET population=" + str(population) + " WHERE name= " + name)

    # parameterized query
    cur.execute("UPDATE cities SET population=? WHERE name=?", (population, name))           
    print("Number of rows updated: {}".format(cur.rowcount))
```



## Opakovanie

`users_20.csv`

```
id,first_name,last_name,occupation,salary
1,Ashley,Curtis,International aid/development worker,6300
2,Christine,Bowman,Immunologist,4200
3,Juan,Howe,Holiday representative,3700
4,Craig,Jordan,Television floor manager,3200
5,Roy,Allen,Engineering geologist,6700
6,Shelly,Rodriguez,Art gallery manager,1100
7,Latoya,Cameron,Geographical information systems officer,6300
8,Renee,Thompson,"Designer, blown glass/stained glass",6800
9,Steven,Mcmillan,Pathologist,6200
10,Jasmine,Holland,"Teacher, adult education",2200
11,Tracy,Wagner,"Solicitor, Scotland",7800
12,Bonnie,Harvey,Systems developer,2600
13,Michael,Roberts,Hydrogeologist,3400
14,Susan,Vaughn,Data processing manager,3300
15,Jessica,Miller,"Designer, exhibition/display",1200
16,Ryan,Jimenez,Chartered accountant,7300
17,Alex,Martinez,"Nurse, children's",4300
18,John,Simmons,"Scientist, audiological",7200
19,Samuel,Francis,Oncologist,1600
20,Eric,Hicks,Podiatrist,3300
```


```python
# get status code of https://example.com

import requests
url = "https://example.com"
...

# ==========================================================

# get home page of https://something.com 
# and save it to home.html
import requests
url = "https://something.com"
...

# ==========================================================

prices = [1.5, 2.0, 3.75, 4.25]

total_with_tax = ...  # Add 10% tax to sum of prices

assert total_with_tax == 13.75
print('passed')

# ==========================================================

items = {'apple': 2, 'banana': 3, 'orange': 1}

total_items = ...

assert total_items == 6
print('passed')

# ==========================================================

# read users_20.csv and print the first 5 rows the followng way
# Ashley Curtis is International aid/development worker with salary 6300
import csv

file_name = 'users_20.csv'

with open(file_name, 'r') as fd:
    reader = csv.reader(fd)
    ...

# ==========================================================


# print first 5 and last 5 todos from https://jsonplaceholder.typicode.com/todos
import requests

url = "https://jsonplaceholder.typicode.com/todos"
```




## Riesenia

```python
import requests
url = "https://example.com"

resp = requests.get(url)
status_code = resp.status_code
print(status_code)


# get home page of https://something.com 
# and save it to home.html
import requests
url = "https://something.com"

resp = requests.get(url)
file_name = 'home.html'

content = resp.text

with open(file_name, 'w') as fd:
    fd.write(content)

prices = [1.5, 2.0, 3.75, 4.25]


total_with_tax = sum(prices) * 1.1

assert total_with_tax == 12.65
print('passed')



items = {'apple': 2, 'banana': 3, 'orange': 1}

total_items = sum(items.values())

assert total_items == 6
print('passed')



# read users_20.csv and print the first 5 rows the followng way
# Ashley Curtis is International aid/development worker with salary 6300
import csv

file_name = 'users_20.csv'

users = []
with open(file_name, 'r') as fd:
    reader = csv.reader(fd)
    
    next(reader)  # skip header

    for row in reader:
        users.append(row)

for users in users[:5]:

    first_name = users[1]
    last_name = users[2]
    job = users[3]
    salary = users[4]
    print(f"{first_name} {last_name} is {job} with salary {salary}")


# read users_20.csv and print the first 5 rows the followng way
# Ashley Curtis is International aid/development worker with salary 6300
import csv

file_name = 'users_20.csv'

users = []
with open(file_name, 'r') as fd:
    reader = csv.DictReader(fd)
    
    for row in reader:
        users.append(row)

for users in users[:5]:

    first_name = users['first_name']
    last_name = users['last_name']
    job = users['occupation']
    salary = users['salary']
    print(f"{first_name} {last_name} is {job} with salary {salary}")




# print first 5 and last 5 todos from https://jsonplaceholder.typicode.com/todos
import requests

url = "https://jsonplaceholder.typicode.com/todos"

response = requests.get(url)
todos = response.json()

print("First 5 todos:")
print(todos[:5])

print("\nLast 5 todos:")
print(todos[-5:])


```















## CSV to JSON

```python
import csv
import json

# Define input and output file names
csv_filename = "test_users.csv"
json_filename = "test_users.json"

# Read CSV and convert to JSON
data = []
with open(csv_filename, newline='', encoding='utf-8') as csvfile:
    reader = csv.DictReader(csvfile)
    for row in reader:
        # Convert salary from string to integer
        row["salary"] = int(row["salary"])
        data.append(row)

# Write JSON data to file
with open(json_filename, "w", encoding="utf-8") as jsonfile:
    json.dump(data, jsonfile, indent=4)

print(f"CSV data successfully written to {json_filename}")
```




## process CSV data

```python
import csv
import statistics

file_name = 'test_users.csv'

salaries = []

with open(file_name, 'r') as f:

    reader = csv.DictReader(f)
    
    salaries = [int(row['salary']) for row in reader]

    print(f"Total number of salaries: {len(salaries)}")
    print(f"Minimum salary: {min(salaries)}")
    print(f"Maximum salary: {max(salaries)}")
    print(f"Average salary: {sum(salaries) / len(salaries)}")
    print(f"Median salary: {statistics.median(salaries)}")
```


## generate test CSV data

```python
from faker import Faker
import csv

faker = Faker()

with open('test_users.csv', 'w', newline='') as f:

    fieldnames = ['id', 'first_name', 'last_name', 'occupation', 'salary']
    writer = csv.DictWriter(f, fieldnames=fieldnames)

    writer.writeheader()

    for i in range(1, 100_000):

        _id = i
        fname = faker.first_name()
        lname = faker.last_name()
        occupation = faker.job()
        salary = faker.random_int(min=800, max=8000, step=100)

        writer.writerow({'id': _id, 'first_name': fname, 
            'last_name': lname, 'occupation': occupation, 'salary': salary})
```




## Transform JSON into CSV

```python
import requests
import csv

url = 'https://webcode.me/users.json'

resp = requests.get(url)

if resp.status_code == 200:
    data = resp.json()

    print(data)

    file_name = 'users.csv'
    headers = ['id', 'first_name', 'last_name', 'email']
    with open(file_name, 'w') as fd:
        writer = csv.DictWriter(fd, fieldnames=headers, lineterminator='\n')

        writer.writeheader()
        for user in data["users"]:
            writer.writerow(user)
```

---

The `users.json` file:

```
{
  "users": [
    {
      "id": 1,
      "first_name": "Robert",
      "last_name": "Schwartz",
      "email": "rob23@gmail.com"
    },
    {
      "id": 2,
      "first_name": "Lucy",
      "last_name": "Ballmer",
      "email": "lucyb56@gmail.com"
    },
    {
      "id": 3,
      "first_name": "Anna",
      "last_name": "Smith",
      "email": "annasmith23@gmail.com"
    },
    {
      "id": 4,
      "first_name": "Robert",
      "last_name": "Brown",
      "email": "bobbrown432@yahoo.com"
    },
    {
      "id": 5,
      "first_name": "Roger",
      "last_name": "Bacon",
      "email": "rogerbacon12@yahoo.com"
    }
  ]
}
```




```python
import csv
import json


def read_json_file(file_name):
    with open(file_name, 'r') as fd:
        data = json.load(fd)
        return data

def write_json_file(file_name, data):

    headers = ['id', 'first_name', 'last_name', 'email']
    with open(file_name, 'w') as fd:
        writer = csv.DictWriter(fd, fieldnames=headers, lineterminator='\n')

        writer.writeheader()
        for user in data["users"]:
            writer.writerow(user)


data = read_json_file('users.json')
write_json_file('users.csv', data)
```


## read users.csv file

```python
import csv
import statistics

file_name = "users.csv"

with open(file_name, 'r') as f:

    reader = csv.DictReader(f)

    salaries = []

    for row in reader:

        # print(row)
        print(row['first_name'], row['last_name'], row['salary'])
        salaries.append(int(row['salary']))


    print(salaries)
    print("Average salary: ", statistics.mean(salaries))
    print("Median salary: ", statistics.median(salaries))
```



`users.csv` file

```csv
id,first_name,last_name,salary
1,John,Doe,50000
2,Jane,Smith,60000
3,Bob,Johnson,55000
4,Alice,Williams,70000
5,Charlie,Brown,45000
```




## CSV read file

```python
import csv

file_name = "data.csv"

with open(file_name, 'r') as f:

    reader = csv.reader(f)

    suma = 0
    for row in reader:

        # print(row)

        for field in row:
            suma += int(field)
            
    print(suma)
```



## Retrieve and write HTML page

```python
import requests 

url = 'https://webcode.me/'
resp = requests.get(url)

# print(resp.content.decode('utf-8'))
content = resp.text

with open('home_page.html', 'w') as fd:
    fd.write(content)
```


## Read JSON from URL

```python
import requests

url = "https://webcode.me/users.json"

response = requests.get(url)
data = response.json()

print(data)


for user in data['users']:
    print(f"Name: {user['id']}, First Name: {user['first_name']}, last Name: {user['last_name']}, Email: {user['email']}")

emails = [user['email'] for user in data['users']]

print(emails)
```


## Recap

```python
# output with fstring: John Doe is 34 years old gardener
name = 'John Doe'
age = 34
occupation = 'gardener'

print(f'{name} is {age} years old {occupation}')

# using input function ask for two numbers and output
# multiplication and addition of them
n1 = input('Enter number1: ')
n2 = input('Enter number2: ')

print(f'multiplication: {int(n1) * int(n2)}')
print(f'addition: {int(n1) + int(n2)}')

# print min, max, sum, len of values
vals = (1, -2, -5, 0, 9, 11, 3)
print(min(vals))
print(max(vals))
print(sum(vals))
print(len(vals))


# using for loop calculate sum of values
vals2 = (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

total = 0

for val in vals2:
    total += val

print(total)

import random

# create a list of 100 random integers
rand_vals = []

for _ in range(100):
    r = random.randint(1, 100)
    rand_vals.append(r)

print(rand_vals)
print(len(rand_vals))

# sort words in ascending and descending orders
words = ['sky', 'blue', 'war', 'north', 'car', 'atom', 'yard']

words.sort()
print(words)

words.sort(reverse=True)
print(words)
```


## Reading JSON file

```python
import json

fname = 'products.json'
with open(fname) as f:

    data = json.load(f)
    total_sales = 0

    for product in data['products']:
        print(product)

        total_sales = total_sales + float(product['price']) * int(product['quantity'])

    print(f'Total sales: {total_sales}')
```



















```python
import sys
from faker import Faker

filename = sys.argv[1]
n = int(sys.argv[2])

faker = Faker()

with open(filename, 'w') as fd:

    headers = 'id,first_name,last_name,email,city\n'
    fd.write(headers)

    for uid in range(1, n+1):

        first_name = faker.first_name()
        last_name = faker.last_name()
        email = faker.email()
        city = faker.city()
        row = f'{uid},{first_name},{last_name},{email},{city}\n'

        fd.write(row)
```


```python

import sys

vals = sys.argv[1:]
print(vals)

total = sum(int(val) for val in vals)
print(total)
```



## Generate fake users.csv file

```python

from faker import Faker

faker = Faker()
filename = "users.csv"

with open(filename, 'w') as fd:

    headers = 'id,first_name,last_name,email,city\n'
    fd.write(headers)

    for uid in range(1, 100_001):

        first_name = faker.first_name()
        last_name = faker.last_name()
        email = faker.email()
        city = faker.city()
        row = f'{uid},{first_name},{last_name},{email},{city}\n'

        fd.write(row)
```



## Write to file

```python
filename = "words2.txt"

with open(filename, 'w') as fd:

    fd.write('atom\n')
    fd.write('new\n')
    fd.write('small\n')
```


## Append to file

```python

filename = "words2.txt"

with open(filename, 'a') as fd:

    fd.write('cup\n')
    fd.write('cloud\n')
```


## reading files

```python
filename = "words.txt"

with open(filename, 'r') as fd:

    # content = fd.read()
    # print(content.split())

    # lines = fd.readlines()
    # print(lines)

    for line in fd:
        print(line.strip())
```



## dataclasses and namedtuples

```python

from dataclasses import dataclass

@dataclass
class User:
    id: int
    first_name: str
    last_name: str
    occupation: str
    salary: int


u = User(1, 'Roger', 'Roe', 'driver', 1780)

print(u.last_name)
print(u.salary)

print(u)


# from collections import namedtuple
#
# User = namedtuple('User', 'id first_name last_name occupation salary')
#
# u1 = User(1, "John", "Doe", "gardener", 2300)
# print(u1)
```






## Rectangle

```python
import sys

class Rectangle:

    def __init__(self, width, height):
        self.width = width
        self.height = height

    def set_width(self, width):
        self.width = width

    def get_width(self):
        return self.width

    def set_height(self, height):
        self.height = height

    def get_height(self):
        return self.height

    def area(self):

        return self.width * self.height


# print(sys.argv)


width = sys.argv[1]
height = sys.argv[2]


r = Rectangle(int(width), int(height))
print(r.area())
print(r.get_width(), r.get_height())

r.set_height(40)
print(r.area())
```



```python
class Rectangle:

    def __init__(self, width, height):
        self.width = width
        self.height = height

    def set_width(self, width):
        self.width = width

    def get_width(self):
        return self.width

    def set_height(self, height):
        self.height = height

    def get_height(self):
        return self.height

    def area(self):

        return self.width * self.height

w = input("Enter width:")
h = input("Enter height:")

r = Rectangle(int(w), int(h))
print(r.area())
print(r.get_width(), r.get_height())

r.set_height(40)
print(r.area())
```



## Objects

```python


class Cat:

    def __init__(self, name, age):

        self.name = name
        self.age = age

missy = Cat('Missy', 3)
lucky = Cat('Lucky', 4)
mercy = Cat('Mercy', 1)

print(missy.name, missy.age)
print(lucky.name, lucky.age)
print(mercy.name, mercy.age)

# procedural style:

# cat_name1 = 'Missy'
# cat_age1 = 3
# 
# cat_name2 = 'Lucky'
# cat_age2 = 4
# 
# cat_name3 = 'Mercy'
# cat_age3 = 1
```







The `words.txt` file:

```
smart
war
abyss
ocean
park
water
ram
new
cup
pen
dog
cat
chair
```

```python
# transform to lowercase using list comprehension
words = ["skY", "NEW", "Output", "blue", "SMart", 'oceaN']

# filter even vals using list comprehension
vals = [3, 4, 2, 1, 9, 11, 10, 8, 7, 6, 3]

# using a list comprehension, generate a list of random values
# between 1 .. 100. 

# calculate sum
data = "1;2;3;4;5;6,7;8;9;10"

# filter out words with length 3 and ending in 't'
words2 = ["sky", "war", "put", "out", "ocean", 'os', 'season', 'arch']

# read words.txt into a list and sort it
```

## Riesenia

```python
# transform to lowercase using list comprehension
words = ["skY", "NEW", "Output", "blue", "SMart", 'oceaN']

words2 = [word.lower() for word in words]
print(words2)

# filter even vals using list comprehension
vals = [3, 4, 2, 1, 9, 11, 10, 8, 7, 6, 3]

evens = [val for val in vals if val % 2 == 0]
print(evens)

# using a list comprehension, generate a list of 100 random values
# between 1 .. 100. 
import random

randvals = [random.randint(1, 101) for _ in range(100)]
print(randvals)

# filter out words with length 3 and ending in 't'
words2 = ["sky", "war", "put", "out", "ocean", 'os', 'season', 'arch']
# words3 = [word for word in words2 if len(word) == 3 and word.endswith('t')]
words3 = [word for word in words2 if len(word) == 3 and word[-1] == 't']

print(words3)

# read words.txt into a list and sort it
filename = 'words.txt'
with open(filename, 'r') as fd:

    lines = fd.readlines()
    lines_cleaned = [line.strip() for line in lines]

    print(lines_cleaned)

# calculate sum
data = "1;2;3;4;5;6,7;8;9;10"

data2 = data.replace(',', ';')
print(data2)

fields = data2.split(';')
print(fields)

print(sum(int(field) for field in fields))

# vals = [int(field) for field in fields]
# print(vals)
# 
# print(sum(vals))
```



