# Working with images in Python

In this lesson we learn how to open, change, create, and save images with  
Python. We go step by step. Each step has a small, complete program that you  
can run and change. At the end we make some fun things: a pop-art poster,  
ASCII art, a color palette from a photo, and a fractal.

**What you will learn**

- what a digital image is made of  
- how to open an image and look at its properties  
- how to resize, crop, rotate, and flip images  
- how to apply filters and change brightness and colors  
- how to work with single pixels  
- how to draw shapes and text  
- how to process many images at once

**What you should already know**

- variables, tuples, lists, and dictionaries  
- `for` loops, including nested loops  
- functions  
- `if` / `elif` / `else`


## What is a digital image?

A digital image is a grid of tiny colored squares called **pixels**. If you  
zoom in far enough on any photo, you will see them.

An image has a **width** and a **height**, measured in pixels. A photo that  
is 4000 × 3000 pixels has 12 million pixels.

### Coordinates

Every pixel has a position `(x, y)`:

- `x` goes from **left to right**  
- `y` goes from **top to bottom**  
- the point `(0, 0)` is the **top-left corner**

```
(0,0) ──────────► x
  │
  │     (3,1) is 4th pixel from the left,
  │           2nd row from the top
  ▼
  y
```

This is different from the graphs you know from math class, where `y` goes  
up. In images, `y` goes **down**.

### Colors

Each pixel has a color. The most common way to describe a color is **RGB**:  
three numbers for the amount of **R**ed, **G**reen, and **B**lue light.  
Each number is from `0` (none) to `255` (full).

| Color  | RGB             |
|--------|-----------------|
| black  | (0, 0, 0)       |
| white  | (255, 255, 255) |
| red    | (255, 0, 0)     |
| green  | (0, 255, 0)     |
| blue   | (0, 0, 255)     |
| yellow | (255, 255, 0)   |
| gray   | (128, 128, 128) |

Mixing red and green light gives yellow. When all three numbers are equal,  
you get a shade of gray.

### Image modes

The way pixels are stored is called the **mode**. You will meet these three:

| Mode   | Meaning | One pixel looks like |
|--------|---------|----------------------|
| `RGB`  | color image | `(200, 120, 40)` |
| `L`    | grayscale image (L = luminance, brightness) | `130` |
| `RGBA` | color image with transparency (A = alpha) | `(200, 120, 40, 255)` |

In `RGBA`, the fourth number says how opaque the pixel is: `0` is fully  
transparent, `255` is fully solid.


## Installing Pillow

Python does not include an image library, so we install one. The most  
popular is **Pillow**:

```
$ pip install pillow
```

Even though the package is called `pillow`, we import it as `PIL`:

```python
from PIL import Image
```

Check that it works:

```python
import PIL
print(PIL.__version__)
```

This lesson needs Pillow 10.1 or newer.

### A photo to work with

Most examples use a photo stored at `data/photo.jpg`. Put any JPEG photo  
there (a landscape or a flower works well) and run the programs from the  
course folder, so that the path `data/photo.jpg` is correct. The programs  
save their results into the current folder.


## Step 1: Create an image from nothing

We start without any photo. We create a new, empty image and save it.

```python
from PIL import Image

img = Image.new('RGB', (400, 300), 'skyblue')
img.save('blue.png')

print('Image saved')
```

```python
img = Image.new('RGB', (400, 300), 'skyblue')
```

`Image.new` takes three things:

1. the mode: `'RGB'`  
2. the size as a tuple `(width, height)`: 400 pixels wide, 300 pixels high  
3. the background color: a name like `'skyblue'`, or an RGB tuple  
   like `(135, 206, 235)`

```python
img.save('blue.png')
```

`save` writes the image to a file. Pillow looks at the file extension  
(`.png`) to decide the file format.

Open `blue.png` in any image viewer. You will see a light blue rectangle.

### Coloring pixels one by one

Now let us color each pixel ourselves. We make a flag with three  
horizontal stripes: white, blue, and red.

