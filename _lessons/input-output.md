---
layout: default
title: Python Input and Ouput
nav_order: 2
description: Display clear results with print and f-strings, and ask the user for information
---

# Python Input and Output
{: .no_toc}

Most programs follow three steps:

1. **Input:** get information
2. **Process:** do something with it
3. **Output:** show the result

You now know how to do basic calculations with Python. In this content, you will learn how to display results clearly and ask the user for information.


## Table of Contents
{: .no_toc}

1. TOC
{:toc}

---

## Displaying with `print()` function

`print()` is one of the most commonly used functions in Python, and you have already been using it throughout the previous tutorials. As its name suggests, it displays information, such as text and the values of variables, on the screen. You can print multiple values in a single call by separating them with commas. By default, Python inserts a space between each value.

Python documentation at: [https://docs.python.org/3/builtins/functions.html#print](https://docs.python.org/3/builtins/functions.html#print)


```python
star = "Sirius"
distance_ly = 8.6

print("Star:", star, "Distance:", distance_ly)
```

Output:

```text
Star: Sirius Distance: 8.6
```

<br>

### 🌷 Arguments in `print()`

An **argument** is a value you give to a function inside its brackets. As well as the values you want to display, `print()` accepts the following optional arguments. If you leave them out, Python uses the default.

| Argument | What it controls | Default |
|:--|:--|:--|
| `sep` | What goes **between** the values | A space, `" "` |
| `end` | What goes **after** the last value | A new line, `"\n"` |
| `file` | **Where** the output goes | The screen |

<br>

#### - `sep` and `end`
You can change how `print()` separates and ends its output. By default, `sep` is a space (`" "`), so Python puts a space between the values. `end` is a new line (`"\n"`), so the next `print()` starts on a new line.

| Setting | What it controls | Normal value |
|:--|:--|:--|
| `sep` | What goes **between** the values | A space |
| `end` | What goes **after** the last value | A new line |

```python
print("2026", "12", "27", sep="-")
print("Loading", end="... ")
print("done")
```

Output:

```text
2026-12-27
Loading... done
```

{: .question }
> **Practice: `sep` and `end`**
>
>
> Write down exactly what this code prints, including any blank lines. Then run it to check. (`\n` means "start a new line; linebreak".)
>
> ```python
> print("Sirius", "Vega", sep=" > ", end=" > ")
> print("Rigel")
> print("A", "B", sep="\n", end="!")
> print("C", "D", sep="", end="\n\n")
> print("E", end="")
> print()
> print("F")
> ```
>
> <details markdown="block">
> <summary>Show answer</summary>
>
> ```text
> Sirius > Vega > Rigel
> A
> B!CD
>
> E
> F
> ```
>
> - `end="!"` replaces the new line, so `CD` continues on the same line as `B!`.
> - `end="\n\n"` gives two new lines: one ends the line and the other leaves a blank line.
> - `print()` only ends the line started by `E`, so there is no blank line before `F`.
>
>
> </details>

<br>

#### - Saving output to a file

In the `print()` function, you can use the `file` argument to write the output to a text file instead of showing it on the screen. 

```python
star = "Sirius"
distance_ly = 8.6

with open("star_log.txt", "w") as log:
    print("Star:", star, file=log)
    print("Distance:", distance_ly, "light years", file=log)
```

Nothing appears below the cell in Jupyter notebook. Instead, Python creates a file called `star_log.txt` in the same folder as your notebook, containing:

```text
Star: Sirius
Distance: 8.6 light years
```

{: .note }
>
> - `open("star_log.txt", "w")` opens the file for writing and creates it if it doesn't exist. See [Opening and reading files](#-opening-and-reading-files) for more details.
> - `"w"` means "write" which overwrites anything already in the file. To add new lines to the end in a file instead, use `"a"` (append). 
> - `as log` gives the opened file a name as a variable, so you can use it in `print()`.
> - `with` closes the file for you when the indented lines finish.

<br>


## More about strings

The output of the `print()` function is always a text (`string`); the function coverts the value to text for display old, and the original variable does not change: a number is still a number in your program. As text is so important for output, this section introduces **strings** in more detail. 

A **string** is a **sequence** of characters. A character can be a letter, a number, a symbol or a space.

<br>

### 🌷 String basics

You can join strings, repeat them, and get one or more characters from them.

<br>

#### - Joining and repeating

```python
print("Alpha" + " " + "Centauri")
print("-" * 10)
```

Output:

```text
Alpha Centauri
----------
```

<br>

#### - Getting a specific character from a string

Each character has a position in a **sequence**, called its **index**. In Python, the index starts counting at **0**, not 1. If negative numbers are present, it count from the end. For example: 

| Character | S | i | r | i | u | s |
|:--|:--|:--|:--|:--|:--|:--|
| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

{: .note }
**What is a sequence?** A sequence is a group of items kept in order, where each item has a numbered position. A string is a sequence of characters. Later, you will learn about other sequences, such as **lists** and **tuples**, which use indexes in the same way.

To get a specific character, write its index in square brackets after the variable name:


```python
star = "Sirius"

print(star[0])     # first character
print(star[2])     # third character
print(star[-1])    # last character
```

Output:

```text
S
r
s
```

<br>

#### - Getting part of a string

To get several characters from a string, use `[start:stop]`. This is called **slicing**. The character at `start` is included, but the one at `stop` is **not**: 

```python
date = "2026-12-28"

print(date[0:4])
print(date[5:7])
print(date[8:])    # from index 8 to the end
```

Output:

```text
2026
12
28
```

If you leave out `start`, Python begins at the first character, so `date[:4]` also gives `2026`.

{: .note }
Slicing works the same way for all sequences, such as lists and tuples, which will be introduced next week. 

<br>

You can add a third number to a slice, called the **step**: `[start:stop:step]` in **slicing**. It tells Python how many positions to move each time.

```python
letters = "abcdefghijk"

print(letters[1:10:2])
```

Output:

```text
bdfhj
```


<br> 

### 🌷 String methods

A **method** is a function that belongs to a value. Write it after the value, with a dot. In most of these examples, we use the string `name = "alphA Centauri"`:

| Method | What it does | Example | Result |
|:--|:--|:--|:--|
| `.upper()` | Makes all letters capital | `name.upper()` | `"ALPHA CENTAURI"` |
| `.lower()` | Makes all letters small | `name.lower()` | `"alpha centauri"` |
| `.title()` | Starts each word with a capital and makes the other letters small | `name.title()` | `"Alpha Centauri"` |
| `.strip()` | Removes spaces and new lines from both ends | `" Vega ".strip()` | `"Vega"` |
| `.replace()` | Replaces some text | `name.replace("alphA", "Proxima")` | `"Proxima Centauri"` |
| `.count()` | Counts how many times some text appears | `name.count("a")` | `2` |
| `.find()` | Gives the index where some text starts, or `-1` if it isn't there | `name.find("C")` | `6` |
| `.startswith()` | Checks how the string begins | `name.startswith("alpha")` | `False` |

{: .note}
Python treats `A` and `a` as different characters. Thus, `name.count("a")` gives `2`, not `3`, and `name.startswith("alpha")` gives `False`.

{: .tip }
To compare text without worrying about capitals, it could be useful to change text into small letters first: `"Vega".lower() == "vega"` gives `True`.

<br>

## f-strings formatting

An **f-string** (short for *formatted string*) lets you put variables directly into text.  It is very useful for displaying results in the format you want. Write `f` before the opening quote, and put each variable in curly brackets `{ }`. 


```python
star = "Sirius"
magnitude = -1.46

print(f"{star} has a magnitude of {magnitude}")
```

Output:

```text
Sirius has a magnitude of -1.46
```

You can also do a calculation inside the brackets:

```python
distance_ly = 8.6
print(f"Distance: {distance_ly / 3.26} pc")
```

Output:

```text
Distance: 2.638036809815951 pc
```

<br>

### 🌷 Formatting numbers with f-strings

Calculations often give more digits than you need, to control how a number is displayed, add a colon and a **format code** after the variable name. For example: 

```python
print(f"{distance_pc:.2f}")
```

Output:

```text
2.64
```

Formatting just rounds the number for **display only**. The variable still keeps its full value, so your later calculations stay accurate.

<br>

#### - The format code

The general pattern is:

```text
{variable:width.precision type}
```

Write it **without spaces**, such as `{distance_pc:10.3f}`. For example: 

| Part | In `10.3f` | Meaning |
|:--|:--|:--|
| Width | `10` | Use at least 10 characters in total |
| Precision | `.3` | Show 3 digits after the decimal point |
| Type | `f` | Show a normal decimal number |

```python
print(f"Distance: {distance_pc} pc")          # no format code
print(f"Distance: {distance_pc:.3f} pc")      # precision only
print(f"Distance: {distance_pc:10.3f} pc")    # width and precision
```

Output:

```text
Distance: 2.638036809815951 pc
Distance: 2.638 pc
Distance:      2.638 pc
```

For the full list of codes, see the [Python documentation](https://docs.python.org/3/library/string.html#format-string-syntax). In the following subsections, we will introduce some commonly used codes. 

<br>

#### - Choosing the type and precision

Here uses example `x = 1234.5678`:

| Type | What it shows | Example | Output |
|:--|:--|:--|:--|
| `f` | Normal decimal number | `f"{x:.2f}"` | `1234.57` |
| `e` | Scientific notation | `f"{x:.2e}"` | `1.23e+03` |
| `g` | Normal or scientific notation, depending on the size | `f"{x:.3g}"` | `1.23e+03` |
| `%` | Percentage (multiplies by 100) | `f"{0.456:.1%}"` | `45.6%` |
| `d` | Integer | `f"{7:02d}"` | `07` |
| None | All the digits needed | `f"{x}"` | `1234.5678` |

- **Scientific notation** is useful for very large and very small numbers. `1.23e+03` means $1.23\times10^3$.
- **For `f`, `e` and `%`,** the precision is the number of digits after the decimal point. 
- **For `g`,** it is the total number of significant figures.
- If a precision is not given, the `f`, `e`, `%`, and `g` types use **6**. For example, `f"{x:f}"` gives `1234.567800`.
- **`02d`** adds a zero in front if needed, to make at least 2 digits. This is useful for times and dates.

You can also add these before the precision:

| Symbol | What it does | Example | Output |
|:--|:--|:--|:--|
| `,` | Adds commas to large numbers | `f"{x:,.1f}"` | `1,234.6` |
| `+` | Always shows the sign | `f"{4.5:+.1f}"` | `+4.5` |

{: .warning }
These codes only work with numbers. `f"{'8.6':.2f}"` gives a `ValueError`, because `'8.6'` is a string. Convert it with `float()` first.

<br>

#### - Choosing the width and alignment

The width adds spaces to fill the total number of characters. The `|` symbols below are only there to help you see them:

```python
print(f"|{distance_pc:10.3f}|")     # numbers align right by default when width is specified
print(f"|{distance_pc:>10.3f}|")    # align right (enforced)
print(f"|{distance_pc:<10.3f}|")    # align left
print(f"|{distance_pc:^11.3f}|")    # centre
```

Output:

```text
|     2.638|
|     2.638|
|2.638     |
|   2.638   |
```

{: .note}
- If the number is longer than the width, Python shows the whole number and does not cut it off.

<br> 

All text aligns **left** by default. Use `<`, `>` and `^` to choose the alignment yourself, which makes it easy to line up a table:

```python
print(f"{'Star':<10}{'Magnitude':>10}{'Distance (pc)':>15}")
print(f"{'Sirius':<10}{-1.46:>10.2f}{8.6 / 3.26:>15.2f}")
print(f"{'Vega':<10}{0.03:>10.2f}{25 / 3.26:>15.2f}")
```

Output:

```text
Star       Magnitude  Distance (pc)
Sirius         -1.46           2.64
Vega            0.03           7.67
```

<br> 

### 🌷 Backslash and escape characters

A backslash `\` changes the meaning of the character after it. It has two uses:

1. **To use a special character as normal text.** For example, a double quote ends a string that started with a double quote. To use a character like this as normal text, put a backslash `\` before it, such as `\"`.

2. **To give a normal letter a special meaning.** For example, `n` is just a letter, but `\n` means starting a new line.

These combinations are called **escape characters**:

| Code | What it gives |
|:--|:--|
| `\n` | A new line |
| `\t` | A tab (a wide space) |
| `\"` | A double quote |
| `\'` | A single quote |
| `\\` | A backslash |

```python
print("The star is called \"Sirius\"")
print("Star:\tSirius\nType:\tA1")
```

Output:

```text
The star is called "Sirius"
Star:	Sirius
Type:	A1
```

{: .note }
An escape character counts as **one** character, even though you type two: `len("\n")` gives `1`.

<br>

#### - Raw strings

A **raw string** keeps your text exactly as you typed it. In this case, Python does not treat `\` as a special character, so `\n` does not start a new line. To create one, put `r` before starting a quote: `r"C:\new\table.txt"`.

One common example is folder paths. Windows uses backslashes `\` in its paths, while macOS and Linux use forward slashes `/`. In Windows, this backslashes feature can cause problems in a Python program, because Python may read them as escape characters. For example, `\n` and `\t` in `C:\new\table.txt` is read as a new line and a tab, then output: 

```python
print("C:\new\table.txt")
```

Output:

```text
C:
ew	able.txt
```

Change this to a raw string by add `r` before the quote: 


```python
print(r"C:\new\table.txt")
```

Output:

```text
C:\new\table.txt
```

<br>

{: .note }
> **Raw strings** are useful for writing **mathematical symbols in plots**, which you will learn later in the course. The plotting library, `matplotlib`, uses **LaTeX** codes to write symbols. Each code starts with a backslash, so using a raw string ensures that the symbols display correctly. For example: 
>
> | You type | Symbol in the plot | Often used for |
> |:--|:--|:--|
> | `r"$\nu$"` | ν | Frequency |
> | `r"$\theta$"` | θ | Angle |
> | `r"$\lambda$"` | λ | Wavelength |
>
> Without the `r`, Python reads the `\n` in `\nu` as a new line and the `\t` in `\theta` as a tab.

<br>

## Getting input from the user

`input()` displays a message, waits for the user to type something and press `Enter`, then gives back what they typed:

```python
name = input("Star name: ")
print(f"You chose {name}")
```

If the user types `Vega`:

```text
Star name: Vega
You chose Vega
```

{: .note }
In Jupyter, a box appears for your answer. The cell shows `[*]` and other cells will not run until you press `Enter`.

### Input is always a string

This is the most important thing to remember about `input()`. Even if the user types a number, Python stores it as text:

```python
images = input("Number of images: ")
print(type(images))
print(images * 2)
```

If the user types `5`:

```text
Number of images: 5
<class 'str'>
55
```

Multiplying a string by 2 repeats it, so the result is `55`, not `10`.

### Converting input to a number

Use `int()` for whole numbers and `float()` for decimal numbers:

```python
images = int(input("Number of images: "))
print(images * 2)
```

If the user types `5`:

```text
Number of images: 5
10
```

Python works from the inside out: `input()` gets the text, then `int()` converts it.

{: .tip }
If the user might type a decimal number, use `float()`. It accepts both `5` and `2.5`, but `int()` gives an error for `2.5`.

## 🔧 Putting it together

This program uses all three steps:

```python
# Input
images = int(input("Number of images: "))
exposure_s = float(input("Exposure time in seconds: "))

# Process
total_min = images * exposure_s / 60

# Output
print(f"Total time: {total_min:.1f} minutes")
```

If the user types `10` and `30`:

```text
Number of images: 10
Exposure time in seconds: 30
Total time: 5.0 minutes
```

Include the unit in your question, so the user knows what to type.


## 🌱 Opening and reading files

Programs often get their data from files instead of asking the user to type it. Use `open()` to open a file:

```python
with open("stars.txt", "r") as file:
    content = file.read()
```

| Part | What it does |
|:--|:--|
| `open("stars.txt", "r")` | Opens the file. `"r"` means "read" |
| `as file` | Gives the open file a name, so you can use it |
| Indented line | Runs while the file is open |
| `with` | Closes the file for you at the end |

The second value is called the **mode**:

| Mode | Meaning | If the file already exists | If it doesn't exist |
|:--|:--|:--|:--|
| `"r"` | Read (the default) | Opens it | Gives an error |
| `"w"` | Write | **Deletes its contents** | Creates it |
| `"a"` | Append | Adds to the end | Creates it |

### Create a file

First, create a file to practise with:

```python
with open("stars.txt", "w") as file:
    print("Sirius", file=file)
    print("8.6", file=file)
```

This creates `stars.txt` in the same folder as your notebook.

### Read the whole file

`read()` gives you everything in the file as **one string**:

```python
with open("stars.txt", "r") as file:
    content = file.read()

print(content)
```

Output:

```text
Sirius
8.6
```

You can still use `content` after the file is closed, because it is stored in a variable.

### Read one line at a time

Each time you use `readline()`, it gives you the next line:

```python
with open("stars.txt", "r") as file:
    star = file.readline().strip()
    distance_ly = float(file.readline())

print(f"{star} is {distance_ly / 3.26:.2f} parsecs away")
```

Output:

```text
Sirius is 2.64 parsecs away
```

- Everything you read from a text file is a **string**, just like `input()`. Use `int()` or `float()` to convert numbers.
- Each line ends with a hidden new line character, `\n`. `.strip()` removes it, along with any spaces at the start and end.

### Add to a file

Use `"a"` to add text without deleting what is already there:

```python
with open("stars.txt", "a") as file:
    print("A1", file=file)
```

{: .warning }
Check the mode before you run the cell. Opening a data file with `"w"` deletes its contents immediately, even if you don't write anything.

### Common errors

| Error | Likely cause | How to fix it |
|:--|:--|:--|
| `FileNotFoundError` | The name is wrong, or the file is in another folder | Check the spelling and put the file next to your notebook |
| `ValueError: I/O operation on closed file` | You used the file after the `with` block | Indent the line so that it is inside the block |
| `UnsupportedOperation: not writable` | You opened the file with `"r"` and tried to write | Use `"w"` or `"a"` |

{: .question }
> **Practical: Complete an observation file**
>
> 1. Create a file called `observation.txt` containing these three lines:
>
>    ```text
>    Vega
>    20
>    30
>    ```
>
>    They are the star's name, the number of images and the exposure time in seconds.
> 2. Read the three values from the file into variables with clear names.
> 3. Calculate the total time in minutes.
> 4. Add this line to the **end** of the file: `Total time: 10.0 minutes`
> 5. Read the whole file and print it to check.
>
> <details markdown="block">
> <summary>Show answer</summary>
>
> ```python
> with open("observation.txt", "w") as file:
>     print("Vega", file=file)
>     print(20, file=file)
>     print(30, file=file)
>
> with open("observation.txt", "r") as file:
>     star = file.readline().strip()
>     images = int(file.readline())
>     exposure_s = float(file.readline())
>
> total_min = images * exposure_s / 60
>
> with open("observation.txt", "a") as file:
>     print(f"Total time: {total_min:.1f} minutes", file=file)
>
> with open("observation.txt", "r") as file:
>     print(file.read())
> ```
>
> </details>


## 🔧 Common errors

| Problem | Likely cause | How to fix it |
|:--|:--|:--|
| `ValueError: invalid literal for int()` | The user typed text or a decimal number | Type a whole number, or use `float()` |
| `ValueError: could not convert string to float` | The text isn't a number, or has a comma, such as `8,6` | Use a decimal point: `8.6` |
| `TypeError` in a calculation | The input is still a string | Convert it with `int()` or `float()` |
| `{star}` appears in the output | The `f` is missing | Write `f"..."` |
| The cell stays at `[*]` | It is waiting for input | Type an answer and press `Enter`, or interrupt the kernel |

## ✏️ Try it yourself

### 1. Predict the output

```python
x = "3"
y = "4"
print(x + y)
print(int(x) + int(y))
```

<details markdown="block">
<summary>Show answer</summary>

```text
34
7
```

`x` and `y` are strings, so `+` joins them. After converting them to integers, `+` adds them.

</details>

### 2. Distance converter

Ask the user for a star's name and its distance in light years. Print the distance in parsecs, with two decimal places. (1 parsec = 3.26 light years)

<details markdown="block">
<summary>Show answer</summary>

```python
star = input("Star name: ")
distance_ly = float(input("Distance in light years: "))

distance_pc = distance_ly / 3.26
print(f"{star} is {distance_pc:.2f} parsecs away")
```

For `Vega` and `25`, the last line is:

```text
Vega is 7.67 parsecs away
```

</details>

### 3. Make a table

Print this table using f-strings. The distances are 1.524 au for Mars and 5.203 au for Jupiter.

```text
Planet      Distance (au)
Mars                 1.52
Jupiter              5.20
```

Hint: the columns are 10 and 15 characters wide.

<details markdown="block">
<summary>Show answer</summary>

```python
print(f"{'Planet':<10}{'Distance (au)':>15}")
print(f"{'Mars':<10}{1.524:>15.2f}")
print(f"{'Jupiter':<10}{5.203:>15.2f}")
```

</details>