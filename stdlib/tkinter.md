# Tkinter

In this lesson, we learn how to create programs with windows, buttons, and other  
graphical elements using Tkinter.

So far, our programs have talked to us through the terminal: they printed text and  
read what we typed. Most programs we use every day look different. They have windows,  
buttons, menus, and text boxes. Such programs are said to have a *graphical user  
interface*, or GUI for short.

**Tkinter** is Python's standard library for building GUI programs. The name comes  
from *Tk interface*: Tkinter is a Python layer over Tk, an older and well-tested GUI  
toolkit. Because Tkinter is part of the standard library, we do not need to install  
anything.

## Checking that Tkinter works

Run the following command in the terminal:

```
$ python -m tkinter
```

A small window should appear with some text and two buttons. If it does, Tkinter  
is ready.

> **Linux:** On some Linux distributions, Tkinter is a separate package. If you get  
> `ModuleNotFoundError: No module named 'tkinter'`, install it with your package  
> manager, for example `sudo apt install python3-tk` on Debian and Ubuntu.

## Our first window

The smallest Tkinter program has just three lines of code.

```python
# first_window.py

import tkinter as tk

root = tk.Tk()
root.mainloop()
```

Run it, and an empty window appears. Let's go through the lines.

```python
import tkinter as tk
```

We import the `tkinter` module under the shorter name `tk`. This is the usual  
convention; you will see it in most Tkinter code.

```python
root = tk.Tk()
```

We create the main window of the application. By tradition, it is called `root`,  
because all other parts of the program will live inside it. Every Tkinter program  
has exactly one `Tk` window, and it must be created first.

```python
root.mainloop()
```

We start the *main loop*. The program now waits for things to happen: a mouse click,  
a key press, a request to close the window. These are called *events*. The main loop  
receives each event and passes it to the part of the program that should react to it.

The main loop runs until the window is closed. Any code written after `mainloop()`  
runs only after that.

> **Note:** A GUI program works differently from the scripts we have written so far.  
> It does not run from top to bottom and end. It sets everything up, then waits  
> in the main loop and reacts to the user.

## Title and size

```python
# title_size.py

import tkinter as tk

root = tk.Tk()
root.title('My first window')
root.geometry('300x200')

root.mainloop()
```

```python
root.title('My first window')
```

The `title` method sets the text in the title bar of the window.

```python
root.geometry('300x200')
```

The `geometry` method sets the size of the window: 300 pixels wide and 200 pixels tall.  
Note that the value is a string and the separator is a lowercase letter `x`.

### Position on the screen

We can also tell the window where to appear.

```python
# position.py

import tkinter as tk

root = tk.Tk()
root.title('Position')
root.geometry('300x200+100+50')

root.mainloop()
```

The string `'300x200+100+50'` means: 300 × 200 pixels, 100 pixels from the left edge  
of the screen, and 50 pixels from the top edge.

### Centering the window

To place the window in the middle of the screen, we need to know the size of the screen.

```python
# center.py

import tkinter as tk

root = tk.Tk()
root.title('Centered window')

win_width = 300
win_height = 200

screen_width = root.winfo_screenwidth()
screen_height = root.winfo_screenheight()

x = (screen_width - win_width) // 2
y = (screen_height - win_height) // 2

root.geometry(f'{win_width}x{win_height}+{x}+{y}')

root.mainloop()
```

```python
screen_width = root.winfo_screenwidth()
screen_height = root.winfo_screenheight()
```

The `winfo_screenwidth` and `winfo_screenheight` methods return the size of the  
screen in pixels.

```python
x = (screen_width - win_width) // 2
y = (screen_height - win_height) // 2
```

We compute the position of the top-left corner of the window. The space left over  
on the screen is split equally between both sides. We use integer division `//`,  
because the position must be a whole number.

```python
root.geometry(f'{win_width}x{win_height}+{x}+{y}')
```

We build the geometry string with an f-string.

## Widgets

The building blocks of a GUI are called **widgets**: labels, buttons, text boxes,  
check boxes, and so on. Creating a widget always takes two steps:

1. **Create** the widget and tell it which window or container it belongs to.
2. **Place** it in the window with a *layout manager*.

A widget that is created but not placed is not visible.

## Label

A `Label` shows text (or an image) that the user cannot edit.

```python
# label.py

import tkinter as tk

root = tk.Tk()
root.title('Label')
root.geometry('300x200')

lbl = tk.Label(root, text='Hello there!')
lbl.pack()

root.mainloop()
```

```python
lbl = tk.Label(root, text='Hello there!')
```

We create a label. The first argument is the *parent*, the window or container where  
the label lives. Here it is the `root` window. The `text` argument holds the text  
to show.

```python
lbl.pack()
```