```python
from PIL import Image

width = 300
height = 200

img = Image.new('RGB', (width, height))

for y in range(height):
    for x in range(width):

        if y < height // 3:
            color = (255, 255, 255)   # white
        elif y < 2 * height // 3:
            color = (11, 78, 162)     # blue
        else:
            color = (238, 28, 37)     # red

        img.putpixel((x, y), color)

img.save('tricolor.png')
```

- The outer loop goes over the rows (`y`), the inner loop over the  
  columns (`x`). Together they visit every pixel.  
- `height // 3` is one third of the height. The top third is white,  
  the middle third blue, and the bottom third red.  
- `img.putpixel((x, y), color)` sets the color of one pixel.

These are the stripes of the Slovak flag. (The coat of arms is a bit too  
hard for now. We learn to draw shapes in Step 13.)

**Try it:** Change the program to make vertical stripes instead  
(like the flag of France or Italy). Hint: you only need to change  
which variable the `if` conditions look at.


## Step 2: A color gradient

A gradient is a smooth change from one color to another. This is a nice  
example of computing a color from the position of a pixel.

```python
from PIL import Image

width = 512
height = 256

img = Image.new('RGB', (width, height))

for y in range(height):
    for x in range(width):

        r = x * 255 // (width - 1)    # 0 on the left, 255 on the right
        g = y * 255 // (height - 1)   # 0 at the top, 255 at the bottom
        b = 128

        img.putpixel((x, y), (r, g, b))

img.save('gradient.png')
```

- The red part grows from left to right.  
- The green part grows from top to bottom.  
- The blue part is always the same.

So the top-left corner is dark blue-purple `(0, 0, 128)`, the  
bottom-right corner is a light yellow `(255, 255, 128)`, and everything  
in between blends smoothly.

**Try it:** Make `b` depend on `x` too, for example `b = 255 - r`.  
What changes?


## Step 3: Open an image and look at it

Now we work with a real photo.

```python
from PIL import Image

img = Image.open('data/photo.jpg')

print(f'Format: {img.format}')
print(f'Size:   {img.size}')
print(f'Width:  {img.width}')
print(f'Height: {img.height}')
print(f'Mode:   {img.mode}')

img.show()
```

```
$ python info.py
Format: JPEG
Size:   (640, 427)
Width:  640
Height: 427
Mode:   RGB
```

Your numbers depend on your photo.

- `img.size` is a tuple `(width, height)`.  
- `img.width` and `img.height` give the two numbers separately.  
- `img.show()` opens the image in your system's default image viewer.  
  It is useful for quick checks while you learn.

### Reading one pixel

```python
pixel = img.getpixel((0, 0))
print(pixel)
```

This prints the color of the top-left pixel, for example `(2, 19, 13)`.

**Try it:** Print the color of the pixel in the very center of the photo.  
Hint: use `img.width // 2` and `img.height // 2`.


## Step 4: Save in a different format

Converting an image to another format is just opening it and saving it  
with a different extension.

```python
from pathlib import Path
from PIL import Image

img = Image.open('data/photo.jpg')

img.save('photo.png')
img.save('photo_q90.jpg', quality=90)
img.save('photo_q20.jpg', quality=20)

for name in ['photo.png', 'photo_q90.jpg', 'photo_q20.jpg']:
    size_kb = Path(name).stat().st_size / 1024
    print(f'{name:<15} {size_kb:8.1f} KB')
```

```
$ python convert.py
photo.png          368.6 KB
photo_q90.jpg       47.4 KB
photo_q20.jpg       11.0 KB
```

- **PNG** keeps every pixel exactly. The file is big.  
- **JPEG** throws away small details that the eye hardly notices,  
  so the file is much smaller. The `quality` option goes from 1 to 95.  
  Lower quality means a smaller file but a worse picture.

**Try it:** Open `photo_q20.jpg` and zoom in. Can you see the little  
blocks? These are called *JPEG artifacts*.


## Step 5: Resize an image

```python
from PIL import Image

img = Image.open('data/photo.jpg')
print(f'Original size: {img.size}')

squashed = img.resize((300, 300))
squashed.save('squashed.jpg')

new_width = 300
new_height = round(img.height * new_width / img.width)

resized = img.resize((new_width, new_height))
resized.save('resized.jpg')

print(f'New size: {resized.size}')
```

