---
layout: quote
---

# Exercise 2: Time-Based Greeting

Greets the user differently depending on the hour of the day.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/7fda7401c374?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.3
---

# Instructions

<v-clicks>

1. Ask the user to enter the current hour (0–23)
2. If the hour is before 12 → print "Good morning!"
3. If the hour is between 12 and 17 → print "Good afternoon!"
4. If the hour is between 18 and 21 → print "Good evening!"
5. Otherwise → print "Good night!"

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Starting code

````python
# Time-based greeting
# 0-11  -> Good morning
# 12-17 -> Good afternoon
# 18-21 -> Good evening
# 22-23 -> Good night
````


---
layout: quote
zoom: 1.3
---

# Solution

````md magic-move {lines:true}
```python {*}
hour = int(input("Enter the current hour (0-23): "))
```

```python {3-4}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
```

```python {5-6}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
```

```python {7-8}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
```

```python {9-10}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {*}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```
````


---
layout: quote
zoom: 1.3
---

# Example: Good afternoon

Say the user types `15`:

````md magic-move {lines:true}
```python {*|1}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {1}
hour = int('15')

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {1|3}
hour = 15

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {3}
hour = 15

if 15 < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {3|5}
hour = 15

if False:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {5}
hour = 15

if False:
    print("Good morning!")
elif 15 < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {5|6}
hour = 15

if False:
    print("Good morning!")
elif True:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {6}
hour = 15

if False:
    print("Good morning!")
elif True:
    print("Good afternoon!")   # Good afternoon!
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {*}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```
````

<v-click>

The first condition was `False`, so Python moved on. The second was `True`, so it ran that block and stopped. The last `elif` and the `else` were never checked.

</v-click>


---
layout: quote
zoom: 1.3
---

# Example: Good night

This time the user types `23`:

````md magic-move {lines:true}
```python {*|1}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {1}
hour = int('23')

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {1|3}
hour = 23

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {3}
hour = 23

if 23 < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {3|5}
hour = 23

if False:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {5}
hour = 23

if False:
    print("Good morning!")
elif 23 < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {5|7}
hour = 23

if False:
    print("Good morning!")
elif False:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {7}
hour = 23

if False:
    print("Good morning!")
elif False:
    print("Good afternoon!")
elif 23 < 22:
    print("Good evening!")
else:
    print("Good night!")
```

```python {7|9-10}
hour = 23

if False:
    print("Good morning!")
elif False:
    print("Good afternoon!")
elif False:
    print("Good evening!")
else:
    print("Good night!")
```

```python {10}
hour = 23

if False:
    print("Good morning!")
elif False:
    print("Good afternoon!")
elif False:
    print("Good evening!")
else:
    print("Good night!")   # Good night!
```

```python {*}
hour = int(input("Enter the current hour (0-23): "))

if hour < 12:
    print("Good morning!")
elif hour < 18:
    print("Good afternoon!")
elif hour < 22:
    print("Good evening!")
else:
    print("Good night!")
```
````

<v-click>

Every condition was `False`, so Python fell through to the `else`, which catches everything that didn't match.

</v-click>


---
layout: quote
---

# Extra Challenge

[MODIFY] Add a message that says "Invalid hour" if the user enters a number less than 0 or greater than 23.