The `pack` method places the label in the window. `pack` is the simplest of the  
three layout managers in Tkinter; it puts widgets one under another. We cover layout  
managers in more detail later.

### Styling a label

```python
# label_style.py

import tkinter as tk

root = tk.Tk()
root.title('Label style')
root.geometry('300x200')

lbl = tk.Label(root, text='Hello there!', font=('Arial', 18),
               fg='white', bg='SteelBlue', padx=10, pady=10)
lbl.pack(pady=20)

root.mainloop()
```

Widgets accept many options that change how they look:

| Option  | Meaning                                         |
|---------|-------------------------------------------------|
| `font`  | a tuple with the font name and size             |
| `fg`    | foreground colour, the colour of the text       |
| `bg`    | background colour                               |
| `padx`  | empty space inside the widget, left and right   |
| `pady`  | empty space inside the widget, top and bottom   |

Colours can be given as names, such as `'white'` or `'SteelBlue'`, or as hexadecimal  
codes such as `'#4682b4'`.

Notice that `pady` appears twice: once in `Label(...)` and once in `pack(...)`.  
In the label, it adds space *inside* the label, around the text. In `pack`, it adds  
space *outside* the label, between it and its neighbours.

## Button

A `Button` runs a function when it is clicked.

```python
# button.py

import tkinter as tk


def say_hello():
    lbl.config(text='Hello!')


root = tk.Tk()
root.title('Button')
root.geometry('300x200')

btn = tk.Button(root, text='Click me', command=say_hello)
btn.pack(pady=20)

lbl = tk.Label(root, text='...')
lbl.pack()

root.mainloop()
```

```python
def say_hello():
    lbl.config(text='Hello!')
```

This function changes the text of the label. The `config` method changes any option  
of a widget after it has been created.

```python
btn = tk.Button(root, text='Click me', command=say_hello)
```

The `command` option tells the button which function to call when it is clicked.

> **Pitfall:** Write `command=say_hello`, without parentheses. We give the button the  
> *function itself*, and the button calls it later, when it is clicked. With  
> `command=say_hello()`, Python would call the function immediately, while creating  
> the button, and give the button its return value (`None`). The button would then do  
> nothing.

The function is called a *callback*: we do not call it ourselves; Tkinter calls it  
back when the event happens.

### A counter

A function called by a button often needs to remember something between clicks.

```python
# counter.py

import tkinter as tk

count = 0


def add_one():
    global count
    count += 1
    lbl.config(text=f'Clicks: {count}')


root = tk.Tk()
root.title('Counter')
root.geometry('300x200')

btn = tk.Button(root, text='Click me', command=add_one)
btn.pack(pady=20)

lbl = tk.Label(root, text='Clicks: 0')
lbl.pack()

root.mainloop()
```

```python
count = 0
```

The number of clicks is stored in a variable outside the function.

```python
def add_one():
    global count
    count += 1
    lbl.config(text=f'Clicks: {count}')
```

Inside a function, we can read a variable from outside, but to *change* it, we must  
declare it with the `global` keyword. Without it, `count += 1` would fail.

> **Note:** `global` variables are fine for small programs like this one. In bigger  
> programs, the GUI is usually written as a class, and the data are stored as attributes  
> of the object.

### A quit button

```python
# quit_button.py

import tkinter as tk

root = tk.Tk()
root.title('Quit button')
root.geometry('300x200')

btn = tk.Button(root, text='Quit', width=8, command=root.destroy)
btn.pack(pady=20)

root.mainloop()
```

The `destroy` method of the root window closes the window and ends the main loop.  
We pass `root.destroy` as the command, again without parentheses.

> **Note:** Older tutorials often use `root.quit` instead. `quit` stops the main loop,  
> but does not close the window; in some environments, such as IDLE, the window stays  
> on the screen. `destroy` is the safer choice.

## Entry

An `Entry` is a one-line text box where the user can type.

```python
# entry.py

import tkinter as tk


def greet():
    name = entry.get()
    lbl.config(text=f'Hello, {name}!')


root = tk.Tk()
root.title('Entry')
root.geometry('300x200')

entry = tk.Entry(root, width=20)
entry.pack(pady=10)

btn = tk.Button(root, text='Greet', command=greet)
btn.pack()

lbl = tk.Label(root, text='')
lbl.pack(pady=10)

root.mainloop()
```

```python
entry = tk.Entry(root, width=20)
```

We create a text box about 20 characters wide.

```python
def greet():
    name = entry.get()
    lbl.config(text=f'Hello, {name}!')
```

When the button is clicked, we read the text from the box with the `get` method.  
The result is always a string. If we need a number, we have to convert it with `int`  
or `float`, just like with the `input` function.