`resize` takes the new size `(width, height)` and returns a **new** image.  
The original `img` stays unchanged.

Look at `squashed.jpg`: the photo looks stretched or squashed. We forced a  
rectangular photo into a square. To keep the shape correct, we must keep  
the **aspect ratio** (the ratio of width to height). That is what the  
calculation of `new_height` does: if the width becomes half as big, the  
height also becomes half as big.

### An easier way: `thumbnail`

```python
from PIL import Image

img = Image.open('data/photo.jpg')

img.thumbnail((200, 200))
img.save('thumbnail.jpg')

print(img.size)
```

`thumbnail` makes the image fit into a 200 × 200 box and keeps the aspect  
ratio automatically. A landscape photo becomes 200 pixels wide and less  
than 200 pixels high.

> **Watch out:** `thumbnail` is different from `resize`. It does **not**  
> return a new image. It changes `img` itself and returns `None`.  
> So `small = img.thumbnail((200, 200))` is a mistake: `small` would be `None`.


## Step 6: Crop an image

Cropping cuts out a rectangle from the image. We describe the rectangle by  
a tuple of four numbers called a **box**:

```
(left, top, right, bottom)
```

```python
from PIL import Image

img = Image.open('data/photo.jpg')

box = (100, 50, 400, 300)
part = img.crop(box)
part.save('cropped.jpg')

print(part.size)
```

This cuts out the area from `x = 100` to `x = 400` and from `y = 50` to  
`y = 300`. The result is 300 × 250 pixels.

### Crop the center square

A common task is cutting the largest possible square out of the middle of  
a photo, for example for a profile picture.

```python
from PIL import Image

img = Image.open('data/photo.jpg')

side = min(img.width, img.height)

left = (img.width - side) // 2
top = (img.height - side) // 2

square = img.crop((left, top, left + side, top + side))
square.save('square.jpg')

print(square.size)
```

- The side of the square is the shorter of the two dimensions.  
- `left` and `top` are chosen so that the same amount is cut from both  
  sides.

**Try it:** Turn the center-square code into a function  
`crop_square(img)` that returns the square image.


## Step 7: Rotate and flip

```python
from PIL import Image

img = Image.open('data/photo.jpg')

img.rotate(90, expand=True).save('rotated_90.jpg')
img.rotate(30).save('rotated_30.jpg')
img.rotate(30, expand=True, fillcolor='white').save('rotated_30_expand.jpg')

img.transpose(Image.Transpose.FLIP_LEFT_RIGHT).save('mirror.jpg')
img.transpose(Image.Transpose.FLIP_TOP_BOTTOM).save('upside_down.jpg')
```

- `rotate(angle)` turns the image **counterclockwise** by the given number  
  of degrees. Use a negative number to turn clockwise.  
- Without `expand=True`, the image keeps its original size, so the corners  
  of the rotated photo are cut off. Look at `rotated_30.jpg`.  
- With `expand=True`, the image grows so that the whole rotated photo fits.  
  The new empty corners are black, unless we choose another `fillcolor`.  
- `transpose` flips the image, like a mirror.

Notice that we wrote `img.rotate(90, expand=True).save(...)` on one line.  
`rotate` returns a new image, and we call `save` on it right away. This is  
called **method chaining**.


## Step 8: Grayscale and color channels

To make a black-and-white photo, we convert it to mode `L`.

```python
from PIL import Image

img = Image.open('data/photo.jpg')

gray = img.convert('L')
gray.save('gray.jpg')

print(img.getpixel((0, 0)))
print(gray.getpixel((0, 0)))
```

```
(2, 19, 13)
13
```

A color pixel has three numbers. A grayscale pixel has only one: its  
brightness.

### Splitting the channels

An RGB image is really three grayscale images stacked together, one for  
each color. These are called **channels**. We can take them apart and put  
them back together in a different order.

```python
from PIL import Image

img = Image.open('data/photo.jpg')

r, g, b = img.split()

r.save('channel_red.jpg')

swapped = Image.merge('RGB', (b, g, r))
swapped.save('swapped.jpg')
```

