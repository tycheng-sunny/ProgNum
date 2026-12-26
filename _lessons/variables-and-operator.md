---
layout: default
title: Variables and Operators
nav_order: 1
description: Create variables, choose good names and understand basic data types
---

# Variables and Operators
{: .no_toc}


## Table of Contents
{: .no_toc}

1. TOC
{:toc}

---

## Python variables
<br>
**Variables** are named entities in a program that store values. In Python, a variable is a name that refers to a value. 

<br>

### ☀️ Naming variables

When choosing a variable name, it is good practice to use a name that describes the value it represents, or a symbol that corresponds to a physical quantity in a mathematical or scientific formula. The choice is yours, but Python has a few naming rules that you must follow: 

- A variable name must start with a letter or an underscore (`_`).
- A variable name cannot start with a number.
- A variable name can only contain letters (`A–Z`, `a–z`), numbers (`0–9`), and underscores (`_`).
- Variable names are case-sensitive. For example, `Sunmass`, `sunmass`, and `SunMass` are treated as three different variables.
- A variable name cannot be a **Python keyword** (a reserved word with a special meaning in Python), such as `if`, `for`, `while`, or `class`. 
- A variable name better not be a **Python build-in function**, such as `print`, `type` and `sum`. Python allows it, but the original function then stops working. 

For readability, it is recommended to use lowercase letters for variable names. If a name consists of multiple words, separate them with underscores (`_`). For example: `mass`, `sun_mass`, `orbital_period`, `stellar_temperature`, `flux_n4000`. 

For scientific calculations, it is also common to use single-letter variable names corresponding to conventional mathematical or physical quantities, such as `m` for mass, `r` for radius, or `t` for time. Either approach is fine, as long as your variable names are clear and meaningful for not only you but also other potential readers. 

<br>

### ☀️ Assign values to variables

A value is assigned to a variable using the equals sign (`=`), known as the **assignment operator**. In Python, `=` does not mean "is equal to" as it does in maths.  It means "work out the expression/values on the right-hand side, then give it the name on the left".  

If checking whether two values are equal, use `==` in Python. 

```python
sun_mass = 1.989e30
unvierse_age = 1.38e10
```

<br>

### ☀️ Update a variable

In Python, to change the value a variable represents is easy -- simply assigning a new value to the same name to replace the old value. 

```python
stars_observed = 10
stars_observed = stars_observed + 5
print(stars_observed)
```

Output:

```text
15
```

`stars_observed = stars_observed + 5` would make no sense in maths. In Python, the code runs from top to bottom, one line at a time. The first line sets `stars_observed` to `10`, so the second line can be read as `stars_observed = 10 + 5`. Python works out the right-hand side first, then stores the result, `15`, as the new value of `stars_observed`.

<br>

{: .question }
> **Practice: Follow the chain**
>
> Work out the final values of `a`, `b` and `c` without running the code.
>
> ```python
> a = 2
> b = a
> a = a + 3
> c = a + b
> b = c - 1
> a = b
>
> print(a, b, c)
> ```
>
> <details markdown="block">
> <summary>Show answer</summary>
>
> | Line | `a` | `b` | `c` |
> |:--|:--|:--|:--|
> | `a = 2` | **2** | | |
> | `b = a` | 2 | **2** | |
> | `a = a + 3` | **5** | 2 | |
> | `c = a + b` | 5 | 2 | **7** |
> | `b = c - 1` | 5 | **6** | 7 |
> | `a = b` | **6** | 6 | 7 |
>
> It prints `6 6 7`.
>
> </details>


<br>

### ☀️ Variables data type

A variable can hold text, a number, a true/false value and more. Each kind of value has its own **data type**, and Python works out the type automatically when you create the variable. The most common types are listed below, but Python also allows users to create their own.

