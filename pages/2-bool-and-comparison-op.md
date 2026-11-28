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

<table>
  <thead>
    <tr v-click><th>Operator</th><th>Meaning</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>&gt;</code></td><td>greater than</td><td><code>price &gt; 100</code></td></tr>
    <tr v-click><td><code>&lt;</code></td><td>less than</td><td><code>age &lt; 18</code></td></tr>
    <tr v-click><td><code>&gt;=</code></td><td>greater than or equal</td><td><code>temp &gt;= 30</code></td></tr>
    <tr v-click><td><code>&lt;=</code></td><td>less than or equal</td><td><code>score &lt;= 50</code></td></tr>
    <tr v-click><td><code>==</code></td><td>equals</td><td><code>name == "Ali"</code></td></tr>
    <tr v-click><td><code>!=</code></td><td>not equals</td><td><code>color != "red"</code></td></tr>
  </tbody>
</table>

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