- `split()` returns three grayscale images. In `channel_red.jpg`, bright  
  areas are the places with a lot of red.  
- `Image.merge` builds a color image from channels. We swapped red and  
  blue, so red flowers turn blue and the blue sky turns orange-brown.

**Try it:** Try other orders, like `(g, r, b)` or `(b, r, g)`.


## Step 9: Filters

A **filter** changes each pixel based on the pixels around it. Pillow has  
many ready-made filters in the `ImageFilter` module.

```python
from PIL import Image, ImageFilter

img = Image.open('data/photo.jpg')

filters = {
    'blur': ImageFilter.BLUR,
    'contour': ImageFilter.CONTOUR,
    'emboss': ImageFilter.EMBOSS,
    'edges': ImageFilter.FIND_EDGES,
    'sharpen': ImageFilter.SHARPEN,
    'gaussian': ImageFilter.GaussianBlur(radius=8),
}

for name, flt in filters.items():
    result = img.filter(flt)
    result.save(f'filter_{name}.jpg')
    print(f'Saved filter_{name}.jpg')
```

We keep the filters in a dictionary and apply them in a loop. This saves  
us from writing the same three lines six times.

- `CONTOUR` makes the photo look like a pencil drawing.  
- `EMBOSS` makes it look like it is pressed into metal.  
- `FIND_EDGES` shows only the edges, on a black background.  
- `GaussianBlur(radius=8)` is a soft blur. A bigger radius means more blur.

**Try it:** Find the edges of the **grayscale** version of the photo.  
Then apply `ImageFilter.CONTOUR` to `gray`. Which one looks more like a sketch?


## Step 10: Brightness, contrast, and color

The `ImageEnhance` module changes the overall look of a photo.

```python
from PIL import Image, ImageEnhance

img = Image.open('data/photo.jpg')

brighter = ImageEnhance.Brightness(img).enhance(1.5)
brighter.save('brighter.jpg')

darker = ImageEnhance.Brightness(img).enhance(0.5)
darker.save('darker.jpg')

contrast = ImageEnhance.Contrast(img).enhance(2.0)
contrast.save('contrast.jpg')

vivid = ImageEnhance.Color(img).enhance(2.0)
vivid.save('vivid.jpg')

faded = ImageEnhance.Color(img).enhance(0.3)
faded.save('faded.jpg')
```

Every enhancer works the same way: the number `1.0` means *no change*.  
Numbers above 1 make the effect stronger, numbers below 1 make it weaker.  
`Color` with `0.0` gives a grayscale image.


## Step 11: Change pixels yourself — a sepia photo

Filters and enhancers are ready-made. But we can also write our own effect  
by changing every pixel in a loop, just like in Step 1.

A **sepia** photo has a warm, brownish tone, like a very old photograph.  
For each pixel we compute new red, green, and blue values from the old  
ones, using a well-known formula.

```python
from PIL import Image


def sepia_pixel(r, g, b):

    new_r = int(0.393 * r + 0.769 * g + 0.189 * b)
    new_g = int(0.349 * r + 0.686 * g + 0.168 * b)
    new_b = int(0.272 * r + 0.534 * g + 0.131 * b)

    return (min(new_r, 255), min(new_g, 255), min(new_b, 255))


img = Image.open('data/photo.jpg')
img.thumbnail((500, 500))

for y in range(img.height):
    for x in range(img.width):
        r, g, b = img.getpixel((x, y))
        img.putpixel((x, y), sepia_pixel(r, g, b))

img.save('sepia.jpg')
```

- The function `sepia_pixel` takes one color and returns the new color.  
- The formula can produce numbers bigger than 255, which is not allowed.  
  `min(new_r, 255)` keeps the value at 255 at most.  
- We make the photo smaller with `thumbnail` first. Pixel loops in Python  
  are slow: a 12-megapixel photo has 12 million pixels, and the program  
  would take a long time.

**Try it:** Write a function `invert_pixel(r, g, b)` that returns  
`(255 - r, 255 - g, 255 - b)`. Use it instead of `sepia_pixel`. You get a  
photo negative.