## Tkinter variables

Tkinter has special variable classes that can be connected to widgets: `StringVar`  
for text, `IntVar` for whole numbers, `DoubleVar` for floats, and `BooleanVar` for  
`True` and `False`. When the value of such a variable changes, every widget connected  
to it updates automatically.

```python
# string_var.py

import tkinter as tk

root = tk.Tk()
root.title('StringVar')
root.geometry('300x200')

name = tk.StringVar()

entry = tk.Entry(root, textvariable=name)
entry.pack(pady=10)

lbl = tk.Label(root, textvariable=name)
lbl.pack()

root.mainloop()
```

```python
name = tk.StringVar()
```

We create a `StringVar`.

```python
entry = tk.Entry(root, textvariable=name)
...
lbl = tk.Label(root, textvariable=name)
```

Both the text box and the label are connected to the same variable with the  
`textvariable` option. Run the program and type something: the label repeats  
every letter as you type, and we did not write a single function.

To work with the value in code, we use two methods:

- `name.get()` returns the current value
- `name.set('Jan')` sets a new value, and the connected widgets update

## Checkbutton

A `Checkbutton` is a check box with two states: checked and unchecked. Its state  
is stored in a `BooleanVar`.

```python
# checkbutton.py

import tkinter as tk


def toggle_title():
    if show_title.get():
        root.title('Checkbutton')
    else:
        root.title('')


root = tk.Tk()
root.title('Checkbutton')
root.geometry('300x200')

show_title = tk.BooleanVar(value=True)

cbtn = tk.Checkbutton(root, text='Show title', variable=show_title,
                      command=toggle_title)
cbtn.pack(pady=20)

root.mainloop()
```

```python
show_title = tk.BooleanVar(value=True)
```

We create a `BooleanVar` with the starting value `True`, so the box starts checked.

```python
cbtn = tk.Checkbutton(root, text='Show title', variable=show_title,
                      command=toggle_title)
```

The `variable` option connects the check box to our variable. The `command` option  
works as with a button: the function is called every time the user clicks the box.

```python
def toggle_title():
    if show_title.get():
        root.title('Checkbutton')
    else:
        root.title('')
```

In the function, we read the state with `get` and show or hide the window title.

## Scale

A `Scale` lets the user choose a number by dragging a slider.

```python
# scale.py

import tkinter as tk

root = tk.Tk()
root.title('Scale')
root.geometry('300x200')

value = tk.IntVar()

scale = tk.Scale(root, from_=0, to=100, orient=tk.HORIZONTAL,
                 variable=value)
scale.pack(pady=10)

lbl = tk.Label(root, textvariable=value, font=('Arial', 24))
lbl.pack()

root.mainloop()
```

```python
scale = tk.Scale(root, from_=0, to=100, orient=tk.HORIZONTAL,
                 variable=value)
```

- `from_` and `to` set the smallest and largest value. The name `from_` has an  
  underscore, because `from` is a Python keyword and cannot be used as a name.
- `orient=tk.HORIZONTAL` makes the slider horizontal; the default is vertical.
- `variable` connects the slider to an `IntVar`.

The label is connected to the same `IntVar`, so it always shows the selected number.

### Reacting to a change

When we need to compute something from the value, we use the `command` option.

```python
# scale_command.py

import tkinter as tk


def on_scale(val):
    celsius = int(val)
    fahrenheit = celsius * 9 / 5 + 32
    lbl.config(text=f'{celsius} °C = {fahrenheit:.1f} °F')


root = tk.Tk()
root.title('Temperature')
root.geometry('300x200')

scale = tk.Scale(root, from_=-30, to=50, orient=tk.HORIZONTAL,
                 length=200, command=on_scale)
scale.pack(pady=10)

lbl = tk.Label(root, text='0 °C = 32.0 °F', font=('Arial', 14))
lbl.pack()

root.mainloop()
```

```python
def on_scale(val):
    celsius = int(val)
```

The function receives the new value of the slider as its argument. Watch out:  
the value comes as a **string**, so we convert it with `int` before calculating.

## Layout managers

So far, we have placed widgets with `pack` and accepted where they landed. Tkinter  
has three layout managers:

| Manager | How it places widgets                                  | Good for                  |
|---------|--------------------------------------------------------|---------------------------|
| `pack`  | one after another, in a column or a row                | simple layouts, toolbars  |
| `grid`  | in a table of rows and columns                         | forms, calculators        |
| `place` | at exact pixel coordinates                             | special cases, games      |

> **Pitfall:** Never use `pack` and `grid` for widgets that have the same parent.  
> The two managers fight over the layout, and the program can freeze. You can mix  
> them in one program, but each container must use only one of them.

### pack: a column

By default, `pack` places widgets from top to bottom.

