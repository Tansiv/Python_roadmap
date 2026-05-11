# 🐍 Python Programming Roadmap — Zero to Professional
### A Complete 2-Month Study Plan with Hindi YouTube Resources & GitHub Projects

---

> **📌 Who Is This For?**
> This roadmap is designed for absolute beginners — people with zero coding knowledge — who want to reach a professional level in Python within 2 months through structured, disciplined self-study. Every topic, resource, and project listed here has been selected with precision. Follow this plan strictly, one topic at a time.

---

## 🗓️ Roadmap Overview at a Glance

| Month | Focus Area | Outcome |
|-------|------------|---------|
| Month 1 — Week 1–2 | Python Fundamentals & Core Syntax | Understand how Python works, write basic programs |
| Month 1 — Week 3–4 | Data Structures, Functions & OOP | Build reusable, structured programs |
| Month 2 — Week 5–6 | File Handling, Modules, Error Handling | Write production-grade scripts |
| Month 2 — Week 7–8 | Advanced Python & Real-World Skills | Professional-level code, portfolio projects |

---

## 🧭 Before You Begin — Setup & Mindset

### Tools You Need to Install First
- **Python 3.11+** → Download from python.org
- **VS Code** (Editor) → Download from code.visualstudio.com
- **Git** → Download from git-scm.com
- **GitHub Account** → Create at github.com

### Rules to Follow Throughout This Roadmap
1. **Code every single day** — minimum 2 hours daily
2. **Never copy-paste** — type every line of code yourself
3. **Build as you learn** — apply each topic in a small exercise immediately
4. **Commit to GitHub daily** — even small practice files count
5. **Struggle first, search second** — spend 20 minutes stuck before Googling

---

## 📅 MONTH 1 — Building the Foundation

---

## ✅ WEEK 1 — Python Basics (Days 1–7)

### 🎯 Goal
Understand what Python is, how to run code, and write your first programs using variables, data types, and basic operations.

---

### Topic 1.1 — Introduction to Programming & Python

**What to Learn:**
- What is programming and why Python?
- How Python is different from other languages
- Installing Python and VS Code
- Running your first Python script (`hello.py`)
- Understanding the Python interpreter (interactive shell)
- How Python executes code line by line
- Comments in Python (`#` single-line, `''' '''` multi-line)