## Step 12: Pixelate a photo

Here is a clever trick that needs no loops: we make the photo tiny and then  
make it big again.

```python
from PIL import Image

img = Image.open('data/photo.jpg')

block = 16

small = img.resize((img.width // block, img.height // block))
pixelated = small.resize(img.size, Image.Resampling.NEAREST)

pixelated.save('pixelated.jpg')
```

- First, the photo is made 16 times smaller. Each pixel of `small` now  
  stands for a 16 × 16 block of the original.  
- Then we enlarge it back to the original size. `NEAREST` means: do not  
  blend the pixels smoothly, just copy each one. So every small pixel  
  becomes a 16 × 16 square of one color.

The result looks like a retro video game.

**Try it:** Try `block = 4` and `block = 40`.


## Step 13: Drawing shapes

The `ImageDraw` module lets us draw on an image, like with a pen. Let us  
draw a simple picture of a house.

```python
from PIL import Image, ImageDraw

img = Image.new('RGB', (500, 400), 'lightskyblue')
draw = ImageDraw.Draw(img)

# ground
draw.rectangle((0, 300, 500, 400), fill='forestgreen')

# sun
draw.ellipse((380, 30, 460, 110), fill='gold')

# house wall
draw.rectangle((150, 180, 350, 330), fill='beige', outline='black', width=3)

# roof - a triangle given by its three corners
draw.polygon([(130, 180), (250, 80), (370, 180)], fill='firebrick', outline='black')

# door and window
draw.rectangle((225, 250, 275, 330), fill='saddlebrown')
draw.rectangle((170, 210, 215, 250), fill='lightyellow', outline='black', width=2)

# a line from the sun, like a ray
draw.line((380, 70, 330, 70), fill='gold', width=4)

img.save('house.png')
```

- `ImageDraw.Draw(img)` gives us a drawing object for the image.  
- Rectangles and ellipses are described by a **box**  
  `(left, top, right, bottom)`, just like `crop`. An ellipse is drawn  
  inside its box, so a square box gives a circle.  
- A polygon is described by a list of its corner points.  
- `fill` is the inside color, `outline` the border color, and `width` the  
  border thickness.

The order matters: later shapes are painted **over** earlier ones. That is  
why we draw the ground and the wall first, and the door and window last.

**Try it:** Add a second window, a cloud made of three overlapping white  
ellipses, and a few more sun rays.


## Step 14: Draw a bar chart from data

Drawing becomes really useful when we combine it with data. Let us draw a  
bar chart of city populations. (You know this data from the SQLite lesson.)

```python
from PIL import Image, ImageDraw, ImageFont

cities = [
    ('Bratislava', 432000),
    ('Prague', 1280000),
    ('Budapest', 1759000),
    ('Berlin', 3671000),
    ('Los Angeles', 3971000),
    ('New York', 8550000),
]

width = 700
height = 420
left_margin = 140
bar_height = 40
gap = 20
top = 70

img = Image.new('RGB', (width, height), 'white')
draw = ImageDraw.Draw(img)

title_font = ImageFont.load_default(size=26)
font = ImageFont.load_default(size=16)

draw.text((20, 20), 'City populations', fill='black', font=title_font)

largest = max(population for name, population in cities)
max_bar = width - left_margin - 110

for i, (name, population) in enumerate(cities):

    y = top + i * (bar_height + gap)
    bar_length = population / largest * max_bar

    draw.text((20, y + 10), name, fill='black', font=font)
    draw.rectangle((left_margin, y, left_margin + bar_length, y + bar_height), fill='steelblue')
    draw.text((left_margin + bar_length + 10, y + 10), f'{population:,}', fill='black', font=font)

img.save('chart.png')
```

There are several new things, so let us go through them.

```python
font = ImageFont.load_default(size=16)
```

To write text, we need a font. `load_default` gives us a font that comes  
with Pillow, in the size we ask for. To use another font installed on your  
computer, use `ImageFont.truetype('arial.ttf', 16)` instead.

```python
draw.text((20, 20), 'City populations', fill='black', font=title_font)
```

