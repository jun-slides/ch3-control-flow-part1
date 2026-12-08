---
layout: quote
zoom: 1.3
---

# Comparison Exercises


Try to predict the output, then run to check:

```python
age = 25

age > 18      # ?
age == 25     # ?
age < 20      # ?
age != 30     # ?
```

---
layout: quote
zoom: 1.3
---

# Comparison Exercises

```python
name = "Python"

name == "python"   # ?
name == "Python"   # ?
name != "Java"     # ?
```

[QUESTION] Why does `name == "python"` give a different result than 
<br>
`name == "Python"`?

---
layout: quote
zoom: 1.3
---

# Comparison Exercises

```python
price = 99.99

price < 100         # ?
price >= 100        # ?
price <= 99.99      # ?
```



---
layout: quote
zoom: 1.1
---

# Write the Comparison

Given a description, write the comparison expression that produces `True` or `False`.

    
The first one is done as an example:

- `age` is at least 18 → `age >= 18`

Now write the rest:

1. `score` is exactly 100
2. `name` is not `"Alice"`
3. `temperature` is below 0
4. `items` is 10 or fewer
5. `price` is more than 99.99
6. `lives` is not equal to 0


---
layout: quote
zoom: 1.2
---



# Exercise: Write the if/else

Given a scenario in plain English, write the complete `if`/`else` block.

1. Ask for a speed. Print `"Safe"` if it's 60 or under, otherwise print `"Too fast!"`

<v-click>

    
```python
speed = int(input("Speed: "))
if speed <= 60:
    print("Safe")
else:
    print("Too fast!")
```
    
</v-click>


---
layout: quote
zoom: 1.2
---



# Exercise: Write the if/else

Given a scenario in plain English, write the complete `if`/`else` block.

2. Ask for a username. Print `"Access granted"` if it equals `"admin"`, otherwise `"Access denied"`.

<v-click>

    
```python
username = input("Username: ")
if username == "admin":
    print("Access granted")
else:
    print("Access denied")
```
    
</v-click>