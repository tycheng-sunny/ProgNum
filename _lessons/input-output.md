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

## 🌱 Displaying output with `print()` function

`print()` is one of the most commonly used functions in Python, and you have already been using it throughout the previous tutorials. As its name suggests, it displays information, such as text and the values of variables, on the screen. You can print multiple values in a single call by separating them with commas. By default, Python inserts a space between each value.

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

### - `sep` and `end`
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

### Saving output to a file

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

## 🌱 Combining text and variables with f-strings

An **f-string** lets you put variables directly into text. Write `f` before the opening quote, and put each variable in curly brackets `{ }`:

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

The answer is correct, but it has far too many digits. The next section shows how to fix this.

{: .warning }
Don't forget the `f`. Without it, Python prints the brackets and the variable name instead of the value.

## 🌱 Formatting numbers

Add a colon and a **format code** after the variable name:

```python
distance_pc = 8.6 / 3.26
print(f"{distance_pc:.2f}")
```

Output:

```text
2.64
```

Here, `.2` means two decimal places and `f` means a normal decimal number. These are the most useful codes:

| Code | Meaning | Example | Output |
|:--|:--|:--|:--|
| `.2f` | 2 decimal places | `f"{2.638:.2f}"` | `2.64` |
| `.0f` | No decimal places | `f"{2.638:.0f}"` | `3` |
| `.2e` | Scientific notation | `f"{1.989e30:.2e}"` | `1.99e+30` |
| `,` | Commas in large numbers | `f"{149600000:,}"` | `149,600,000` |
| `.1%` | Percentage | `f"{0.456:.1%}"` | `45.6%` |

Scientific notation is very useful in astronomy. For example, `1.99e+30` means 1.99 × 10³⁰, the mass of the Sun in kilograms.

{: .note }
Formatting only changes how a number is **displayed**. The variable keeps its full value.

### Lining up columns

A number after the colon sets the **width**. Use `<` to align left and `>` to align right:

```python
print(f"{'Star':<10}{'Magnitude':>10}")
print(f"{'Sirius':<10}{-1.46:>10.2f}")
print(f"{'Vega':<10}{0.03:>10.2f}")
```

Output:

```text
Star       Magnitude
Sirius         -1.46
Vega            0.03
```

In `>10.2f`, the value is aligned right in a space 10 characters wide, with 2 decimal places.

## 🌱 Special characters and longer text

Some characters are written with a backslash, `\`:

| Code | What it gives |
|:--|:--|
| `\n` | A new line |
| `\t` | A tab |
| `\"` | A double quote inside double quotes |
| `\\` | A backslash |

```python
print("Star:\tSirius\nType:\tA1")
```

Output:

```text
Star:	Sirius
Type:	A1
```

For text over several lines, use triple quotes:

```python
print("""Observing log
Target: Sirius
Sky: clear""")
```

Output:

```text
Observing log
Target: Sirius
Sky: clear
```

{: .tip }
Windows folder paths contain backslashes, so `"C:\new"` is read as containing a new line. Put `r` before the quotes to turn this off: `r"C:\new"`.

## 🌱 Getting input from the user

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