**Key Concepts:**
- Interpreted vs. Compiled languages
- Python's role in web, data science, automation, AI
- Indentation as syntax (Python's defining characteristic)

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
> *(Start from Video 1 — "Introduction to Python")*

**Practice Exercise:**
Write a program that prints your name, age, and a short introduction sentence. Save it as `intro.py` and push to GitHub.

---

### Topic 1.2 — Variables & Data Types

**What to Learn:**
- What is a variable and how to declare one
- Python's dynamic typing (no need to declare types)
- Core data types:
  - `int` (integers): whole numbers
  - `float` (decimals): numbers with decimal points
  - `str` (strings): text data
  - `bool` (boolean): True / False
  - `NoneType`: the concept of "nothing" (`None`)
- The `type()` function to check data types
- Variable naming rules and conventions (snake_case)
- Constants (convention: UPPERCASE)
- Multiple assignment (`a = b = c = 10`)
- Swapping variables (`a, b = b, a`)

**Key Concepts:**
- Python infers type automatically
- Variables are just labels (references) pointing to objects in memory
- `None` is not zero, not empty — it means "no value"

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
> *(Videos 2–5: Variables, Data Types, Input/Output)*

**Practice Exercise:**
Create a file `variables.py` — declare variables of all 5 data types, print them, and use `type()` to display their types.

---

### Topic 1.3 — Input & Output

**What to Learn:**
- `print()` function — printing to the screen
- `input()` function — taking user input
- Type casting: `int()`, `float()`, `str()`, `bool()`
- f-strings (formatted string literals): `f"Hello, {name}!"`
- `.format()` method for string formatting
- `%` old-style string formatting (awareness only)
- `sep` and `end` parameters in `print()`

**Key Concepts:**
- `input()` always returns a string — you must convert it
- f-strings are the modern, preferred way to format output
- Understand how to build interactive terminal programs

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
> *(Continue from where you left off)*

**Practice Exercise:**
Build a "Personal Info Card" — ask the user for their name, age, city, and hobby, then print a formatted card output.

---

### Topic 1.4 — Operators

**What to Learn:**
- **Arithmetic Operators:** `+`, `-`, `*`, `/`, `//` (floor division), `%` (modulus), `**` (exponent)
- **Comparison Operators:** `==`, `!=`, `>`, `<`, `>=`, `<=`
- **Logical Operators:** `and`, `or`, `not`
- **Assignment Operators:** `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`
- **Identity Operators:** `is`, `is not`
- **Membership Operators:** `in`, `not in`
- **Bitwise Operators:** `&`, `|`, `^`, `~`, `<<`, `>>` (understand basics)
- Operator precedence (PEMDAS rules in Python)

**Key Concepts:**
- Floor division (`//`) vs. regular division (`/`)
- `%` modulus is extremely useful for even/odd checks, cycles
- `is` checks identity (same object in memory), `==` checks value equality

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Write a calculator that takes two numbers and an operator as input and performs the correct operation.

---

### Topic 1.5 — Strings (Deep Dive)

**What to Learn:**
- Strings are sequences of characters
- String indexing: `s[0]`, `s[-1]`
- String slicing: `s[start:end:step]`
- String immutability (strings cannot be changed in-place)
- String methods (must memorize all of these):
  - `.upper()`, `.lower()`, `.title()`, `.capitalize()`
  - `.strip()`, `.lstrip()`, `.rstrip()`
  - `.replace(old, new)`
  - `.split(delimiter)`, `.join(list)`
  - `.find(sub)`, `.index(sub)`
  - `.startswith()`, `.endswith()`
  - `.count(sub)`
  - `.isdigit()`, `.isalpha()`, `.isalnum()`, `.isspace()`
  - `.zfill(width)`, `.center()`, `.ljust()`, `.rjust()`
- Escape characters: `\n`, `\t`, `\\`, `\'`, `\"`
- Raw strings: `r"C:\Users\name"`
- Multi-line strings with triple quotes

**Key Concepts:**
- Negative indexing counts from the end (`s[-1]` is the last character)
- Slicing `s[::- 1]` reverses a string
- Strings are iterable — you can loop through them

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Build a "String Analyzer" — input any string and output: length, uppercase version, reversed string, word count, and whether it's a palindrome.

---

## ✅ WEEK 2 — Control Flow & Loops (Days 8–14)

### 🎯 Goal
Control the flow of your programs using conditions and loops. This is where "thinking like a programmer" begins.

---

### Topic 2.1 — Conditional Statements

**What to Learn:**
- `if` statement: execute code when condition is True
- `else` statement: fallback when condition is False
- `elif` (else if): multiple condition branches
- Nested `if-else` (if inside another if)
- Ternary (one-line) conditional: `x = a if condition else b`
- `match-case` statement (Python 3.10+ — like switch in other languages)
- Truthy and Falsy values in Python:
  - Falsy: `0`, `""`, `[]`, `{}`, `None`, `False`
  - Truthy: everything else

**Key Concepts:**
- Python uses indentation (4 spaces) to define code blocks
- Conditions must evaluate to True or False
- Avoid deeply nested conditions — keep logic readable

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
> *(Videos on Conditional Statements)*

**Practice Exercise:**
Build a grade classifier — input marks, output grade (A/B/C/D/F) with remarks.

---

### Topic 2.2 — Loops — `for` Loop

**What to Learn:**
- `for` loop syntax: `for item in iterable:`
- Looping over strings, lists, tuples, ranges
- `range()` function: `range(start, stop, step)`
- `enumerate()`: loop with index and value
- `zip()`: loop over two sequences together
- Nested `for` loops
- Loop with `else` block (runs when loop finishes normally)

**Key Concepts:**
- `range(10)` gives 0 to 9 (stop is exclusive)
- `enumerate()` is preferred over manual index tracking
- Nested loops are useful for matrices and patterns

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Print all multiplication tables from 1 to 10 using nested for loops.

---

### Topic 2.3 — Loops — `while` Loop

**What to Learn:**
- `while` loop syntax: `while condition:`
- Infinite loops and how to use them safely (`while True:`)
- `break` statement: exit a loop immediately
- `continue` statement: skip current iteration, go to next
- `pass` statement: placeholder (does nothing)
- `while` with `else` block
- The difference between `for` and `while` (when to use each)

**Key Concepts:**
- Use `while` when you don't know how many iterations you need
- Always ensure the loop condition will eventually become False
- `break` and `continue` are powerful but use them sparingly for readability

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Build a "Guess the Number" game — computer picks a random number (1–100), user keeps guessing until correct, print number of attempts.

---

## ✅ WEEK 3 — Data Structures (Days 15–21)

### 🎯 Goal
Master Python's four core data structures — the backbone of all Python programming.

---

### Topic 3.1 — Lists

**What to Learn:**
- Creating lists: `my_list = [1, 2, 3]`
- Lists are mutable (can be changed), ordered, allow duplicates
- Indexing and slicing (same as strings)
- List methods (memorize all):
  - `.append(item)` — add to end
  - `.insert(index, item)` — add at position
  - `.extend(other_list)` — merge lists
  - `.remove(item)` — remove first occurrence
  - `.pop(index)` — remove by index (returns item)
  - `.clear()` — remove all elements
  - `.index(item)` — find position
  - `.count(item)` — count occurrences
  - `.sort()` — sort in place
  - `.reverse()` — reverse in place
  - `.copy()` — shallow copy
- `sorted()` vs `.sort()` (one returns new list, one modifies)
- List unpacking: `a, b, c = [1, 2, 3]`
- List comprehension: `[x**2 for x in range(10)]`
- Nested lists (2D lists/matrices)
- `len()`, `min()`, `max()`, `sum()` on lists

**Key Concepts:**
- List comprehension is one of Python's most powerful and Pythonic features
- Deep copy vs. shallow copy (critical to understand to avoid bugs)
- Lists can hold mixed data types

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
>
> **Supplementary — "Python Lists in Hindi" by Apna College**
> 🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**Practice Exercise:**
Build a student marks management system — store names and marks in a list, find average, highest, lowest scorer.

---

### Topic 3.2 — Tuples

**What to Learn:**
- Creating tuples: `my_tuple = (1, 2, 3)`
- Tuples are immutable (cannot be changed), ordered, allow duplicates
- Single-element tuple: `(item,)` — the comma is required
- Indexing and slicing (same as lists)
- Tuple methods: `.count()`, `.index()`
- Tuple unpacking: `x, y, z = (1, 2, 3)`
- `*` operator for capturing remaining values: `a, *rest = (1, 2, 3, 4)`
- Named tuples (from `collections` module — preview)
- When to use tuple vs. list
- Tuples as dictionary keys (immutable = hashable)

**Key Concepts:**
- Tuples are faster than lists for iteration
- Use tuples for fixed data that should not change (coordinates, RGB values, database records)
- Returning multiple values from a function uses tuples under the hood

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Store 5 cities with their latitude and longitude as tuples, print them in a formatted table.

---

### Topic 3.3 — Dictionaries

**What to Learn:**
- Creating dictionaries: `my_dict = {"key": "value"}`
- Dictionaries are mutable, ordered (Python 3.7+), no duplicate keys
- Accessing values: `dict["key"]`, `dict.get("key", default)`
- Adding and updating: `dict["new_key"] = value`
- Dictionary methods:
  - `.keys()` — all keys
  - `.values()` — all values
  - `.items()` — all key-value pairs as tuples
  - `.get(key, default)` — safe access (no KeyError)
  - `.update(other_dict)` — merge dictionaries
  - `.pop(key)` — remove a key
  - `.popitem()` — remove last inserted item
  - `.clear()` — remove all
  - `.setdefault(key, default)` — get or set default
  - `.copy()` — shallow copy
- Looping through dictionaries: `for k, v in dict.items():`
- Dictionary comprehension: `{k: v for k, v in items}`
- Nested dictionaries
- Merging dicts with `**` (unpacking): `{**dict1, **dict2}`
- The `|` merge operator (Python 3.9+): `dict1 | dict2`

**Key Concepts:**
- Always use `.get()` instead of `[]` when the key might not exist
- Dictionaries are the foundation of JSON data — critical for APIs
- Dictionary comprehension is extremely useful in data manipulation

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
>
> **"Python Dictionary in Hindi" by Apna College**
> 🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**Practice Exercise:**
Build a contact book — store name, phone, email. Allow adding, searching, and deleting contacts using a dictionary.

---

### Topic 3.4 — Sets

**What to Learn:**
- Creating sets: `my_set = {1, 2, 3}` or `set([1, 2, 3])`
- Sets are unordered, mutable, no duplicates allowed
- Empty set must be `set()` (not `{}` — that's an empty dict)
- Set methods:
  - `.add(item)` — add element
  - `.remove(item)` — remove (raises error if missing)
  - `.discard(item)` — remove safely (no error)
  - `.pop()` — remove random element
  - `.clear()` — remove all
- Set operations (very important):
  - Union: `A | B` or `A.union(B)`
  - Intersection: `A & B` or `A.intersection(B)`
  - Difference: `A - B` or `A.difference(B)`
  - Symmetric Difference: `A ^ B` or `A.symmetric_difference(B)`
  - Subset: `A.issubset(B)`
  - Superset: `A.issuperset(B)`
- Frozenset (immutable set — can be used as dictionary key)
- Set comprehension: `{x**2 for x in range(10)}`

**Key Concepts:**
- Sets are O(1) for membership checking — much faster than lists for `in` operations
- Use sets to eliminate duplicates from a list: `list(set(my_list))`
- Mathematical set theory directly applies here

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Given two lists of students who passed in Math and Science, use sets to find: students who passed both, only Math, only Science, and at least one subject.

---

## ✅ WEEK 4 — Functions & Modules (Days 22–28)

### 🎯 Goal
Write reusable, clean, modular code using functions and Python's built-in module system.

---

### Topic 4.1 — Functions

**What to Learn:**
- Defining functions with `def`
- Calling functions
- Parameters vs. Arguments
- Default parameter values: `def greet(name="World"):`
- Keyword arguments: `greet(name="Rakib")`
- `*args` — variable number of positional arguments (tuple)
- `**kwargs` — variable number of keyword arguments (dict)
- Return values: `return` statement
- Returning multiple values (uses tuple)
- Docstrings: how to document your functions
- Scope: Local vs. Global variables
- `global` keyword (using global variables inside functions)
- `nonlocal` keyword (for nested functions)
- Function as first-class objects (functions can be passed as arguments)
- `lambda` functions (anonymous, one-line functions)
- Higher-order functions: `map()`, `filter()`, `reduce()`
- Recursion: a function calling itself
  - Base case (stopping condition)
  - Recursive case
  - Call stack and stack overflow concept

**Key Concepts:**
- Functions should do ONE thing — this is called the Single Responsibility Principle
- Always write a docstring for every function you write
- `lambda` functions are powerful but keep them simple for readability
- Understand recursion by tracing through factorial and Fibonacci examples

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
>
> **"Python Functions in Hindi" by Apna College**
> 🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**Practice Exercise:**
Build a mathematical utilities module with functions for: factorial, fibonacci, GCD, LCM, prime check, and palindrome check.

---

### Topic 4.2 — Modules & Packages

**What to Learn:**
- What is a module? (Any `.py` file is a module)
- Importing modules: `import math`, `from math import sqrt`
- Aliasing: `import numpy as np`
- The `__name__ == "__main__"` pattern (why and how to use it)
- Creating your own module and importing it
- What is a package? (Directory with `__init__.py`)
- Python Standard Library — most important built-in modules:
  - `math` — mathematical operations
  - `random` — random number generation
  - `os` — operating system interface
  - `sys` — system-specific parameters
  - `datetime` — date and time operations
  - `time` — time-related functions
  - `json` — JSON data handling
  - `re` — regular expressions
  - `collections` — advanced data structures (Counter, defaultdict, deque, OrderedDict)
  - `itertools` — iterator tools
  - `functools` — higher-order functions (partial, lru_cache, reduce)
  - `pathlib` — modern file path handling
  - `copy` — shallow and deep copy
- `pip` — Python's package manager
- Installing third-party packages: `pip install package_name`
- `requirements.txt` — listing dependencies

**Key Concepts:**
- The standard library is massive — you don't need to memorize it, but know what's available
- `collections.Counter` and `collections.defaultdict` are used constantly in real projects
- `__name__ == "__main__"` prevents code from running when a module is imported

**🎬 Hindi YouTube Playlist:**
> **"Python Tutorial in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Use the `datetime`, `random`, and `math` modules to build a "Daily Utility Script" that displays today's date, a random motivational number, and computes compound interest.

---

## 📅 MONTH 2 — Becoming Professional

---

## ✅ WEEK 5 — OOP (Object-Oriented Programming) (Days 29–35)

### 🎯 Goal
This is the most important conceptual shift in programming. Master OOP — it's used in 90% of professional Python code.

---

### Topic 5.1 — Classes & Objects

**What to Learn:**
- The concept of OOP — modeling the real world in code
- Class vs. Object (blueprint vs. instance)
- Defining a class with `class`
- The `__init__()` method (constructor — runs when object is created)
- `self` — reference to the current instance
- Instance attributes vs. class attributes
- Instance methods
- Creating multiple objects from one class
- `__str__()` and `__repr__()` — string representation of objects
- `__len__()`, `__add__()` — operator overloading (dunder methods)

**Key Concepts:**
- Everything in Python is an object — strings, lists, functions — all are objects
- `self` is not a keyword; it's a convention (you could name it anything)
- Class attributes are shared by all instances; instance attributes are unique per object

**🎬 Hindi YouTube Playlist:**
> **"Python OOP in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
>
> **"OOP in Python Hindi" by Apna College**
> 🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**Practice Exercise:**
Model a `BankAccount` class with attributes: owner, balance, and methods: deposit, withdraw, get_balance. Add validation (can't withdraw more than balance).

---

### Topic 5.2 — Inheritance & Polymorphism

**What to Learn:**
- **Inheritance:** A class can inherit properties and methods from another class
  - Parent class (Base class / Superclass)
  - Child class (Derived class / Subclass): `class Child(Parent):`
  - `super()` function — calling parent class methods
  - Method overriding — redefining parent's method in child
  - Single inheritance, multi-level inheritance
  - Multiple inheritance (one child from multiple parents)
  - Method Resolution Order (MRO) — `ClassName.__mro__`
- **Polymorphism:** Same interface, different behavior
  - Method overriding as polymorphism
  - Duck typing — "If it walks like a duck and quacks like a duck, it's a duck"
  - `isinstance()` and `issubclass()` checks

**Key Concepts:**
- Inheritance promotes code reuse — DRY (Don't Repeat Yourself)
- Multiple inheritance can cause the "Diamond Problem" — MRO resolves it
- Polymorphism makes your code flexible and extensible

**🎬 Hindi YouTube Playlist:**
> **"Python OOP in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Build an Animal class hierarchy: `Animal` → `Dog`, `Cat`, `Bird`. Each animal has `speak()` and `move()` methods with different behavior. Use `super()` in each child class.

---

### Topic 5.3 — Encapsulation & Abstraction

**What to Learn:**
- **Encapsulation:** Hiding internal data, exposing only what's needed
  - Private attributes: `__attribute` (name mangling)
  - Protected attributes: `_attribute` (convention only)
  - Getters and setters (manual approach)
  - `@property` decorator — Pythonic getters
  - `@attribute.setter` — Pythonic setters
  - `@attribute.deleter` — Pythonic deleters
- **Abstraction:** Hiding implementation details, showing only functionality
  - Abstract classes using `abc` module
  - `ABC` base class and `@abstractmethod` decorator
  - Why abstract classes cannot be instantiated directly

**Key Concepts:**
- Python doesn't enforce true private access (unlike Java/C++) — it's convention-based
- `@property` is the Pythonic way to implement getters/setters
- Abstract classes define a contract — all subclasses MUST implement abstract methods

**🎬 Hindi YouTube Playlist:**
> **"Python OOP in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Refactor your `BankAccount` class to use `@property` for balance, with validation in the setter. Add an abstract class `Account` as the base.

---

## ✅ WEEK 6 — File Handling & Error Management (Days 36–42)

### 🎯 Goal
Learn to read, write, and manage files. Learn to handle errors gracefully — critical for production code.

---

### Topic 6.1 — File Handling

**What to Learn:**
- Opening files with `open()`: modes `r`, `w`, `a`, `rb`, `wb`, `r+`
- The `with` statement (context manager) — always use this
- Reading files:
  - `.read()` — entire file as string
  - `.readline()` — one line at a time
  - `.readlines()` — all lines as a list
  - Iterating line by line with `for line in file:`
- Writing to files:
  - `.write(string)` — write text
  - `.writelines(list)` — write multiple lines
- File pointer position: `.tell()`, `.seek()`
- Checking if file exists: `os.path.exists()`, `pathlib.Path.exists()`
- Working with CSV files: `csv` module (`csv.reader`, `csv.writer`, `csv.DictReader`, `csv.DictWriter`)
- Working with JSON files: `json.load()`, `json.dump()`, `json.loads()`, `json.dumps()`
- `pathlib.Path` for modern file path operations

**Key Concepts:**
- Always use `with open()` — it automatically closes the file even if an error occurs
- `w` mode overwrites the file completely; use `a` to append
- JSON is the universal data exchange format — mastering it is essential

**🎬 Hindi YouTube Playlist:**
> **"Python File Handling in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Build a student grade tracker that reads student data from a CSV, calculates average grades, and writes results to a new CSV and a JSON file.

---

### Topic 6.2 — Exception Handling

**What to Learn:**
- What is an exception? (Runtime errors)
- Common built-in exceptions:
  - `ValueError`, `TypeError`, `IndexError`, `KeyError`
  - `FileNotFoundError`, `ZeroDivisionError`
  - `AttributeError`, `NameError`, `ImportError`
  - `StopIteration`, `RecursionError`, `OverflowError`
- `try` block: code that might raise an exception
- `except` block: handle specific exceptions
- Catching multiple exceptions: `except (TypeError, ValueError):`
- Catching all exceptions: `except Exception as e:`
- `else` block: runs if no exception occurred
- `finally` block: always runs (cleanup code)
- Raising exceptions: `raise ValueError("message")`
- Custom exceptions: creating your own exception classes
- Exception hierarchy: `BaseException` → `Exception` → specific exceptions
- Logging errors with the `logging` module (introduction)

**Key Concepts:**
- Never use bare `except:` — always catch specific exceptions
- Use `finally` for cleanup (closing files, database connections)
- Custom exceptions make your code's errors meaningful and descriptive
- The `logging` module is preferred over `print()` for error tracking in production

**🎬 Hindi YouTube Playlist:**
> **"Python Exception Handling in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`
>
> **"Python Error Handling" by Apna College**
> 🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**Practice Exercise:**
Build a robust calculator that handles all possible errors: division by zero, invalid input, overflow, etc. Each error must have a specific, user-friendly message.

---

## ✅ WEEK 7 — Advanced Python Concepts (Days 43–49)

### 🎯 Goal
Master the powerful features that make Python elegant and professional.

---

### Topic 7.1 — Iterators & Generators

**What to Learn:**
- **Iterables:** Objects you can loop over (lists, strings, tuples, dicts, sets)
- **Iterators:** Objects with `__iter__()` and `__next__()` methods
- `iter()` and `next()` built-in functions
- The iteration protocol (how `for` loops work internally)
- Creating custom iterators (implementing `__iter__` and `__next__`)
- `StopIteration` exception
- **Generators:** Functions that use `yield` instead of `return`
  - Generator functions with `yield`
  - Generator expressions: `(x**2 for x in range(10))`
  - Lazy evaluation — values generated on demand (memory efficient)
  - `yield from` — delegating to sub-generators
  - `send()`, `throw()`, `close()` methods on generators
  - Infinite generators (using `while True` with `yield`)
- `itertools` module — advanced iteration tools:
  - `count()`, `cycle()`, `repeat()`
  - `chain()`, `islice()`, `tee()`
  - `product()`, `permutations()`, `combinations()`
  - `groupby()`

**Key Concepts:**
- Generators are memory-efficient — they don't load all data at once
- Use generators for large datasets, file reading line by line, data pipelines
- Generator expressions are the lazy version of list comprehensions

**🎬 Hindi YouTube Playlist:**
> **"Python Advanced Topics in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Write a generator that reads a large log file line by line and yields only lines containing "ERROR". Then use `itertools.islice()` to get the first 10 such errors.

---

### Topic 7.2 — Decorators

**What to Learn:**
- **First-class functions review:** Functions are objects, can be passed around
- **Closures:** A function that remembers variables from its enclosing scope
- What is a decorator? (A function that wraps another function)
- Simple decorator syntax with `@decorator_name`
- Decorators with arguments
- Using `functools.wraps` to preserve function metadata
- Stacking multiple decorators
- Class-based decorators
- Built-in decorators:
  - `@staticmethod` — method that doesn't need `self` or `cls`
  - `@classmethod` — method that takes class (`cls`) as first argument
  - `@property` — reviewed in OOP context
  - `@functools.lru_cache` — caching/memoization decorator
  - `@functools.cached_property` — cached property
- Real-world use cases for decorators:
  - Timing functions
  - Logging function calls
  - Input validation
  - Authentication checks
  - Rate limiting

**Key Concepts:**
- Decorators follow the Open/Closed Principle — open for extension, closed for modification
- `functools.wraps` is mandatory when writing decorators — preserves `__name__`, `__doc__`
- `lru_cache` can dramatically speed up recursive functions (memoization)

**🎬 Hindi YouTube Playlist:**
> **"Python Advanced Topics in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Write three decorators: `@timer` (measures execution time), `@logger` (logs function calls), and `@retry(n)` (retries a function n times on failure). Apply them to real functions.

---

### Topic 7.3 — Context Managers

**What to Learn:**
- What is a context manager? (Objects that manage resources)
- The `with` statement (already used in file handling)
- How context managers work: `__enter__()` and `__exit__()`
- Creating custom context managers using classes
- Creating context managers using `@contextmanager` from `contextlib`
- The `contextlib` module:
  - `contextmanager` decorator
  - `suppress()` — suppress specific exceptions
  - `nullcontext()` — no-op context manager
  - `ExitStack` — dynamic context management
- Real-world use cases:
  - Database connections
  - File handling
  - Thread locks
  - Timing code blocks
  - Temporary directory/file management

**Key Concepts:**
- Context managers guarantee cleanup even if an exception occurs
- `__exit__()` receives exception info — you can suppress or re-raise exceptions
- The `with` statement is the Pythonic way to handle resources

**Practice Exercise:**
Build a `DatabaseConnection` context manager class that simulates connecting/disconnecting from a database. Also create a `Timer` context manager using `@contextmanager`.

---

### Topic 7.4 — Regular Expressions (`re` module)

**What to Learn:**
- What are regular expressions? (Pattern matching for strings)
- Basic regex patterns:
  - `.` — any character except newline
  - `*` — 0 or more
  - `+` — 1 or more
  - `?` — 0 or 1 (optional)
  - `{n}`, `{n,m}` — exact count / range
  - `^` — start of string
  - `$` — end of string
  - `[]` — character class
  - `[^]` — negated character class
  - `\d`, `\w`, `\s` — digits, word chars, whitespace
  - `\D`, `\W`, `\S` — negated versions
  - `|` — OR
  - `()` — capturing groups
  - `(?:)` — non-capturing groups
  - `(?P<name>)` — named groups
- `re` module functions:
  - `re.match()` — match at start of string
  - `re.search()` — search anywhere in string
  - `re.findall()` — return all matches as list
  - `re.finditer()` — return iterator of match objects
  - `re.sub()` — substitute matches
  - `re.split()` — split by pattern
  - `re.compile()` — compile pattern for reuse
- Flags: `re.IGNORECASE`, `re.MULTILINE`, `re.DOTALL`
- Lookahead and lookbehind assertions

**Key Concepts:**
- Regex is a separate mini-language within Python
- Always use raw strings for regex patterns: `r"\d+"`
- Compile patterns with `re.compile()` when using the same pattern multiple times

**🎬 Hindi YouTube Playlist:**
> **"Regular Expressions in Python Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Build a text processor that: validates email addresses, extracts all phone numbers, finds all URLs, and replaces profanity from a given text block.

---

## ✅ WEEK 8 — Professional Python (Days 50–60)

### 🎯 Goal
Write code the way industry professionals write it. Learn testing, type hints, virtual environments, and Git workflow.

---

### Topic 8.1 — Type Hints & Annotations

**What to Learn:**
- What are type hints? (Python 3.5+ PEP 484)
- Variable annotations: `name: str = "Rakib"`
- Function parameter type hints: `def greet(name: str) -> str:`
- Return type annotation: `-> int`
- Types from `typing` module:
  - `List`, `Dict`, `Tuple`, `Set`
  - `Optional[X]` (X or None)
  - `Union[X, Y]` (X or Y)
  - `Any` (any type — avoid overuse)
  - `Callable` (for functions)
  - `TypeVar` (generic types)
  - `Literal` (specific allowed values)
  - `Final` (constant values)
- Python 3.10+ built-in generics: `list[int]`, `dict[str, int]`, `X | Y`
- `dataclasses` module:
  - `@dataclass` decorator
  - `field()` for complex defaults
  - `frozen=True` for immutable dataclasses
  - `__post_init__()` for post-initialization
- `mypy` — static type checker (introduction)

**Key Concepts:**
- Python doesn't enforce type hints at runtime — they're for documentation and tools
- Type hints dramatically improve code readability and catch bugs early
- `dataclasses` eliminate boilerplate for data-holding classes

**🎬 Hindi YouTube Playlist:**
> **"Python Advanced" by Telusko (Hindi)**
> 🔗 `https://www.youtube.com/c/Telusko/playlists`

**Practice Exercise:**
Rewrite your `BankAccount` class as a fully type-annotated `@dataclass` with proper type hints on all methods.

---

### Topic 8.2 — Virtual Environments & Project Structure

**What to Learn:**
- What is a virtual environment? Why it matters
- Creating a virtual environment: `python -m venv venv`
- Activating/deactivating venv (Windows, Mac, Linux)
- `pip` commands:
  - `pip install package`
  - `pip uninstall package`
  - `pip freeze > requirements.txt`
  - `pip install -r requirements.txt`
  - `pip list`, `pip show package`
- `pipenv` — alternative to venv + pip combined
- Professional project structure:
  ```
  my_project/
  ├── src/
  │   └── my_package/
  │       ├── __init__.py
  │       └── module.py
  ├── tests/
  │   └── test_module.py
  ├── docs/
  ├── .gitignore
  ├── requirements.txt
  ├── README.md
  └── setup.py
  ```
- `.gitignore` for Python projects
- Writing a professional `README.md`

**Key Concepts:**
- Never install packages globally for a project — always use virtual environments
- `requirements.txt` ensures reproducibility across different machines
- A good README is the first thing recruiters/employers read about your project

**Practice Exercise:**
Set up a properly structured Python project with a virtual environment, install 3 packages, create `requirements.txt`, and write a professional README. Push everything to GitHub.

---

### Topic 8.3 — Unit Testing

**What to Learn:**
- Why testing? The cost of bugs vs. the cost of tests
- `unittest` module (Python's built-in testing framework):
  - `TestCase` class
  - `setUp()` and `tearDown()` methods
  - Assertion methods: `assertEqual`, `assertNotEqual`, `assertTrue`, `assertFalse`, `assertRaises`, `assertIn`, `assertIsNone`
  - Running tests: `python -m unittest discover`
- `pytest` — the industry standard testing framework:
  - Installing: `pip install pytest`
  - Writing test functions (no class needed)
  - `assert` statements (pytest reimagines them)
  - Fixtures (`@pytest.fixture`)
  - Parametrized tests (`@pytest.mark.parametrize`)
  - Running: `pytest -v`
  - Coverage report: `pytest --cov`
- Test-Driven Development (TDD) concept:
  - Write test first → watch it fail → write code → watch it pass → refactor
- Mocking with `unittest.mock`:
  - `Mock` and `MagicMock`
  - `patch()` decorator and context manager

**Key Concepts:**
- Every function you write should have at least one test
- Good tests: fast, isolated, repeatable, self-validating, timely (F.I.R.S.T.)
- `pytest` is preferred over `unittest` in industry today

**🎬 Hindi YouTube Playlist:**
> **"Python Testing in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**Practice Exercise:**
Write comprehensive tests for your Bank Account and Calculator projects using `pytest`. Achieve 90%+ code coverage.

---

### Topic 8.4 — Concurrency & Parallelism (Introduction)

**What to Learn:**
- Sequential vs. concurrent vs. parallel execution
- **Threading** (`threading` module):
  - `Thread` class, starting and joining threads
  - Thread safety and race conditions
  - `Lock`, `RLock` for synchronization
  - `ThreadPoolExecutor` from `concurrent.futures`
- **Multiprocessing** (`multiprocessing` module):
  - `Process` class
  - `Pool` for parallel task execution
  - `ProcessPoolExecutor` from `concurrent.futures`
  - When to use multiprocessing vs. threading
- **Async I/O** (`asyncio` module):
  - `async def` and `await` keywords
  - Event loop
  - `asyncio.run()`
  - `asyncio.gather()` — running multiple coroutines
  - `aiohttp` for async HTTP requests (introduction)
- GIL — Global Interpreter Lock (why Python threading doesn't give true parallelism for CPU tasks)
- I/O-bound vs. CPU-bound tasks (determines which approach to use)

**Key Concepts:**
- Threading is for I/O-bound tasks (network, file I/O)
- Multiprocessing is for CPU-bound tasks (computation)
- `asyncio` is modern Python's preferred approach for high-concurrency I/O operations

**🎬 Hindi YouTube Playlist:**
> **"Python Multithreading & Asyncio in Hindi" by CodeWithHarry**
> 🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

---

### Topic 8.5 — Working with APIs & HTTP

**What to Learn:**
- What is an API? REST API concepts
- HTTP methods: GET, POST, PUT, DELETE, PATCH
- Status codes: 200, 201, 400, 401, 403, 404, 500
- `requests` library:
  - `requests.get(url)`, `requests.post(url, data={...})`
  - Response: `.status_code`, `.json()`, `.text`, `.content`
  - Query parameters: `params={}`
  - Headers: `headers={}`
  - Authentication: `auth=()`, Bearer tokens
  - Handling timeouts and errors
- `httpx` — modern async-compatible alternative to requests
- Parsing JSON responses
- Environment variables for API keys: `os.environ`, `python-dotenv`
- Working with public APIs (examples: OpenWeatherMap, JSONPlaceholder, CoinGecko)

**Key Concepts:**
- Never hardcode API keys in your code — use environment variables
- Always handle HTTP errors gracefully
- `response.raise_for_status()` raises an exception for 4xx/5xx responses

**Practice Exercise:**
Build a weather app that fetches real weather data from OpenWeatherMap API, handles errors, and displays formatted output.

---

## 🗂️ COMPLETE TOPIC LIST — Quick Reference

### 🟢 Beginner Topics
- Python installation and setup
- Variables and data types (int, float, str, bool, NoneType)
- Input and Output (`print`, `input`, f-strings)
- Arithmetic, comparison, logical, assignment operators
- String methods and manipulation
- `if`, `elif`, `else` conditions
- Ternary expressions
- `for` loops and `range()`
- `while` loops
- `break`, `continue`, `pass`
- Lists and list methods
- Tuples and tuple methods
- Dictionaries and dictionary methods
- Sets and set operations
- `len()`, `min()`, `max()`, `sum()`, `sorted()`

### 🔵 Intermediate Topics
- Functions: parameters, defaults, `*args`, `**kwargs`
- `return` and returning multiple values
- `lambda` functions
- `map()`, `filter()`, `reduce()`
- Recursion and base cases
- Modules: importing, creating, `__name__`
- Standard library: `math`, `random`, `os`, `sys`, `datetime`, `json`, `re`
- File handling: read, write, CSV, JSON
- Exception handling: `try`, `except`, `else`, `finally`
- Custom exceptions
- `collections` module (Counter, defaultdict, deque)
- `itertools` module
- `functools` module
- List, dict, set comprehensions
- Scope: local, global, `nonlocal`

### 🟣 Advanced Topics (OOP)
- Classes and objects
- `__init__`, `self`, instance vs. class attributes
- Instance methods, class methods, static methods
- Inheritance and `super()`
- Multiple inheritance and MRO
- Method overriding and polymorphism
- Encapsulation: `_`, `__` name mangling
- `@property`, `@setter`, `@deleter`
- Abstract classes (`abc` module)
- Magic/Dunder methods (`__str__`, `__repr__`, `__len__`, `__eq__`, etc.)
- Operator overloading

### 🔴 Expert/Professional Topics
- Iterators and the iteration protocol
- Generators and `yield`
- Generator expressions
- `itertools` advanced usage
- Closures and first-class functions
- Decorators (function and class-based)
- `@staticmethod`, `@classmethod`, `@property`, `@lru_cache`
- Context managers and `with`
- `contextlib` module
- Regular expressions (`re` module)
- Type hints and annotations
- `typing` module
- `dataclasses`
- Virtual environments (`venv`, `pip`)
- Unit testing (`unittest`, `pytest`)
- Concurrency: `threading`, `multiprocessing`, `asyncio`
- APIs and `requests` library
- Environment variables and secrets management
- `logging` module (production logging)
- `argparse` (command-line arguments)
- Profiling and optimization (`cProfile`, `timeit`)
- Memory management (garbage collection, `gc` module)
- Metaclasses (awareness level)
- Descriptors (awareness level)
- `__slots__` for memory optimization

---

## 🎬 MASTER PLAYLIST LIST — All Hindi Resources

| # | Channel | Playlist | Best For |
|---|---------|----------|----------|
| 1 | **CodeWithHarry** | Python Tutorial in Hindi | Complete beginner to intermediate journey |
| 2 | **Apna College** | Python Full Course Hindi | Structured, university-level learning |
| 3 | **Telusko** | Python in Hindi | Advanced topics, clean explanations |
| 4 | **Campus X** | Python for Data Science Hindi | Data-focused Python skills |
| 5 | **Durgasoft** | Python in Telugu/Hindi | Extremely detailed, deep explanations |
| 6 | **CodeWithHarry** | OOP in Python Hindi | Object-Oriented Programming focus |

### Direct Playlist Links

**1. CodeWithHarry — Python Tutorial in Hindi (Primary Resource)**
🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg`

**2. Apna College — Python Full Course**
🔗 `https://www.youtube.com/playlist?list=PLfqMhTWNBTe3LtFWcvwpqTkUSlB32kJop`

**3. Telusko — Python in Hindi**
🔗 `https://www.youtube.com/c/Telusko/playlists`
*(Search "Python Hindi" on their channel)*

**4. Campus X — Python & Data Science Hindi**
🔗 `https://www.youtube.com/@campusx-official/playlists`

**5. CodeWithHarry — 100 Days of Code Python**
🔗 `https://www.youtube.com/playlist?list=PLu0W_9lII9agICnQMW7nwEPnQgIRJGH7X`

---

## 🆓 FREE RESOURCES FOR LEARNING PYTHON

### Websites & Documentation
| Resource | URL | Best For |
|----------|-----|----------|
| Python Official Docs | docs.python.org | Reference documentation |
| Real Python | realpython.com | High-quality tutorials in English |
| W3Schools Python | w3schools.com/python | Quick syntax reference |
| GeeksforGeeks Python | geeksforgeeks.org/python | Concept explanations with examples |
| Python.org Tutorial | docs.python.org/3/tutorial | Official beginner guide |
| Programiz | programiz.com/python | Clean, structured learning |

### Practice Platforms (Free)
| Platform | URL | Focus |
|----------|-----|-------|
| HackerRank | hackerrank.com | Python challenges (easy to hard) |
| LeetCode | leetcode.com | DSA problems in Python |
| Codewars | codewars.com | Fun kata-style challenges |
| Exercism | exercism.org | Mentored Python track |
| ProjectEuler | projecteuler.net | Mathematical programming problems |
| CheckIO | checkio.org | Game-based Python puzzles |

### Books (Free/Legal PDFs)
- **"Automate the Boring Stuff with Python"** by Al Sweigart — Free at automatetheboringstuff.com
- **"Python Crash Course"** (library/PDF) — Beginner friendly
- **"Fluent Python"** — Advanced Python (borrow from library)
- **"Think Python"** — Free at greenteapress.com

### Tools
| Tool | Purpose |
|------|---------|
| Jupyter Notebook | Interactive Python environment |
| Google Colab | Free cloud-based Python (no install needed) |
| Replit | Browser-based coding environment |
| Python Tutor | Visualize code execution step by step |

---

## 🚀 GITHUB PORTFOLIO PROJECTS

> Build these projects in order. Each one demonstrates progressively advanced skills.

---

### 📁 Project 1 — Python Utility Toolkit *(Week 2)*
**Skills Demonstrated:** Variables, strings, loops, conditions, functions
**Description:** A collection of small utility programs in one repository
**What to Build:**
- Unit converter (km→miles, kg→lbs, Celsius→Fahrenheit)
- Number pattern printer (triangles, diamonds using loops)
- String operations toolkit (reverse, palindrome, anagram checker)
- Simple quiz game with scoring
**GitHub README Must Include:** Project description, how to run, sample output screenshots

---

### 📁 Project 2 — Contact Book CLI Application *(Week 3)*
**Skills Demonstrated:** Dictionaries, lists, file handling (JSON), functions
**Description:** A command-line contact management system
**Features:**
- Add, view, search, update, delete contacts
- Save contacts to a JSON file (data persists between runs)
- Search by name or phone number
- Export contacts to CSV
**GitHub README Must Include:** Feature list, usage instructions, architecture explanation

---

### 📁 Project 3 — Student Grade Management System *(Week 4)*
**Skills Demonstrated:** OOP, file handling, CSV, exception handling
**Description:** A complete student records system built with OOP
**Features:**
- `Student` class with name, roll number, marks (dict of subjects)
- Calculate GPA, assign grade, rank students
- Read/write data from CSV files
- Handle invalid input with proper exceptions
- Generate summary statistics report
**GitHub README Must Include:** Class diagram, sample data, example output

---

### 📁 Project 4 — Expense Tracker *(Week 5–6)*
**Skills Demonstrated:** OOP, file handling, datetime, data analysis, CSV
**Description:** A personal finance tracker via command line
**Features:**
- Add expenses with category, amount, date, description
- View expenses filtered by date range or category
- Monthly summary report with totals per category
- Export reports to CSV
- Data stored in JSON file
**GitHub README Must Include:** Full feature list, sample session walkthrough

---

### 📁 Project 5 — Weather Dashboard *(Week 7)*
**Skills Demonstrated:** APIs, requests, JSON parsing, error handling, environment variables
**Description:** Fetch real weather data from OpenWeatherMap API
**Features:**
- Search weather by city name
- Display temperature, humidity, wind speed, description
- 5-day forecast
- Proper error handling for invalid cities, API failures
- Store search history in a local file
**GitHub README Must Include:** API setup instructions, `.env` setup, screenshots

---

### 📁 Project 6 — File Organizer Automation Tool *(Week 7–8)*
**Skills Demonstrated:** `os`, `pathlib`, `shutil`, `datetime`, decorators, logging
**Description:** A script that automatically organizes files in a directory
**Features:**
- Scan a folder and sort files by extension into subfolders (Images, Documents, Videos, etc.)
- Handle duplicate filenames
- Log all operations to a log file
- Support undo (move files back to original location)
- `@timer` decorator to measure performance
**GitHub README Must Include:** Before/after screenshots, usage instructions, supported file types

---

### 📁 Project 7 — Password Manager *(Week 8 — Capstone)*
**Skills Demonstrated:** OOP, encryption, file handling, regex, testing, type hints
**Description:** A secure local password manager
**Features:**
- Store passwords encrypted (use `cryptography` library)
- Generate strong random passwords
- Validate password strength using regex
- Master password protection
- Search and retrieve passwords
- Full pytest test suite for all methods
- Proper project structure with virtual environment
**GitHub README Must Include:** Security disclaimer, installation guide, features, test coverage badge

---

## 📝 DAILY STUDY SCHEDULE

### Weekday Schedule (Mon–Fri)
| Time | Activity | Duration |
|------|----------|----------|
| Morning | Watch 1–2 Hindi YouTube videos on current topic | 1 hour |
| Afternoon | Type out all examples from videos, experiment | 45 min |
| Evening | Build the day's practice exercise | 1 hour |
| Night | Push to GitHub + review what you learned | 15 min |

### Weekend Schedule (Sat–Sun)
| Time | Activity | Duration |
|------|----------|----------|
| Morning | Review the entire week's topics | 1 hour |
| Afternoon | Work on the current portfolio project | 2–3 hours |
| Evening | Solve 3–5 challenges on HackerRank or Codewars | 1 hour |
| Night | Plan next week's learning goals | 15 min |

---

## 📊 PROGRESS TRACKER

### Month 1 Checklist
- [ ] Week 1: Python Basics & Strings ✅
- [ ] Week 2: Control Flow & Loops ✅
- [ ] Week 3: Data Structures (List, Tuple, Dict, Set) ✅
- [ ] Week 4: Functions & Modules ✅
- [ ] Project 1 on GitHub ✅
- [ ] Project 2 on GitHub ✅
- [ ] Project 3 on GitHub ✅

### Month 2 Checklist
- [ ] Week 5: OOP (Classes, Inheritance, Polymorphism) ✅
- [ ] Week 6: Encapsulation, File Handling, Error Handling ✅
- [ ] Week 7: Advanced Python (Generators, Decorators, Regex) ✅
- [ ] Week 8: Professional Python (Type hints, Testing, APIs) ✅
- [ ] Project 4 on GitHub ✅
- [ ] Project 5 on GitHub ✅
- [ ] Project 6 on GitHub ✅
- [ ] Project 7 (Capstone) on GitHub ✅

---

## ⚠️ CRITICAL RULES & WARNINGS

> Read these carefully. Most beginners fail because they ignore these.

1. **Do NOT jump ahead.** Each topic builds on the previous. If you skip string methods and go straight to OOP, you will struggle. Follow the order exactly.

2. **Do NOT watch without coding.** Watching tutorials without typing code is the #1 reason people feel like they "understand" but cannot build anything. Close the video every 10 minutes and reproduce what was shown.

3. **Do NOT wait until you "understand everything" before pushing to GitHub.** Push daily, even if the code is small or incomplete. Recruiters look at commit frequency, not just final projects.

4. **Do NOT use AI tools to write your code for you during the learning phase.** Use them to explain concepts you don't understand, never to write practice exercises for you. Self-struggle is how the brain builds real understanding.

5. **Do NOT move to frameworks (Django, Flask, FastAPI) until you complete this roadmap.** Frameworks are built on Python — without strong Python fundamentals, you will be completely lost in any framework.

6. **After this roadmap,** your natural next paths are: Data Science & Machine Learning, Web Development (Django/FastAPI), Automation & Scripting, or System Design. Choose based on your goal.

---

## 🎯 What You Will Be Able to Do After 2 Months

- Write clean, professional Python code following PEP8 standards
- Build fully functional command-line applications
- Work with files, APIs, and external data sources
- Design programs using Object-Oriented principles
- Handle errors gracefully and write reliable, tested code
- Understand and use Python's advanced features (generators, decorators, context managers)
- Manage Python projects professionally (venv, git, requirements.txt)
- Have 6–7 portfolio projects live on GitHub
- Be ready to learn any Python framework or library (Django, Pandas, PyTorch, etc.)

---

*Roadmap created for dedicated self-learners. Consistency over perfection.*
*"The best time to start was yesterday. The second best time is today."*

---

**Total Duration:** 60 Days (2 Months)
**Daily Commitment:** Minimum 3 hours/day
**Primary Language:** Hindi (YouTube) + English (Documentation)
**End Goal:** Job-ready Python Developer Portfolio
