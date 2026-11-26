---
layout: quote
---

# The boolean type


A **Boolean** or **bool** for short is a value that is either `True` or `False`. It's used to store yes/no or on/off states.

```python
is_alive = True
has_key = False
is_admin = True
```

<v-click>

You can use Boolean variables directly in `if` conditions — no comparison operator needed:

</v-click>

<v-click>

```python
if is_alive:
    print("You are still in the game!")
```

</v-click>

---
layout: quote
---

# Comparison Operators

Comparison operators are used to compare two values, they always evaluate to a boolean value

| Operator | Meaning | Example |
| --- | --- | --- |
| `>` | greater than | `price > 100` |
| `<` | less than | `age < 18` |
| `>=` | greater than or equal | `temp >= 30` |
| `<=` | less than or equal | `score <= 50` |
| `==` | equals | `name == "Ali"` |
| `!=` | not equals | `color != "red"` |


---
layout: quote
---

# Comparison Operators

What's the difference between `=` and `==`?

<v-click>

**Answer:** `=` assigns a value. `==` checks if two things are equal.

</v-click>

<v-click>

```python
x = 10      # This ASSIGNS 10 to x
x == 10     # This CHECKS if x equals 10 (True or False)
```

</v-click>