```python
# pack_column.py

import tkinter as tk

root = tk.Tk()
root.title('Pack: column')

lbl1 = tk.Label(root, width=20, height=3, bg='SlateGray2')
lbl1.pack(padx=10, pady=10)

lbl2 = tk.Label(root, width=20, height=3, bg='SlateGray3')
lbl2.pack(padx=10)

lbl3 = tk.Label(root, width=20, height=3, bg='SlateGray4')
lbl3.pack(padx=10, pady=10)

root.mainloop()
```

Labels without text but with a `width`, `height`, and `bg` are a handy way to see  
how a layout works: each label is a coloured box. Note that a label's `width` and  
`height` are measured in characters and lines of text, not in pixels.

### pack: a row

With `side=tk.LEFT`, the widgets are placed from left to right.

```python
# pack_row.py

import tkinter as tk

root = tk.Tk()
root.title('Pack: row')

lbl1 = tk.Label(root, width=12, height=5, bg='SteelBlue2')
lbl1.pack(side=tk.LEFT, padx=10, pady=10)

lbl2 = tk.Label(root, width=12, height=5, bg='SteelBlue3')
lbl2.pack(side=tk.LEFT)

lbl3 = tk.Label(root, width=12, height=5, bg='SteelBlue4')
lbl3.pack(side=tk.LEFT, padx=10)

root.mainloop()
```

The `side` option can be `tk.TOP` (the default), `tk.BOTTOM`, `tk.LEFT`, or `tk.RIGHT`.

### pack: fill and expand

By default, a widget is only as big as it needs to be. Two options change that.

```python
# pack_fill.py

import tkinter as tk

root = tk.Tk()
root.title('Pack: fill and expand')
root.geometry('300x250')

top = tk.Label(root, text='fill=X', bg='SkyBlue2')
top.pack(fill=tk.X)

middle = tk.Label(root, text='fill=BOTH, expand=True', bg='SkyBlue3')
middle.pack(fill=tk.BOTH, expand=True)

bottom = tk.Label(root, text='no fill', bg='SkyBlue4', fg='white')
bottom.pack()

root.mainloop()
```

- `fill=tk.X` stretches the widget across the whole width of the window.
- `fill=tk.BOTH, expand=True` makes the widget take up all the remaining space, both  
  across and down. When the window is resized, this widget grows and shrinks with it.

Resize the window to see the difference.

### Frames

Real windows usually mix rows and columns. We build them by putting widgets into  
*frames*, containers that hold other widgets. Each frame can have its own layout.

```python
# frames.py

import tkinter as tk

root = tk.Tk()
root.title('Frames')

frame1 = tk.LabelFrame(root, text='Column')
frame1.pack(padx=10, pady=10)

for colour in ['SlateGray2', 'SlateGray3', 'SlateGray4']:
    lbl = tk.Label(frame1, width=15, height=2, bg=colour)
    lbl.pack(padx=10, pady=5)

frame2 = tk.LabelFrame(root, text='Row')
frame2.pack(padx=10, pady=10)

for colour in ['SkyBlue2', 'SkyBlue3', 'SkyBlue4']:
    lbl = tk.Label(frame2, width=8, height=2, bg=colour)
    lbl.pack(side=tk.LEFT, padx=5, pady=10)

root.mainloop()
```

```python
frame1 = tk.LabelFrame(root, text='Column')
frame1.pack(padx=10, pady=10)
```

A `LabelFrame` is a frame with a border and a title. A plain `tk.Frame` has no border.

```python
for colour in ['SlateGray2', 'SlateGray3', 'SlateGray4']:
    lbl = tk.Label(frame1, width=15, height=2, bg=colour)
    lbl.pack(padx=10, pady=5)
```

The parent of these labels is `frame1`, not `root`. They are placed inside the frame,  
in a column. In the second frame, the labels use `side=tk.LEFT` and form a row. The two  
frames themselves are placed in a column inside the window.

We create the labels in a loop, because they differ only in colour.

### grid

The `grid` manager places widgets into the cells of a table. We give each widget  
a `row` and a `column`; both start at `0`.

```python
# grid.py

import tkinter as tk

root = tk.Tk()
root.title('Grid')

for row in range(2):
    for col in range(3):
        number = row * 3 + col + 1
        btn = tk.Button(root, text=f'Button {number}')
        btn.grid(row=row, column=col, padx=5, pady=5)

root.mainloop()
```

Two nested loops create six buttons in two rows and three columns. The button number  
is computed from the row and the column. The `padx` and `pady` options add space  
around each button.

### A form with grid

`grid` is the natural choice for forms, where labels and text boxes line up.

