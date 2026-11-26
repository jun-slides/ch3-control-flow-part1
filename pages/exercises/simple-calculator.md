---
layout: quote
---

# Final Challenge: Simple Calculator

Performs basic math based on user's choice of operation.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/841d3fd10d83?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Ask for the first number
2. Ask for the operation (+, -, *, /)
3. Ask for the second number
4. Perform the correct operation based on user input
5. Handle division by zero (show an error message)
6. Print the result

</v-clicks>


---
layout: quote
---

# Starting code

````python
print("=== Simple Calculator 📟 ===")

# Step 1: Ask for first number (float)

# Step 2: Ask for operation (+, -, *, /)

# Step 3: Ask for second number (float)

# Step 4: Use if/elif to perform the correct operation

# Step 5: Print the result
````


---
layout: quote
---

# Solution: Building the Calculator

````md magic-move {lines:true}
```python {*|3-5}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))
```

```python {7-8}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
```

```python {9-10}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
```

```python {11-12}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
```

```python {13-14}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    result = num1 / num2
```

```python {16-17}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    result = num1 / num2

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {3-5}
print("=== Simple Calculator 📟 ===")

num1 = 5.0
operation = "/"
num2 = 0.0

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    result = num1 / num2

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {14}
print("=== Simple Calculator 📟 ===")

num1 = 5.0
operation = "/"
num2 = 0.0

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    result = 5.0 / 0.0   # ❌ ZeroDivisionError

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {14-17}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {*}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```
````

<v-click>

Dividing by zero crashes the program with a `ZeroDivisionError`. Checking `num2 != 0` first lets us show a friendly message instead.

</v-click>


---
layout: quote
---

# Watch Out: NameError

What if the user picks an operation we didn't handle, like `%`?

````md magic-move {lines:true}
```python {*|4}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {3-5}
print("=== Simple Calculator 📟 ===")

num1 = 6.0
operation = "%"
num2 = 2.0

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {7|9|11|13}
print("=== Simple Calculator 📟 ===")

num1 = 6.0
operation = "%"
num2 = 2.0

if False:
    result = num1 + num2
elif False:
    result = num1 - num2
elif False:
    result = num1 * num2
elif False:
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {20}
print("=== Simple Calculator 📟 ===")

num1 = 6.0
operation = "%"
num2 = 2.0

if False:
    result = num1 + num2
elif False:
    result = num1 - num2
elif False:
    result = num1 * num2
elif False:
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"

print()
print(f"{num1} {operation} {num2}  =>  {result}")   # ❌ NameError: name 'result' is not defined
```

```python {18-19}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"
else:
    result = "Unknown operation"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```

```python {*}
print("=== Simple Calculator 📟 ===")

num1 = float(input("First number: "))
operation = input("Operation (+, -, *, /): ")
num2 = float(input("Second number: "))

if operation == "+":
    result = num1 + num2
elif operation == "-":
    result = num1 - num2
elif operation == "*":
    result = num1 * num2
elif operation == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Cannot divide by zero!"
else:
    result = "Unknown operation"

print()
print(f"{num1} {operation} {num2}  =>  {result}")
```
````

<v-click>

A variable created inside an `if` only exists **if that line actually runs**. No condition matched, so `result` was never created, and `print` crashed with a `NameError`.

</v-click>

<v-click>

The fix: make sure every path sets the variable. The `else` branch does that here. Another option is to give `result` a starting value before the `if`.

</v-click>


---
layout: quote
---

# Extra Challenge

[MODIFY] Add support for `**` (exponent) and `%` (modulo)