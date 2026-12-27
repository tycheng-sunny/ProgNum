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

## 🌱 Displaying output with `print()`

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

You can change how `print()` separates and ends its output:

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
> **Practical: `sep` and `end`**
>
> Predict the output, then run the code to check.
>
> ```python
> print("A", "B", sep="")
> print("A", end="-")
> print("B")
> ```
>
> <details markdown="block">
> <summary>Show answer</summary>
>
> ```text
> AB
> A-B
> ```
>
> An empty string, `""`, means that nothing is added between the values.
>
> </details>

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