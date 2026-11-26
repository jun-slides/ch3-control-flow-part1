---
layout: quote
---

# Exercise: Password Strength Checker

Rates password strength based on length.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/5f9f451ecebf?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks depth="2">

1. Ask the user to create a password
2. Rate the strength:
    - Strong (12 or more chars)
    - Medium (8 or more chars)
    - Weak (less than 8)

</v-clicks>


---
layout: quote
---

# Starting code

````python
# Step 1: Ask for a password

# Step 2: Get the length using len()

# Step 3: Use if/elif/else to rate strength:
# 12+ characters: Strong
# 8+ characters: Medium
# Less than 8: Weak

# Step 4: Print the rating
````


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
password = input("Create a password: ")
```

```python {3}
password = input("Create a password: ")

length = len(password)
```

```python {5-6}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
```

```python {7-8}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
```

```python {9-10}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"
```

```python {12-13}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {*}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```
````


---
layout: quote
---

# Example: Medium password

Say the user types `blue42sky`:

````md magic-move {lines:true}
```python {*|1}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {1|3}
password = 'blue42sky'

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {3}
password = 'blue42sky'

length = len('blue42sky')

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {3|5}
password = 'blue42sky'

length = 9

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {5}
password = 'blue42sky'

length = 9

if 9 >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {5|7}
password = 'blue42sky'

length = 9

if False:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {7}
password = 'blue42sky'

length = 9

if False:
    strength = "Strong"
elif 9 >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {7|8}
password = 'blue42sky'

length = 9

if False:
    strength = "Strong"
elif True:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {12}
password = 'blue42sky'

length = 9

if False:
    strength = "Strong"
elif True:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: 9")   # Password length: 9
print(f"Strength: {strength}")
```

```python {13}
password = 'blue42sky'

length = 9

if False:
    strength = "Strong"
elif True:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: 9")
print(f"Strength: Medium")   # Strength: Medium
```

```python {*}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```
````

<v-click>

The first condition was `False`, so Python moved on. The second was `True`, so `strength` became `"Medium"` and the `else` was never checked.

</v-click>


---
layout: quote
---

# Example: Weak password

This time the user types `cat123`:

````md magic-move {lines:true}
```python {*|1}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {1|3}
password = 'cat123'

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {3}
password = 'cat123'

length = len('cat123')

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {3|5}
password = 'cat123'

length = 6

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {5}
password = 'cat123'

length = 6

if 6 >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {5|7}
password = 'cat123'

length = 6

if False:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {7}
password = 'cat123'

length = 6

if False:
    strength = "Strong"
elif 6 >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {7|9-10}
password = 'cat123'

length = 6

if False:
    strength = "Strong"
elif False:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```

```python {12}
password = 'cat123'

length = 6

if False:
    strength = "Strong"
elif False:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: 6")   # Password length: 6
print(f"Strength: {strength}")
```

```python {13}
password = 'cat123'

length = 6

if False:
    strength = "Strong"
elif False:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: 6")
print(f"Strength: Weak")   # Strength: Weak
```

```python {*}
password = input("Create a password: ")

length = len(password)

if length >= 12:
    strength = "Strong"
elif length >= 8:
    strength = "Medium"
else:
    strength = "Weak"

print(f"Password length: {length}")
print(f"Strength: {strength}")
```
````

<v-click>

Every condition was `False`, so Python fell through to the `else`, which catches everything that didn't match.

</v-click>