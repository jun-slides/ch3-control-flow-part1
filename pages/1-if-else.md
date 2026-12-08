---
layout: quote
zoom: 1.1
---

# If/Else Statements

We constantly follow this pattern:

<v-clicks> 

**If something is true → do one thing. Otherwise → do something else.**


**If it is raining outside → then take umbrella before heading out. Otherwise → don't take umbrella**

</v-clicks> 


---
layout: quote
zoom: 1.1
---

# Basic Examples


<v-click>

## 1. Phone Battery 🔋

- If the battery is 20% or lower → turn on power saving mode.
- Otherwise → keep running normally.

</v-click>

<br>

<v-click>

## 2. Password Check 🔐

- If the password is correct → grant access.
- Otherwise → deny access.

</v-click>

---
layout: quote
zoom: 1.1
---

# Basic Examples


<v-click>


## 3.  Exam Score 🎓

- If the score is 60 or higher → pass.
- Otherwise → fail.

</v-click>

<br>


<v-click>


## 4. Ecommerce checkout 👜

- If account balance greater than product price then place the order
- Otherwise transaction fail

</v-click>


---
layout: quote
zoom: 1.2
---

# If/Else Statements


Programs can make decisions using **conditional statements**. The most basic is `if/else`.


```python
if condition:
    # code that runs when condition is True
else:
    # code that runs when condition is False
```

<v-click>

### Key syntax:

</v-click>

<v-clicks>

- `if` keyword followed by a condition
- Colon `:` after the condition
- **Indentation** (4 spaces) for the code block
- `else:` at the same indentation level as `if`

</v-clicks>

---
layout: quote
zoom: 1.4
---

# Example: checking if student passed

Say the student types `75`:

````md magic-move {lines:true}
```python {*|1}
score = int(input("Enter your score: "))

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {1}
score = int('75')

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {1|3}
score = 75

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {3}
score = 75

if 75 >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {3|4}
score = 75

if True:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {4}
score = 75

if True:
    print("You passed!")   # You passed!
else:
    print("You failed. Try again!")
```

```python {*}
score = int(input("Enter your score: "))

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```
````


---
layout: quote
zoom: 1.4
---

# Example: what if the student failed?

This time the student types `45`:

````md magic-move {lines:true}
```python {*|1}
score = int(input("Enter your score: "))

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {1}
score = int('45')

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {1|3}
score = 45

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {3}
score = 45

if 45 >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {3|5-6}
score = 45

if False:
    print("You passed!")
else:
    print("You failed. Try again!")
```

```python {6}
score = 45

if False:
    print("You passed!")
else:
    print("You failed. Try again!")   # You failed. Try again!
```

```python {*}
score = int(input("Enter your score: "))

if score >= 60:
    print("You passed!")
else:
    print("You failed. Try again!")
```
````

---
layout: quote
zoom: 1.3
---

# Else is optional

```python
score = int(input("Enter your score: "))

if score >= 60:
    print("You passed!")
```


---
layout: quote
zoom: 1.3
---


# if/else practice example 1

Rollercoaster example: 
<br>
a person is allowed to ride a rollercoaster ride 
<br>
if their height is at least 120 centimeters
    

<v-click>

```python
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    print("You can ride the rollercoaster!")
else:
    print("Sorry, you have to grow taller before you can ride.")
```

</v-click>

---
layout: quote
zoom: 1.3
---

# Indentation is Critical!

```python
# WRONG - will cause IndentationError
if height >= 120:
print("You can ride!")   # Not indented!

# CORRECT
if height >= 120:
    print("You can ride!")   # Properly indented
```

Python uses indentation to know what code belongs inside the `if` or `else`.


---
layout: quote
zoom: 1.3
---


# if/else practice example 2
    
Checking if a number is positive

<v-click>

```python
number = int(input("Enter a number: "))

if number > 0:
    print("That's a positive number!")
else:
    print("Not positive!")    
```

</v-click>