```python
# grid_form.py

import tkinter as tk


def submit():
    lbl_result.config(text=f'{entry_name.get()}, {entry_email.get()}')


root = tk.Tk()
root.title('Form')

tk.Label(root, text='Name:').grid(row=0, column=0, sticky=tk.W, padx=5, pady=5)
entry_name = tk.Entry(root, width=25)
entry_name.grid(row=0, column=1, padx=5, pady=5)

tk.Label(root, text='Email:').grid(row=1, column=0, sticky=tk.W, padx=5, pady=5)
entry_email = tk.Entry(root, width=25)
entry_email.grid(row=1, column=1, padx=5, pady=5)

btn = tk.Button(root, text='Submit', command=submit)
btn.grid(row=2, column=1, sticky=tk.E, padx=5, pady=5)

lbl_result = tk.Label(root, text='')
lbl_result.grid(row=3, column=0, columnspan=2, pady=5)

root.mainloop()
```

```python
tk.Label(root, text='Name:').grid(row=0, column=0, sticky=tk.W, padx=5, pady=5)
```

Here we create a label and place it on one line. We can do this when we do not need  
the widget later, so it needs no variable.

When a widget is smaller than its cell, it sits in the middle of the cell. The `sticky`  
option moves it to one side. The values are compass directions: `tk.W` (west) is left,  
`tk.E` (east) is right, `tk.N` is top, and `tk.S` is bottom.

```python
lbl_result.grid(row=3, column=0, columnspan=2, pady=5)
```

With `columnspan=2`, the result label takes up two columns.

### place

The `place` manager puts a widget at exact coordinates, measured in pixels from the  
top-left corner of the parent.

```python
# place.py

import tkinter as tk

root = tk.Tk()
root.title('Place')
root.geometry('300x200')

lbl1 = tk.Label(root, text='at 20, 20', bg='LightGreen')
lbl1.place(x=20, y=20)

lbl2 = tk.Label(root, text='at 150, 100', bg='LightPink')
lbl2.place(x=150, y=100)

root.mainloop()
```

`place` is easy to understand, but the layout does not adapt when the window is  
resized or when the text is longer than expected. Use `pack` and `grid` for normal  
windows. `place` is useful for special cases, such as moving a widget around, which  
we will do later in this lesson.

## Message boxes

A message box is a small window that shows a message and waits until the user clicks  
a button. The functions for message boxes are in the `tkinter.messagebox` module.

```python
# messagebox.py

import tkinter as tk
from tkinter import messagebox
from datetime import datetime


def show_date():
    now = datetime.now()
    msg = f'Today is {now:%d.%m.%Y}, the time is {now:%H:%M}'
    messagebox.showinfo('Information', msg)


root = tk.Tk()
root.title('Message box')
root.geometry('300x200')

btn = tk.Button(root, text='Show date', command=show_date)
btn.pack(pady=20)

root.mainloop()
```

```python
from tkinter import messagebox
```

The `messagebox` module is not imported automatically with `tkinter`; we must import  
it ourselves.

```python
msg = f'Today is {now:%d.%m.%Y}, the time is {now:%H:%M}'
messagebox.showinfo('Information', msg)
```

We format the current date and time and show them. The first argument of `showinfo`  
is the title of the message box, the second is the message.

### Kinds of message boxes

```python
# messagebox_kinds.py

import tkinter as tk
from tkinter import messagebox


def on_quit():
    answer = messagebox.askyesno('Quit', 'Do you really want to quit?')

    if answer:
        root.destroy()


root = tk.Tk()
root.title('Message boxes')
root.geometry('300x250')

tk.Button(root, text='Info', width=10,
          command=lambda: messagebox.showinfo('Info', 'All is well')).pack(pady=5)
tk.Button(root, text='Warning', width=10,
          command=lambda: messagebox.showwarning('Warning', 'Disk almost full')).pack(pady=5)
tk.Button(root, text='Error', width=10,
          command=lambda: messagebox.showerror('Error', 'File not found')).pack(pady=5)
tk.Button(root, text='Quit', width=10, command=on_quit).pack(pady=5)

root.mainloop()
```

The `showinfo`, `showwarning`, and `showerror` functions look the same, but show  
a different icon. The `askyesno` function shows *Yes* and *No* buttons and returns  
`True` or `False`, so we can ask the user a question.

```python
command=lambda: messagebox.showinfo('Info', 'All is well')
```

The `command` option needs a function without arguments, but `showinfo` needs two.  
A `lambda` creates a small function on the spot. It is the same as writing:

```python
def show_info():
    messagebox.showinfo('Info', 'All is well')
```

and then using `command=show_info`.

## Menus

Most programs have a menu bar at the top of the window.