| Data type | Name in Python | What it stores | Example |
|:--|:--|:--|:--|
| Integer | `int` | Integer numbers | `planets = 8` |
| Float | `float` | Decimal numbers | `magnitude = -1.46` |
| Complex | `complex` | Numbers with a real and an imaginary part | `z = 2 + 3j` |
| String | `str` | Text, in quotes | `star = "Sirius"` |
| Boolean | `bool` | `True` or `False` | `is_visible = True` |
| List | `list` | Several values in order, which you can change | `magnitudes = [-1.46, 0.03, 0.76]` |
| Tuple | `tuple` | Several values in order, which you cannot change | `position = (6.75, -16.72)` |
| Dictionary | `dict` | Pairs of names (keys) and values | `vega = {"magnitude": 0.03, "distance_ly": 25}` |
| None | `NoneType` | No value | `result = None` |

<br>

{: .question }
>
> **Practice: Check the data types of variables**
>
> In a new cell in your Jupyter notebook, create a few variables. Then use `type()` to check their data types.
>
> For example:
>
> ```python
> planets = 8
> magnitude = -1.46
> z = 2 + 3j
>
> print(type(planets))
> print(type(magnitude))
> print(type(z))
> print(type("8"))
> ```
>
> <details markdown="block">
> <summary>Show answer</summary>
> Output:
>
> ```text
> <class 'int'>
> <class 'float'>
> <class 'complex'>
> <class 'str'>
> ```
>
> Note that putting quotes around a value makes it a string (`str`). So `8` is a number, but `"8"` is text.
> You can convert between types with `int()`, `float()` and `str()`. Give it a try!
>
> </details>


<br> 

#### - Integer (`int`)

An **integer** is a whole number. It can be positive, negative or zero. Use integers for things you count, such as planets or observations. 

```python
planets = 8
temperature = -270
population = 1_000_000

print(planets, temperature, population)
print(type(planets), type(temperature), type(population))
```

Output:

```text
8 -270 1000000
<class 'int'> <class 'int'> <class 'int'>
```

{: .warning }
> - In Python, you can use underscores (`_`) to make large numbers easier to read, but don't use commas.
> - `int()` does not round to the nearest whole number. It removes the decimal part, so `int(4.9)` gives `4`. Use `round()` to round a number.

<br> 

#### - Float (`float`)

A **float** (short for *floating-point number*) is a number with a decimal point. Use floats for things you measure, such as distances, masses and magnitudes. In Python, any number written with a decimal point is automatically a float, even if the decimal part is zero. For example, `25` is an integer, but `25.0` is a float.

```python
magnitude = -1.46
distance_km = 1.496e8

print(magnitude)
print(distance_km)
print(6 / 2)
```

Output:

```text
-1.46
149600000.0
3.0
```

{: .note }
> - `1.496e8` is **scientific notation** and means $1.496 \times 10^8$. It is useful for the very large and very small numbers in astronomy.
> - Dividing with `/` always gives a float, even when the answer is a whole number. For example, `6 / 2` gives `3.0`.
> - Computers store most decimal numbers as very close approximations. This is why `0.1 + 0.2` gives `0.30000000000000004`. It is not a mistake in your code. Use `round()` to display a tidier result.

<br> 

#### - Complex (`complex`)

A **complex number** has a real part and an imaginary part. Python uses `j` for the imaginary unit, where maths usually uses `i`. For a complex number, `abs()` (i.e. take absolute value) gives its size (modulus). You will not use complex numbers often in this course, but they are used in areas such as radio astronomy and signal processing.

```python
z = 2 + 3j

print(z.real)
print(z.imag)
print(abs(3 + 4j))
```

Output:

```text
2.0
3.0
5.0
```

<br> 

#### - String (`str`)

A **string** is text. Put it inside single or double quotes. Both work, but keep it consistent throughout your program.

```python
star = "Sirius"
constellation = 'Canis Major'

print(star + " is in " + constellation)
print(len(constellation))
print(star.upper())
print(constellation.lower())
```

Output:

```text
Sirius is in Canis Major
11
SIRIUS
canis major
```