`draw.text` writes text. The point `(20, 20)` is the top-left corner of  
the text.

```python
largest = max(population for name, population in cities)
bar_length = population / largest * max_bar
```

The longest bar belongs to the largest city and has the length `max_bar`.  
Every other bar is shorter in the same proportion. For example, a city  
with half the population gets a bar half as long.

```python
for i, (name, population) in enumerate(cities):
    y = top + i * (bar_height + gap)
```

`enumerate` gives us the number of each row (`i = 0, 1, 2, ...`), so each  
bar is drawn lower than the one before.

`f'{population:,}'` prints the number with thousands separators:  
`8,550,000`.

**Try it:** Sort the cities so that the biggest is at the top.  
Then color the bar of the biggest city in a different color.


## Step 15: Add a watermark

A **watermark** is semi-transparent text on a photo, often used to show  
who owns it. To get transparency, we draw the text on a separate,  
transparent layer and then put this layer on top of the photo.

```python
from PIL import Image, ImageDraw, ImageFont

photo = Image.open('data/photo.jpg').convert('RGBA')

layer = Image.new('RGBA', photo.size, (0, 0, 0, 0))
draw = ImageDraw.Draw(layer)

text = '© My Photo 2026'
font = ImageFont.load_default(size=photo.width // 15)

left, top, right, bottom = draw.textbbox((0, 0), text, font=font)
text_width = right - left
text_height = bottom - top

margin = 20
x = photo.width - text_width - margin
y = photo.height - text_height - margin * 2

draw.text((x, y), text, font=font, fill=(255, 255, 255, 140))

result = Image.alpha_composite(photo, layer)
result.convert('RGB').save('watermark.jpg')
```

Step by step:

1. We convert the photo to `RGBA` so it can be combined with a  
   transparent layer.  
2. `layer` is a new image of the same size, completely transparent:  
   the color `(0, 0, 0, 0)` has alpha `0`.  
3. `draw.textbbox` tells us how big the text will be. We use it to put the  
   text in the bottom-right corner.  
4. The text color is `(255, 255, 255, 140)`: white, but only about half  
   solid (140 out of 255).  
5. `Image.alpha_composite` puts the layer on top of the photo.  
6. JPEG cannot store transparency, so we convert back to `RGB` before saving.

**Try it:** Put the watermark in the center of the photo, and make it  
less visible (a smaller alpha value).


## Step 16: Process many images at once

Imagine you have 200 holiday photos and you need small versions of all of  
them for a website. Doing it by hand would take hours. With Python, it is a  
few lines.

```python
from pathlib import Path
from PIL import Image

source = Path('data')
target = Path('thumbnails')
target.mkdir(exist_ok=True)

for path in source.glob('*.jpg'):

    with Image.open(path) as img:
        img.thumbnail((300, 300))
        img.save(target / path.name)

    print(f'{path.name} done')
```

- `Path('data')` represents the `data` folder.  
- `mkdir(exist_ok=True)` creates the `thumbnails` folder. If it already  
  exists, nothing happens and there is no error.  
- `source.glob('*.jpg')` finds all files that end with `.jpg`.  
- `target / path.name` builds a path like `thumbnails/photo.jpg`.  
- `with Image.open(path) as img:` closes the file automatically after the  
  block. When we open many files in a loop, this is the safe way.

**Try it:** Change the program so that it also converts every photo to  
grayscale and saves it as PNG. Hint: `path.stem` is the file name without  
the extension.


## Step 17: A pop-art poster

Let us make something more artistic: four copies of the same photo, each  
in different bright colors, arranged in a 2 × 2 grid. This style was made  
famous by pop-art posters in the 1960s.

```python
from PIL import Image, ImageOps

img = Image.open('data/photo.jpg')
img.thumbnail((400, 400))

gray = ImageOps.grayscale(img)
gray = ImageOps.autocontrast(gray)

color_pairs = [
    ('navy', 'yellow'),
    ('darkred', 'cyan'),
    ('darkgreen', 'hotpink'),
    ('purple', 'orange'),
]

w = gray.width
h = gray.height

poster = Image.new('RGB', (w * 2, h * 2))

for i, (dark, light) in enumerate(color_pairs):

    tile = ImageOps.colorize(gray, black=dark, white=light)

    col = i % 2
    row = i // 2

    poster.paste(tile, (col * w, row * h))

poster.save('popart.jpg')
```