```python
# menu.py

import tkinter as tk
from tkinter import messagebox
from datetime import datetime


def show_day():
    day = datetime.now().strftime('%A')
    messagebox.showinfo('Information', f'Today is {day}')


root = tk.Tk()
root.title('Menu')
root.geometry('300x200')

menubar = tk.Menu(root)
root.config(menu=menubar)

file_menu = tk.Menu(menubar, tearoff=0)
file_menu.add_command(label='Show day', command=show_day)
file_menu.add_separator()
file_menu.add_command(label='Exit', command=root.destroy)

menubar.add_cascade(label='File', menu=file_menu)

root.mainloop()
```

Creating a menu takes three steps.

```python
menubar = tk.Menu(root)
root.config(menu=menubar)
```

First, we create the menu bar and attach it to the window.

```python
file_menu = tk.Menu(menubar, tearoff=0)
file_menu.add_command(label='Show day', command=show_day)
file_menu.add_separator()
file_menu.add_command(label='Exit', command=root.destroy)
```

Next, we create the *File* menu and add its items. Each item has a label and  
a command, just like a button. The `add_separator` method adds a dividing line.

The `tearoff=0` option removes a dashed line that Tkinter otherwise puts at the top  
of every menu. Clicking that line "tears off" the menu into its own window, an old  
feature that confuses users today.

```python
menubar.add_cascade(label='File', menu=file_menu)
```

Finally, we add the *File* menu to the menu bar.

## Events

We have already used events without naming them: clicking a button is an event,  
and the `command` option reacts to it. For other events, such as mouse movement  
or key presses, we use the `bind` method.

```python
widget.bind(event_type, function)
```

The function receives one argument, an *event object*, with details about what  
happened.

### Mouse click

```python
# mouse_click.py

import tkinter as tk


def on_click(event):
    lbl.config(text=f'Clicked at x={event.x}, y={event.y}')


root = tk.Tk()
root.title('Mouse click')
root.geometry('300x200')

lbl = tk.Label(root, text='Click anywhere')
lbl.pack(pady=20)

root.bind('<Button-1>', on_click)

root.mainloop()
```

```python
root.bind('<Button-1>', on_click)
```

`<Button-1>` is the left mouse button. On Windows and Linux, `<Button-3>` is the right  
button. Event types are written as strings in angle brackets.

```python
def on_click(event):
    lbl.config(text=f'Clicked at x={event.x}, y={event.y}')
```

The `x` and `y` attributes of the event object hold the position of the click inside  
the window.

### Mouse movement

```python
# mouse_move.py

import tkinter as tk


def on_motion(event):
    lbl.config(text=f'x: {event.x}  y: {event.y}')


root = tk.Tk()
root.title('Mouse move')
root.geometry('300x200')

lbl = tk.Label(root, text='Move the mouse')
lbl.place(x=20, y=20)

root.bind('<Motion>', on_motion)

root.mainloop()
```

The `<Motion>` event is sent every time the mouse moves over the window. The label  
is placed with `place` so that it does not jump around when its text gets longer.

### Key press

```python
# key_press.py

import tkinter as tk


def on_key(event):
    lbl.config(text=f'You pressed: {event.keysym}')


root = tk.Tk()
root.title('Key press')
root.geometry('300x200')

lbl = tk.Label(root, text='Press any key', font=('Arial', 14))
lbl.pack(pady=40)

root.bind('<Key>', on_key)

root.mainloop()
```

The `<Key>` event is sent when any key is pressed. The `keysym` attribute holds the  
name of the key, for example `a`, `A`, `space`, `Return`, or `Left`.

### Specific keys

Often, we want to react only to one key.

```python
# key_specific.py

import tkinter as tk


def on_escape(event):
    root.destroy()


def on_enter(event):
    lbl.config(text='Enter was pressed')


root = tk.Tk()
root.title('Keys')
root.geometry('300x200')

lbl = tk.Label(root, text='Press Enter, or Escape to quit')
lbl.pack(pady=40)

root.bind('<Escape>', on_escape)
root.bind('<Return>', on_enter)

root.mainloop()
```

`<Escape>` and `<Return>` are the Escape and Enter keys. Other common names are  
`<space>`, `<Up>`, `<Down>`, `<Left>`, `<Right>`, and `<BackSpace>`. A single letter  
is written as `<a>` or simply `'a'`.

Notice that functions used with `bind` must accept the event argument, even when they  
do not use it.

### Popup menu

A popup menu, also called a context menu, appears where the user right-clicks.

