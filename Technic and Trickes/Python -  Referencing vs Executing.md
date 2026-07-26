## Overview

In Python, **Referencing** and **Executing** are two different concepts.

- **Referencing** → Refers to a function without running it.
- **Executing** → Calls the function and runs its code.

---

# Side-by-Side Comparison

| Referencing | Executing |
|--------------|-----------|
| Refers to a function or object. | Runs the function. |
| Does **not** use parentheses `()` | Uses parentheses `()` |
| Function is **not executed** | Function is **executed immediately** |
| Returns the function object | Returns the function's result |
| Used when passing functions as arguments | Used when you need the function's output |

---

# Syntax

## Referencing

```python
function_name
```

Example

```python
def greet():
    print("Hello!")

x = greet
```

Nothing is printed because the function is only referenced.

---

## Executing

```python
function_name()
```

Example

```python
def greet():
    print("Hello!")

greet()
```

**Output**

```
Hello!
```

---

# Example 1: Reference First, Execute Later

```python
def greet():
    print("Hello!")

x = greet      # Reference

x()            # Execute
```

**Output**

```
Hello!
```

---

# Example 2: Immediate Execution

```python
def greet():
    print("Hello!")

greet()
```

**Output**

```
Hello!
```

---

# Visual Representation

## Referencing

```python
x = greet
```

```
x
│
▼
greet (Function Object)

(Not Executed)
```

---

## Executing

```python
greet()
```

```
greet()
   │
   ▼
Runs the function

Output:
Hello!
```

---

# Where is Referencing Used?

## 1. Passing Functions as Arguments

```python
def greet():
    print("Hello")

def execute(func):
    func()

execute(greet)
```

### Why?

`execute()` expects a function.

Correct

```python
execute(greet)
```

Wrong

```python
execute(greet())
```

Because `greet()` executes immediately and passes its return value instead of the function.

---

## 2. GUI Button Events

```python
button(command=save_file)
```

Correct ✅

The function runs only when the button is clicked.

Wrong ❌

```python
button(command=save_file())
```

This executes immediately while creating the button.

---

## 3. Sorting

```python
words = ["Apple", "banana", "Cat"]

words.sort(key=str.lower)
```

Python internally calls

```python
str.lower("Apple")
str.lower("banana")
str.lower("Cat")
```

---

## 4. map()

```python
numbers = [1,2,3]

result = map(str, numbers)
```

Python internally performs

```python
str(1)
str(2)
str(3)
```

---

## 5. filter()

```python
numbers = [1,2,3,4,5]

result = filter(lambda x: x % 2 == 0, numbers)
```

The lambda function is referenced and called for every element.

---

## 6. Threading

```python
from threading import Thread

def work():
    print("Working")

t = Thread(target=work)
t.start()
```

Correct

```python
target=work
```

Wrong

```python
target=work()
```

Otherwise, the function runs immediately instead of inside the new thread.

---

# Where is Execution Used?

Execution is used whenever you want the function to run immediately.

Example

```python
print(len("Python"))
```

Output

```
6
```

Another example

```python
name = input("Enter your name: ")
```

`input()` runs immediately and waits for user input.

---

# Reference vs Execution

## Reference

```python
def add():
    return 5 + 3

x = add
```

```
x
│
▼
Function Object
```

No execution occurs.

---

## Execution

```python
result = add()
```

```
add()
│
▼
Returns 8
```

---

# Quick Comparison Table

| Feature | Referencing | Executing |
|---------|-------------|-----------|
| Parentheses | ❌ No | ✅ Yes |
| Runs Function | ❌ No | ✅ Yes |
| Stores Function | ✅ Yes | ❌ No |
| Returns | Function Object | Function Result |
| Used In | `map()`, `filter()`, callbacks, threading, sorting | `print()`, `input()`, `len()`, normal function calls |

---

# Memory Trick

## Without Parentheses

```python
greet
```

Think:

> "I'm giving someone the function."

---

## With Parentheses

```python
greet()
```

Think:

> "Run the function now."

---

# Final Example

```python
def greet():
    print("Hello")

# Reference
f = greet

# Execute using reference
f()

# Direct execution
greet()
```

Output

```
Hello
Hello
```

The first **Hello** comes from executing the referenced function (`f()`), and the second **Hello** comes from directly executing `greet()`.

---

# Summary

| Referencing | Executing |
|--------------|-----------|
| `greet` | `greet()` |
| Function object | Function call |
| No execution | Executes immediately |
| Used for callbacks and higher-order functions | Used when output or action is needed immediately |
| No parentheses | Parentheses required |
