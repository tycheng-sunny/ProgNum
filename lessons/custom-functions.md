---
layout: default
title: Custom functions
parent: Lessons
nav_order: 2
description: Write your own functions with parameters, return values and docstrings
---

# Custom functions
{: .no_toc }

A **function** is a named piece of code that does a particular task. You have already used functions that come with Python, such as `print()`, `type()` and `round()`. In this lesson, you will write your own.

## Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 🌱 Why write a function?

Suppose you want to convert three distances from light years to parsecs:

```python
sirius_pc = 8.6 / 3.26
vega_pc = 25 / 3.26
betelgeuse_pc = 550 / 3.26
```

The same calculation is written three times. With a function, you write it once and use it whenever you need it. This makes your code:

- **shorter**, because you don't repeat yourself
- **easier to read**, because the name says what the code does
- **easier to fix**, because you only change it in one place

## 🌱 Defining and calling a function

```python
def ly_to_pc(distance_ly):
    distance_pc = distance_ly / 3.26
    return distance_pc
```

| Part | What it does |
|:--|:--|
| `def` | Starts the definition of a function |
| `ly_to_pc` | The function's name, with the same rules as variable names |
| `(distance_ly)` | The **parameter**: a name for the value the function receives |
| `:` | Ends the first line; don't forget it |
| Indented lines | The **body**: the code that belongs to the function |
| `return` | Sends the result back and ends the function |

If you run this cell, nothing is displayed. You have **defined** the function, but not used it yet. To use it, **call** it by its name, with a value in brackets:

```python
sirius_pc = ly_to_pc(8.6)
vega_pc = ly_to_pc(25)

print(round(sirius_pc, 2))
print(round(vega_pc, 2))
```

Output:

```text
2.64
7.67
```

The value you give when calling a function, such as `8.6`, is called an **argument**.

{: .note }
Python uses **indentation** to decide which lines belong to the function. Use four spaces. Jupyter adds them for you when you press `Enter` after the colon.

## 🌱 Functions with several parameters

Separate parameters with commas. This function calculates the distance to a star from its apparent magnitude $$m$$ and absolute magnitude $$M$$:

$$d = 10^{(m - M + 5)/5}$$

where $$d$$ is in parsecs.

```python
def distance_from_magnitudes(apparent, absolute):
    return 10 ** ((apparent - absolute + 5) / 5)

# Sirius
print(round(distance_from_magnitudes(-1.46, 1.42), 2))
```

Output:

```text
2.65
```

The order matters: the first argument goes to `apparent` and the second to `absolute`. You can also give the names, which is clearer and works in any order:

```python
print(round(distance_from_magnitudes(absolute=1.42, apparent=-1.46), 2))
```

Output:

```text
2.65
```

### Default values

You can give a parameter a default value, which is used if you leave that argument out:

```python
def travel_time(distance_km, speed_km_s=299792.458):
    return distance_km / speed_km_s

print(round(travel_time(384400), 2))        # light, Earth to Moon
print(round(travel_time(384400, 10), 2))    # at 10 km per second
```

Output:

```text
1.28
38440.0
```

Both results are in seconds. Parameters with default values must come after those without.

## 🌱 `return` and `print()` are different

This is one of the most common sources of confusion:

- `print()` **displays** a value on the screen
- `return` **gives the value back**, so that you can store it or use it in another calculation

```python
def double_print(x):
    print(x * 2)

def double_return(x):
    return x * 2

a = double_print(5)
b = double_return(5)

print("a is", a)
print("b is", b)
```

Output:

```text
10
a is None
b is 10
```

`double_print` displays 10 but gives nothing back, so `a` is `None`, which is Python's way of saying "no value".

{: .tip }
In most cases, `return` the result and print it outside the function. The function is then much easier to reuse.

## 🌱 Variables inside a function

Variables created inside a function exist only while it is running. They are called **local variables**.

```python
def star_volume(radius):
    pi = 3.14159
    volume = 4 / 3 * pi * radius ** 3
    return volume

print(round(star_volume(2), 2))
```

Output:

```text
33.51
```

If you now run `print(volume)`, you get a `NameError`, because `volume` does not exist outside the function. To use the result, return it and store it in a variable.

{: .warning }
A function can read variables created outside it, but it's better to pass in everything it needs as arguments. Otherwise, the result may change unexpectedly when you edit another cell.

## 🌱 Describing your function

A **docstring** is a short description in triple quotes, placed just below the `def` line. Say what the function does and which units it uses.

```python
def ly_to_pc(distance_ly):
    """Convert a distance from light years to parsecs."""
    return distance_ly / 3.26

help(ly_to_pc)
```

Output:

```text
Help on function ly_to_pc in module __main__:

ly_to_pc(distance_ly)
    Convert a distance from light years to parsecs.
```

In Jupyter, you can also type `ly_to_pc?` in a cell and run it to see the description.

## 🔧 Common errors

| What you see | Likely cause | How to fix it |
|:--|:--|:--|
| `NameError` | The cell that defines the function hasn't been run | Run that cell first |
| `IndentationError` | The body is not indented | Indent it by four spaces |
| `SyntaxError: expected ':'` | The colon is missing from the `def` line | Add `:` at the end |
| `TypeError: ... missing 1 required positional argument` | You left out an argument | Check how many the function needs |
| The result is `None` | The function has no `return` | Add `return` |
| `<function ly_to_pc at 0x...>` | You left out the brackets | Write `ly_to_pc(8.6)`, not `ly_to_pc` |

## ✏️ Try it yourself

### 1. Predict the output

Read the code before running it. What should the output be?

```python
def add_one(x):
    x = x + 1
    return x

x = 10
y = add_one(x)
print(x, y)
```

<details markdown="block">
<summary>Show answer</summary>

```text
10 11
```

The `x` inside the function is a separate local variable, so the `x` outside stays at 10.

</details>

### 2. Write a conversion function

Write a function called `au_to_km` that converts a distance from astronomical units to kilometres. Use 1 au = 149.6 million km. Test it with Mars, which is 1.52 au from the Sun.

<details markdown="block">
<summary>Show answer</summary>

```python
def au_to_km(distance_au):
    """Convert a distance from astronomical units to kilometres."""
    return distance_au * 149.6e6

print(round(au_to_km(1.52)), "km")
```

Output:

```text
227392000 km
```

</details>

### 3. Find the mistakes

This function should return the average of two magnitudes. It has two mistakes. Can you fix them?

```python
def average_magnitude(m1, m2)
    average = (m1 + m2) / 2

print(average_magnitude(4, 6))
```

<details markdown="block">
<summary>Show answer</summary>

The colon is missing from the first line, and there is no `return`.

```python
def average_magnitude(m1, m2):
    average = (m1 + m2) / 2
    return average

print(average_magnitude(4, 6))
```

Output:

```text
5.0
```

</details>

### 4. Combine functions

How many minutes does sunlight take to reach Mars? Write a function called `light_minutes` that takes a distance in au. Use `au_to_km` from Exercise 2 inside it, with a speed of light of 299,792.458 km per second.

<details markdown="block">
<summary>Show answer</summary>

```python
def light_minutes(distance_au):
    """Return the light travel time in minutes for a distance in au."""
    distance_km = au_to_km(distance_au)
    time_s = distance_km / 299792.458
    return time_s / 60

print(round(light_minutes(1.52), 2), "minutes")
```

Output:

```text
12.64 minutes
```

</details>

---

Previous: [Python variables and statements]({{ '/lessons/variables-and-statements/' | relative_url }})