{: .note }
> - `+` joins strings together.
> - `len()` counts the characters, including spaces.
> - `.upper()` and `.lower()` gives a copy in capital letters and in lower letters, respectively. 



<br> 

#### - Boolean (`bool`)

A **Boolean** has only two possible values: `True` (1) or `False` (0). Comparisons give you a Boolean:

```python
magnitude = 4.5
is_visible = magnitude < 6

print(is_visible)
print(type(is_visible))
```

Output:

```text
True
<class 'bool'>
```

You can combine Booleans with `and`, `or` and `not`:

```python
is_night = True
is_cloudy = False

print(is_night and is_cloudy)    # True only if both are True
print(is_night or is_cloudy)     # True if at least one is True
print(not is_cloudy)             # the opposite
```

Output:

```text
False
True
True
```

{: .warning }
> - Write `True` and `False` with a capital letter and no quotes. `true` gives a `NameError`, and `"True"` is a string.


{: .question }
> Read the code before running it. What are the outputs and what type is each result? Use `type()` to check your answers.
>
> ```python
> a = 10
> b = 2.5
> c = "10"
>
> print(a * b)
> print(c + "5")
> print(a > b)
> ```
>
> <details markdown="block">
> <summary>Show answer</summary>
>
> - `a * b` is `25.0`, a `float`
> - `c + "5"` is `105`, a `str`, because `+` joins the two strings
> - `a > b` is `True`, a `bool`
>
> </details>


<br>

## Python Operators
Python provides several types of operators that allow you to perform calculations, compare values, and manipulate data. Operators are fundamental to writing Python expressions and building programs.

In this tutorial, we will explore the main categories of Python operators, including:

- **Arithmetic operators:** perform calculations, such as addition, subtraction, multiplication, division and powers.
- **Assignment operators:** assign values to variables and update their values.
- **Comparison operators:** compare two values and return a Boolean result (`True` or `False`).
- **Logical operators:** combine or reverse conditions using `and`, `or` and `not`.
- **Membership operators:** check whether a value is inside a string, or other collection, using `in` and `not in`.
- **Identity operators:** check whether two variables refer to the same object, using `is` and `is not`.

### 🌱 Arithmetic operators

Arithmetic operators do calculations with numbers. In the following examples on the table, we use `x = 7` and `y = 2`:

| Operator | Name | What it does | Example | Result |
|:--|:--|:--|:--|:--|
| `+` | Addition | Adds two values | `x + y` | `9` |
| `-` | Subtraction | Subtracts the right value from the left | `x - y` | `5` |
| `*` | Multiplication | Multiplies two values | `x * y` | `14` |
| `/` | Division | Divides; always gives a float | `x / y` | `3.5` |
| `//` | Floor division | Divides, then rounds down | `x // y` | `3` |
| `%` | Modulo | Gives the remainder after division | `x % y` | `1` |
| `**` | Exponent | Raises to a power | `x ** y` | `49` |

<br>

#### - Floor division: `//`

Floor division always rounds **down**. The result is an integer if both numbers are integers, and a float if either one is a float.

```python
print(9 // 2)
print(9.0 // 2)
print(-11 // 3)
```

Output:

```text
4
4.0
-4
```

<br>

#### - Modulo: `%`

The modulo operator gives the **remainder**. It has nothing to do with percentages. If the remainder is `0`, it means that the number is divided exactly by the divider. This is very useful operator in building algorithm. 

```python
print(10 % 5)    # divides exactly
print(10 % 3)    # remainder of 1
print(17 % 2)    # an odd number gives 1
```

Output:

```text
0
1
1
```

<br>

{: .question }
> 
> Convert 500 minutes into hours and remaining minutes.
>
> <details markdown="block">
> <summary>Show answer</summary>
> 
> ```python
> total_minutes = 500
> hours = total_minutes // 60
> minutes = total_minutes % 60
>
> print(hours, "hours and", minutes, "minutes")
> ```
>
> Output:
>
> ```text
> 8 hours and 20 minutes
> ```
>
> </details>

