---
layout: quote
---

# elif (Multiple Conditions)

When you have more than two options, use `elif`:

Grading Criteria

<v-clicks>

- [90-100] A
- [80-89]  B
- [70-79]  C
- [60-69]  D
- [0-59]   Fail

</v-clicks>


---
layout: quote
---

# elif (Multiple Conditions)

When you have more than two options, use `elif`:

````python
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
````

<v-click>

[PREDICT] What prints for score 85? Score 72? Score 55?

</v-click>


---
layout: quote
---

# How elif Works

<v-clicks>

- Python checks each condition from **top to bottom**
- It runs the **FIRST** one that's true, then **stops**
- `else` catches everything that didn't match

</v-clicks>


---
layout: quote
---

# Example: Grade A

Say the student types `95`:

````md magic-move {lines:true}
```python {*|1}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {1}
score = int('95')

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {1|3}
score = 95

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {3}
score = 95

if 95 >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {3|4}
score = 95

if True:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {4}
score = 95

if True:
    print("Grade: A")   # Grade: A
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {*}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```
````

<v-click>

The first condition was `True`, so Python stopped. The `elif` and `else` lines were never checked.

</v-click>


---
layout: quote
---

# Example: Grade C

This time the student types `72`:

````md magic-move {lines:true}
```python {*|1}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {1}
score = int('72')

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {1|3}
score = 72

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {3}
score = 72

if 72 >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {3|5}
score = 72

if False:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {5}
score = 72

if False:
    print("Grade: A")
elif 72 >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {5|7}
score = 72

if False:
    print("Grade: A")
elif False:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {7}
score = 72

if False:
    print("Grade: A")
elif False:
    print("Grade: B")
elif 72 >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {7|8}
score = 72

if False:
    print("Grade: A")
elif False:
    print("Grade: B")
elif True:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {8}
score = 72

if False:
    print("Grade: A")
elif False:
    print("Grade: B")
elif True:
    print("Grade: C")   # Grade: C
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {*}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```
````

<v-click>

Python kept checking until it found the first `True`, then stopped. The `elif score >= 60` and `else` were never checked.

</v-click>


---
layout: quote
---

# Order Matters!

Same conditions, **reverse order**. Let's see what happens to a student who scored `95`:

````md magic-move {lines:true}
```python {*}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

```python {*}
score = int(input("Enter your score: "))

if score >= 60:
    print("Grade: D")
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {1}
score = int('95')

if score >= 60:
    print("Grade: D")
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {1|3}
score = 95

if score >= 60:
    print("Grade: D")
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {3}
score = 95

if 95 >= 60:
    print("Grade: D")
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {3|4}
score = 95

if True:
    print("Grade: D")
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {4}
score = 95

if True:
    print("Grade: D")   # Grade: D
elif score >= 70:
    print("Grade: C")
elif score >= 80:
    print("Grade: B")
elif score >= 90:
    print("Grade: A")
else:
    print("Grade: F")
```

```python {*}
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```
````

<v-click>

A 95 earned an A, but `score >= 60` was `True` first, so Python stopped there. Every score of 60 or more gets a D!

</v-click>

<v-click>

Ordering your `elif`s matters a lot. Python runs your code from top to bottom and stops as soon as one test passes, so your checks must be in the correct order.

</v-click>


---
layout: quote
---

# Exercise: Weather Message

Write a program that asks for the temperature in °F and prints a message:

<v-clicks>

- [85 or more] It's hot! Stay cool.
- [70-84] Nice weather!
- [50-69] A bit chilly.
- [49 or less] It's cold! Bundle up.

</v-clicks>

<v-click>

**Hint:** the order of your conditions matters. Which one should you check first?

</v-click>

<v-click>

[TRY IT] Test with 90, 75, 55, and 30.

</v-click>


---
layout: quote
---

# Starting code

````python
# ask for the temperature

# If the temperature is 85 or more

# Otherwise, if the temperature is 70 or more

# Otherwise, if the temperature is 50 or more

# Otherwise
````


---
layout: quote
---

# Solution

````python
temp = int(input("Temperature in °F: "))

if temp >= 85:
    print("It's hot! Stay cool.")
elif temp >= 70:
    print("Nice weather!")
elif temp >= 50:
    print("A bit chilly.")
else:
    print("It's cold! Bundle up.")
````