```python
# popup_menu.py

import platform
import tkinter as tk
from tkinter import messagebox
from datetime import datetime


def show_day():
    day = datetime.now().strftime('%A')
    messagebox.showinfo('Information', f'Today is {day}')


def show_menu(event):
    popup.tk_popup(event.x_root, event.y_root)


root = tk.Tk()
root.title('Popup menu')
root.geometry('300x200')

lbl = tk.Label(root, text='Right-click anywhere')
lbl.pack(pady=40)

popup = tk.Menu(root, tearoff=0)
popup.add_command(label='Show day', command=show_day)
popup.add_command(label='Exit', command=root.destroy)

if platform.system() == 'Darwin':
    root.bind('<Button-2>', show_menu)
else:
    root.bind('<Button-3>', show_menu)

root.mainloop()
```

```python
popup = tk.Menu(root, tearoff=0)
```

A popup menu is an ordinary `Menu`; we only do not attach it to a menu bar.

```python
def show_menu(event):
    popup.tk_popup(event.x_root, event.y_root)
```

The `tk_popup` method shows the menu at the given position. We use `x_root` and  
`y_root`, the position on the whole screen, because the menu is a separate window.

```python
if platform.system() == 'Darwin':
    root.bind('<Button-2>', show_menu)
else:
    root.bind('<Button-3>', show_menu)
```

On Windows and Linux, the right mouse button is `<Button-3>`. On macOS, Tk reports it  
as `<Button-2>`. We use the `platform` module from the lesson about system modules to  
pick the right one.

### Jumping button

The `<Enter>` event is sent when the mouse pointer enters a widget. Here is a small  
joke program that uses it.

```python
# jumping_button.py

import tkinter as tk
import random


def on_enter(event):
    win_width = root.winfo_width()
    win_height = root.winfo_height()

    btn_width = btn.winfo_width()
    btn_height = btn.winfo_height()

    x = random.randint(0, win_width - btn_width)
    y = random.randint(0, win_height - btn_height)

    btn.place(x=x, y=y)


root = tk.Tk()
root.title('Jumping button')
root.geometry('500x400')
root.resizable(False, False)

btn = tk.Button(root, text='Exit', width=10, command=root.destroy)
btn.place(x=200, y=20)

btn.bind('<Enter>', on_enter)

root.mainloop()
```

When the mouse pointer touches the *Exit* button, the button jumps to a random place,  
so it is very hard to click.

```python
win_width = root.winfo_width()
win_height = root.winfo_height()

btn_width = btn.winfo_width()
btn_height = btn.winfo_height()
```

The `winfo_width` and `winfo_height` methods return the current size of a widget  
in pixels.

```python
x = random.randint(0, win_width - btn_width)
y = random.randint(0, win_height - btn_height)

btn.place(x=x, y=y)
```

We choose a random position so that the whole button stays inside the window, and move  
the button there with `place`. This is a case where `place` is the right tool.

```python
root.resizable(False, False)
```

We do not let the user make the window larger, which would make the game easier.

```python
btn.bind('<Enter>', on_enter)
```

We bind the event to the button, not to the window: we want to know when the mouse  
enters the button.

## Canvas

The `Canvas` widget is a drawing area. We can draw lines, rectangles, ovals, text,  
and more.

```python
# canvas_shapes.py

import tkinter as tk

root = tk.Tk()
root.title('Canvas')

canvas = tk.Canvas(root, width=400, height=250, bg='white')
canvas.pack()

canvas.create_line(20, 20, 380, 20, width=3, fill='gray')
canvas.create_rectangle(30, 50, 130, 130, fill='#fb0', outline='#fb0')
canvas.create_oval(160, 50, 240, 130, fill='#f50', outline='black')
canvas.create_rectangle(270, 50, 370, 130, fill='#05f', outline='')
canvas.create_text(200, 190, text='Shapes on a canvas',
                   font=('Arial', 16), fill='black')

root.mainloop()
```

```python
canvas = tk.Canvas(root, width=400, height=250, bg='white')
```

We create a white canvas of 400 × 250 pixels. Coordinates on the canvas start in the  
top-left corner; `x` grows to the right and `y` grows *down*.

```python
canvas.create_line(20, 20, 380, 20, width=3, fill='gray')
```

A line is given by its start point and end point: `x1, y1, x2, y2`.

```python
canvas.create_rectangle(30, 50, 130, 130, fill='#fb0', outline='#fb0')
```

A rectangle is given by two corners: top-left and bottom-right. `fill` is the colour  
inside, `outline` is the colour of the border. `outline=''` means no border.

```python
canvas.create_oval(160, 50, 240, 130, fill='#f50', outline='black')
```

An oval is given by the rectangle around it. If the rectangle is a square, the oval  
is a circle.

```python
canvas.create_text(200, 190, text='Shapes on a canvas',
                   font=('Arial', 16), fill='black')
```

The text is centred at the given point.

### Drawing with the mouse

Canvas and events together make a simple drawing program.