<br>

#### - Powers: `**`

```python
print(3 ** 2)      # 3 squared
print(9 ** 0.5)    # square root of 9
print(10 ** -2)    # 10 to the power of -2
```

Output:

```text
9
3.0
0.01
```

{: .warning }
Use `**` for powers, not `^`. In Python, `^` does something different and may give a wrong answer without an error.

#### - Order of operations

Python calculates in this order:

1. Brackets `( )`
2. Powers `**`
3. Multiplication and division `*`, `/`, `//`, `%`
4. Addition and subtraction `+`, `-`

Operators in groups 3 and 4 are worked out from left to right.

```python
print(2 + 3 * 4)
print((2 + 3) * 4)
print(12 / 2 * 3)
print(12 / (2 * 3))
```

Output:

```text
14
20
18.0
2.0
```

{: .tip }
If you are not sure about the order, add brackets. They also make your code easier to read.

{: .question }
> **Practical: Using operators**
>
> 1. Predict the results of `2 * 3 ** 2`, `(2 * 3) ** 2`, `17 // 5` and `17 % 5`. Then check them in your notebook.
> 2. Use `%` to check whether 2028 divides exactly by 4.
> 3. An observation lasts 10,000 seconds. Use `//` and `%` to change this into hours, minutes and seconds.
> 4. What happens if you run `5 / 0`?
>
> <details markdown="block">
> <summary>Show


## 🌱 Expressions and statements

An **expression** is a piece of code that gives a value, such as `8.6 / 3.26`. A **statement** is a complete instruction, and it often contains expressions.

| Code | What it is | What happens |
|:--|:--|:--|
| `2 + 3` | Expression | Gives the value 5 |
| `x = 2 + 3` | Assignment statement | Stores 5 as `x` and displays nothing |
| `import math` | Import statement | Loads the `math` module |

Python runs statements from top to bottom, usually with one on each line. Anything after `#` is a **comment**: a note for people, which Python ignores.

{: .note }
In Jupyter, if the last line of a cell is an expression, its value is displayed automatically. In other places, use `print()`.




## ✏️ Try it yourself

### 1. Predict the output

Read the code before running it. What should the output be?

```python
a = 5
b = a
a = 7
print(a, b)
```

<details markdown="block">
<summary>Show answer</summary>

```text
7 5
```

`b` was given the value 5. Changing `a` later does not affect it.

</details>

### 2. Describe a planet

Create three variables for Mars: its name, its number of moons (2) and its average distance from the Sun (1.52 au). Print them, then check the type of each one.

<details markdown="block">
<summary>Show answer</summary>

```python
planet = "Mars"
moons = 2
distance_au = 1.52

print(planet, moons, distance_au)
print(type(planet), type(moons), type(distance_au))
```

Output:

```text
Mars 2 1.52
<class 'str'> <class 'int'> <class 'float'>
```

</details>

### 3. Find the mistakes

This code has two mistakes. Can you fix them?

```python
light speed = 299792.458
print(Light_speed)
```

<details markdown="block">
<summary>Show answer</summary>

The first name contains a space, and the second uses a capital `L`.

```python
light_speed = 299792.458
print(light_speed)
```

Output:

```text
299792.458
```

</details>

### 4. How long does sunlight take to reach Earth?

The Sun is about 149.6 million km away, and light travels at 299,792.458 km per second. Use variables to calculate the travel time in minutes.

<details markdown="block">
<summary>Show answer</summary>

```python
distance_km = 149.6e6    # 149.6 million
light_speed_km_s = 299792.458

time_s = distance_km / light_speed_km_s
time_min = time_s / 60
print(round(time_min, 2), "minutes")
```

Output:

```text
8.32 minutes
```

</details>

---

<!-- Next: [Custom functions]({{ '/custom-functions/' | relative_url }}) -->
