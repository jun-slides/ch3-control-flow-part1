---
layout: quote
---

# Exercise: Checking Even / Odd

Asks for a number and displays whether it is even or odd

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/8cdac799c6f5?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---

# Instructions

<v-click>

Write a program that works out whether a given number is an odd or even number.

</v-click>

<v-click>

Even numbers can be divided by 2 with no remainder.

</v-click>

<v-clicks depth="2">

- 86 is even because 86 ÷ 2 = 43
    - 43 does not have any decimal places. Therefore the division is clean.
- 59 is odd because 59 ÷ 2 = 29.5
    - 29.5 is not a whole number, it has decimal places, so the division is not clean.

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Instructions: The Modulo Operator

<v-click>

The modulo (%) operator gives you the remainder after a division.

</v-click>

````md magic-move {lines:true}
```text {*|1}
6 % 2
5 % 2
```

```text {1}
6 % 2 = 0
5 % 2
```

```text {2}
6 % 2 = 0
5 % 2 = 1
```
````


---
layout: quote
zoom: 1.2
---

# Starting code

````python
# ask for the number

# calculate the remainder

# If the number can be divided by 2 with 0 remainder.

# Otherwise (number cannot be divided by 2 with 1 remainder).
````


---
layout: quote
zoom: 1.3
---


# Solution

````md magic-move {lines:true}
```python {*}
# Which number do you want to check?

# If the number can be divided by 2 with 0 remainder.
# Otherwise (number cannot be divided by 2 with 0 remainder).
```

```python {2-3}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
# Otherwise (number cannot be divided by 2 with 0 remainder).
```

```python {6|7}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
```

```python {9|10}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {*}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```
````


---
layout: quote
zoom: 1.3
---

# Example: an even number

Say the user types `6`:

````md magic-move {lines:true}
```python {*|2}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {2}
# Which number do you want to check?
number = int('6')
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {2|6}
# Which number do you want to check?
number = 6
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6}
# Which number do you want to check?
number = 6
print()

# If the number can be divided by 2 with 0 remainder.
if 6 % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6}
# Which number do you want to check?
number = 6
print()

# If the number can be divided by 2 with 0 remainder.
if 0 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6|7}
# Which number do you want to check?
number = 6
print()

# If the number can be divided by 2 with 0 remainder.
if True:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {7}
# Which number do you want to check?
number = 6
print()

# If the number can be divided by 2 with 0 remainder.
if True:
    print(f"{number} is an even number.")   # 6 is an even number.
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {*}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```
````


---
layout: quote
zoom: 1.3
---

# Example: an odd number

This time the user types `7`:

````md magic-move {lines:true}
```python {*|2}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {2}
# Which number do you want to check?
number = int('7')
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {2|6}
# Which number do you want to check?
number = 7
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6}
# Which number do you want to check?
number = 7
print()

# If the number can be divided by 2 with 0 remainder.
if 7 % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6}
# Which number do you want to check?
number = 7
print()

# If the number can be divided by 2 with 0 remainder.
if 1 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {6|9-10}
# Which number do you want to check?
number = 7
print()

# If the number can be divided by 2 with 0 remainder.
if False:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```

```python {10}
# Which number do you want to check?
number = 7
print()

# If the number can be divided by 2 with 0 remainder.
if False:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")   # 7 is an odd number.
```

```python {*}
# Which number do you want to check?
number = int(input("Enter a number: "))
print()

# If the number can be divided by 2 with 0 remainder.
if number % 2 == 0:
    print(f"{number} is an even number.")
# Otherwise (number cannot be divided by 2 with 0 remainder).
else:
    print(f"{number} is an odd number.")
```
````