```python
# canvas_draw.py

import tkinter as tk


def draw(event):
    x, y = event.x, event.y
    canvas.create_oval(x - 3, y - 3, x + 3, y + 3, fill='black')


def clear():
    canvas.delete('all')


root = tk.Tk()
root.title('Drawing')

canvas = tk.Canvas(root, width=400, height=300, bg='white')
canvas.pack()

btn = tk.Button(root, text='Clear', command=clear)
btn.pack(pady=5)

canvas.bind('<B1-Motion>', draw)

root.mainloop()
```

```python
canvas.bind('<B1-Motion>', draw)
```

`<B1-Motion>` is sent when the mouse moves *while the left button is held down*.

```python
def draw(event):
    x, y = event.x, event.y
    canvas.create_oval(x - 3, y - 3, x + 3, y + 3, fill='black')
```

At every position of the mouse, we draw a small black circle with a radius of  
3 pixels.

```python
def clear():
    canvas.delete('all')
```

The `delete` method removes items from the canvas; `'all'` removes everything.

## Images

A label can show an image instead of text. Tkinter reads PNG and GIF images by itself.

```python
# image.py

import tkinter as tk

root = tk.Tk()
root.title('Image')

img = tk.PhotoImage(file='rotunda.png')

lbl = tk.Label(root, image=img)
lbl.pack(padx=10, pady=10)

root.mainloop()
```

```python
img = tk.PhotoImage(file='rotunda.png')
```

We load the image from a file in the current working directory.

```python
lbl = tk.Label(root, image=img)
```

We give the image to the label with the `image` option.

### JPG images

Tkinter cannot read JPG files. For those, we need **Pillow**, a popular image library.  
It is not part of the standard library, so we install it first:

```
$ pip install pillow
```

```python
# image_jpg.py

import tkinter as tk
from PIL import Image, ImageTk

root = tk.Tk()
root.title('JPG image')

pil_img = Image.open('rotunda.jpg')
img = ImageTk.PhotoImage(pil_img)

lbl = tk.Label(root, image=img)
lbl.pack(padx=10, pady=10)

root.mainloop()
```

Pillow is imported as `PIL`. We open the image with `Image.open` and convert it with  
`ImageTk.PhotoImage` into an image that Tkinter can show.

### The disappearing image

There is one well-known trap with images. Let's load an image inside a function.

```python
# image_func.py

import tkinter as tk


def show_image():
    img = tk.PhotoImage(file='rotunda.png')
    lbl.config(image=img)
    lbl.image = img


root = tk.Tk()
root.title('Image')

btn = tk.Button(root, text='Show image', command=show_image)
btn.pack(pady=5)

lbl = tk.Label(root)
lbl.pack(padx=10, pady=10)

root.mainloop()
```

```python
def show_image():
    img = tk.PhotoImage(file='rotunda.png')
    lbl.config(image=img)
    lbl.image = img
```

The variable `img` is local. When the function ends, Python deletes everything that  
is no longer used, and the label alone does not count as a use. Without the last  
line, the image would disappear from the label right after it appeared, leaving  
an empty space.

The line `lbl.image = img` stores the image as an attribute of the label. As long as  
the label exists, the image is kept. Try removing the line to see the problem.

## Summary

- A Tkinter program creates a `Tk` window, adds widgets, and starts `mainloop()`.
- Every widget is created with a parent and then placed with a layout manager:  
  `pack`, `grid`, or `place`.
- `Label` shows text, `Button` runs a function, `Entry` reads text, `Checkbutton`  
  and `Scale` let the user choose a value.
- Callbacks are given without parentheses: `command=my_function`.
- `config` changes a widget after it has been created.
- `StringVar`, `IntVar`, and `BooleanVar` connect widgets to values.
- Never mix `pack` and `grid` in one container.
- `bind` connects other events, such as key presses and mouse movement, to a function  
  that receives an event object.
- Keep a reference to images, or they disappear.

## Exercises

1. Create a window with the title *Converter*, centred on the screen, with a size  
   of 400 × 200 pixels.
2. Write a program with a text box and a button that converts kilometres to miles  
   (1 km = 0.621371 miles). Show the result in a label. What happens if the user  
   types a word instead of a number? Use `try/except` to show an error message box.
3. Extend the counter program with a *Reset* button and a *−1* button.
4. Create a form with `grid` for name, age, and city, and a *Save* button that shows  
   the entered data in an information message box.
5. Extend the drawing program: add a menu *Colour* with the items *Black*, *Red*,  
   and *Blue*, which change the colour of the drawing.
6. Write a program in which a small square on a canvas moves when the arrow keys  
   are pressed. Hint: the `canvas.move(item, dx, dy)` method moves an item, and  
   `create_rectangle` returns the item you need.