- `ImageOps.autocontrast` stretches the brightness so that the darkest  
  part becomes black and the brightest becomes white. This makes the  
  colors stronger.  
- `ImageOps.colorize` paints a grayscale image with two colors: dark  
  areas get the first color, light areas the second.  
- `paste(tile, (x, y))` copies one image into another, with its top-left  
  corner at `(x, y)`.  
- `col = i % 2` and `row = i // 2` turn the numbers 0, 1, 2, 3 into grid  
  positions: (0,0), (1,0), (0,1), (1,1).

**Try it:** Make a 3 × 3 poster with nine color pairs.


## Step 18: ASCII art

Before computers could show pictures, people drew them with letters and  
symbols. We can turn any photo into such **ASCII art**.

The idea: we make the photo small and grayscale. Then we replace each pixel  
with a character. Dark pixels get "heavy" characters like `@`, light pixels  
get "light" characters like `.` or a space.

```python
from PIL import Image

chars = '@%#*+=-:. '

img = Image.open('data/photo.jpg').convert('L')

width = 80
height = round(img.height * width / img.width * 0.5)

img = img.resize((width, height))

lines = []

for y in range(height):

    line = ''

    for x in range(width):
        brightness = img.getpixel((x, y))
        index = brightness * (len(chars) - 1) // 255
        line += chars[index]

    lines.append(line)

art = '\n'.join(lines)
print(art)

with open('ascii_art.txt', 'w') as f:
    f.write(art)
```

- `chars` goes from darkest (`@`) to lightest (space).  
- `brightness` is a number from 0 to 255. The calculation of `index`  
  turns it into a position in `chars`, from 0 to 9.  
- Why `* 0.5` in the height? A character on the screen is about twice as  
  tall as it is wide. Without this, the picture would look stretched.

Make your terminal window wide enough, and you will see your photo made of  
characters.

**Try it:** Reverse the string `chars` with `chars[::-1]`. When does that  
look better: in a terminal with a dark background or a light one?


## Step 19: Find the main colors of a photo

Which colors does a photo mostly consist of? Pillow can reduce a photo to a  
few colors with `quantize`. We then count the pixels of each color and draw  
a color palette.

```python
from PIL import Image, ImageDraw

img = Image.open('data/photo.jpg')
img.thumbnail((200, 200))

reduced = img.quantize(colors=6).convert('RGB')

colors = reduced.getcolors()
colors.sort(reverse=True)

for count, rgb in colors:
    hex_code = '#{:02x}{:02x}{:02x}'.format(*rgb)
    print(f'{hex_code}  {count:6} pixels')

palette = Image.new('RGB', (600, 120))
draw = ImageDraw.Draw(palette)

for i, (count, rgb) in enumerate(colors):
    draw.rectangle((i * 100, 0, i * 100 + 100, 120), fill=rgb)

palette.save('palette.png')
```

```
$ python palette.py
#124945    7728 pixels
#052620    5756 pixels
#012b28    5745 pixels
#dda66c    4671 pixels
#786c47    1838 pixels
#2f291c     862 pixels
```

- `quantize(colors=6)` finds the 6 colors that best represent the photo,  
  and paints every pixel with the closest one.  
- `getcolors()` returns a list of `(count, color)` tuples.  
- Sorting tuples sorts them by their first item, the count. With  
  `reverse=True`, the most common color is first.  
- `'{:02x}'` writes a number as two hexadecimal digits. This gives the  
  color codes used in web design, like `#124945`.

**Try it:** Save `reduced` as an image too and look at it. It is like a  
poster printed with only six inks.


## Step 20: Art from math — the Mandelbrot set

Our last example does not use a photo at all. Every pixel's color comes  
from a calculation. The result is one of the most famous pictures in  
mathematics: the **Mandelbrot set**.

You do not need to understand the mathematics. The idea is:

- each pixel stands for a point in a plane  
- for each point we repeat a simple calculation many times  
- for some points the numbers stay small forever; we color these black  
- for other points the numbers quickly grow huge; we color them by how  
  fast this happened

```python
from PIL import Image

width = 600
height = 400
max_steps = 50

img = Image.new('RGB', (width, height))

for py in range(height):
    for px in range(width):

        # turn the pixel position into a point in the plane
        x0 = -2.5 + px * 3.5 / width
        y0 = -1.0 + py * 2.0 / height

        x = 0.0
        y = 0.0
        steps = 0

        while x * x + y * y <= 4 and steps < max_steps:
            x, y = x * x - y * y + x0, 2 * x * y + y0
            steps += 1

        if steps == max_steps:
            color = (0, 0, 0)
        else:
            color = (steps * 5 % 256, steps * 12 % 256, 150 + steps * 2)

        img.putpixel((px, py), color)

img.save('mandelbrot.png')
print('Done')
```

The program can take a few seconds, because the inner `while` loop runs  
millions of times in total.

The strange, endlessly detailed shape at the border of the black area is  
called a **fractal**. If you zoom in, you keep finding new details forever.

**Try it:** Change the colors in the `else` branch. Then try  
`max_steps = 200`. What happens to the picture and to the running time?


## Common mistakes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ModuleNotFoundError: No module named 'PIL'` | Pillow not installed | `pip install pillow` |
| `FileNotFoundError: ... 'data/photo.jpg'` | The program runs from another folder | Run it from the course folder, or use the full path |
| `OSError: cannot write mode RGBA as JPEG` | JPEG has no transparency | Save as PNG, or use `img.convert('RGB')` first |
| `AttributeError: 'NoneType' object has no attribute 'save'` | `small = img.thumbnail(...)` | `thumbnail` returns `None`; call it, then use `img` |
| The photo looks squashed | `resize` ignored the aspect ratio | Compute the height, or use `thumbnail` |
| The corners are cut off after rotating | `rotate` keeps the original size | Use `expand=True` |
| A phone photo is lying on its side | Phones store the rotation separately (EXIF) | `from PIL import ImageOps` and `img = ImageOps.exif_transpose(img)` |
| The program with a pixel loop runs forever | Too many pixels | Make the image smaller with `thumbnail` first |


## Summary

- An image is a grid of pixels. `(0, 0)` is the **top-left** corner.  
- A color is usually an RGB tuple of three numbers from 0 to 255.  
- `Image.new`, `Image.open`, and `save` create, load, and store images.  
- Most methods (`resize`, `crop`, `rotate`, `convert`, `filter`) return a  
  **new** image. `thumbnail` changes the image itself.  
- A box `(left, top, right, bottom)` describes a rectangle.  
- `ImageFilter`, `ImageEnhance`, and `ImageOps` contain ready-made effects.  
- `getpixel` and `putpixel` let you write your own effects, but loops over  
  pixels are slow, so work on small images.  
- `ImageDraw` draws shapes and text.  
- With `pathlib` and a loop, you can process a whole folder of images.


## Exercises

1. **Your own flag.** Draw the flag of a country of your choice with  
   `ImageDraw`. Choose one with at least three shapes.  
2. **Frame.** Write a function `add_frame(img, size, color)` that returns a  
   new image with a colored border around the photo.  
   Hint: create a bigger image with `Image.new` and `paste` the photo  
   into the middle. (Bonus: look up `ImageOps.expand`.)  
3. **Before and after.** Put the original photo and its grayscale version  
   side by side in one image.  
4. **Photo booth.** Make a strip of four photos placed vertically, each  
   with a different filter from Step 9, and the filter name written under  
   each one.  
5. **Batch watermark.** Combine Steps 15 and 16: add a watermark to every  
   photo in a folder and save the results to a new folder.  
6. **Darkest and brightest.** Using a pixel loop on a small grayscale  
   version of the photo, find the darkest and brightest pixel and print  
   their positions. Then draw a red circle around each of them on the  
   original photo.
