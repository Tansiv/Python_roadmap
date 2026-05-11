# 🐍 60-Day Python to Data Science Roadmap
### From Absolute Beginner → Job-Ready Professional

> **Author:** Senior Python Developer & Data Science Mentor (10+ Years Industry Experience)
> **Goal:** Become job-ready in Python & Data Science within 60 days
> **Commitment:** 3–4 hours/day | Weekends: 5–6 hours

---

## 📌 TABLE OF CONTENTS

| Phase | Duration | Focus |
|-------|----------|-------|
| [Phase 1 – Python Foundations](#phase-1) | Week 1–2 (Days 1–14) | Core Python, syntax, logic |
| [Phase 2 – Intermediate Python](#phase-2) | Week 3–4 (Days 15–28) | OOP, file handling, modules |
| [Phase 3 – Developer Skills](#phase-3) | Week 5–6 (Days 29–42) | DSA, APIs, Git, automation |
| [Phase 4 – Data Science Core](#phase-4) | Week 7–8 (Days 43–56) | NumPy, Pandas, EDA, visualization |
| [Phase 5 – ML & Portfolio](#phase-5) | Days 57–60 | ML basics, portfolio, job prep |

---

## 🏁 BEFORE YOU START — SETUP CHECKLIST

```
✅ Install Python 3.11+ from python.org
✅ Install VS Code + Python Extension
✅ Install Jupyter Notebook: pip install notebook
✅ Create GitHub account at github.com
✅ Install Git from git-scm.com
✅ Join communities: r/learnpython, Python Discord
✅ Create a dedicated study folder structure:
   python-roadmap/
   ├── week1/
   ├── week2/
   ├── projects/
   └── notes/
```

---

## ⚠️ TOP 10 BEGINNER MISTAKES TO AVOID

| # | Mistake | Fix |
|---|---------|-----|
| 1 | Tutorial hell — watching without coding | Code every single example |
| 2 | Skipping error messages | Read errors carefully; they tell you everything |
| 3 | Copying code without understanding | Retype manually and modify it |
| 4 | Not practicing daily | Even 30 minutes daily beats 5 hours on weekends |
| 5 | Learning everything before building | Build mini-projects from week 1 |
| 6 | Ignoring documentation | python.org/docs is your bible |
| 7 | Using Python 2 resources | Always use Python 3.x |
| 8 | Skipping version control | Use Git from day 1 |
| 9 | Not reading others' code | Study GitHub repos actively |
| 10 | Perfectionism before shipping | Done > perfect at the learning stage |

---

---

<a name="phase-1"></a>
# 📘 PHASE 1 — PYTHON FOUNDATIONS
## Week 1 (Days 1–7): Python Basics

---

### 📅 CHAPTER 1 — Environment Setup & Python Basics
**Days 1–3**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| Python installation & IDLE | Setup Python on your OS |
| VS Code / Jupyter setup | Your primary IDE |
| print(), comments, indentation | Python syntax basics |
| Variables & data types | int, float, str, bool, NoneType |
| Type conversion | int(), str(), float(), type() |
| Input/Output | input(), print() with f-strings |
| Basic arithmetic operators | +, -, *, /, //, %, ** |
| String methods | .upper(), .lower(), .strip(), .replace(), len() |

#### 📚 Free Resources

| Resource | Link | Type |
|----------|------|------|
| Python Official Docs | python.org/doc | Documentation |
| CS50P (Harvard) | cs50.harvard.edu/python | Free Course |
| Python.org Tutorial | docs.python.org/3/tutorial | Text |
| W3Schools Python | w3schools.com/python | Interactive |
| Programiz Python | programiz.com/python | Beginner friendly |

#### 🎬 YouTube Playlists

| Channel | Playlist | Language |
|---------|----------|----------|
| freeCodeCamp | Python Full Course for Beginners (4 hrs) | English |
| Corey Schafer | Python Beginner Tutorials | English |
| Code With Harry | Python Tutorial in Hindi | Hindi |
| Apna College | Python Full Course | Hindi |
| Tech With Tim | Python Beginner to Advanced | English |

#### 🛠️ Practice Platforms

```
✅ Replit.com — code in browser
✅ Python.org Shell — quick experiments
✅ Google Colab — notebooks
```

#### 💻 Daily Practice Tasks — Days 1–3

```python
# Day 1 Tasks:
# 1. Print your name, age, city using variables
# 2. Calculate area of a circle with user input
# 3. Convert Celsius to Fahrenheit

# Day 2 Tasks:
# 1. String reversal without built-in reverse
# 2. Check if a number is even or odd
# 3. Find the larger of two numbers

# Day 3 Tasks:
# 1. BMI calculator
# 2. Simple interest calculator
# 3. String: count vowels in a word
```

#### 🚀 Mini Project: Smart Calculator
```
Build: A console calculator that:
- Takes two numbers as input
- Supports +, -, *, /, %, **
- Handles division by zero gracefully
- Uses f-string output formatting
```

---

### 📅 CHAPTER 2 — Control Flow
**Days 4–5**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| if / elif / else | Conditional branching |
| Comparison operators | ==, !=, <, >, <=, >= |
| Logical operators | and, or, not |
| while loops | Iteration with condition |
| for loops | Iterating over ranges/sequences |
| break, continue, pass | Loop control statements |
| range() function | Generating number sequences |
| Nested loops | Loops within loops |

#### 💻 Daily Practice Tasks — Days 4–5

```python
# Day 4 Tasks:
# 1. Print multiplication table for any number
# 2. FizzBuzz (classic interview problem)
# 3. Number guessing game (while loop)
# 4. Print all prime numbers from 1 to 100

# Day 5 Tasks:
# 1. Print star patterns (triangle, pyramid)
# 2. Sum of digits of a number
# 3. Reverse a number using a while loop
# 4. Check if a number is Armstrong (e.g., 153 = 1³+5³+3³)
```

#### 🚀 Mini Project: Number Guessing Game
```
Build:
- Computer picks random number (1–100)
- User gets 7 attempts
- Show "too high" / "too low" hints
- Display remaining attempts
- Show win/lose message with answer
```

---

### 📅 CHAPTER 3 — Data Structures Part 1
**Days 6–7**

#### 🎯 Topics to Learn

| Topic | Methods/Operations |
|-------|-------------------|
| Lists | append, pop, insert, remove, sort, reverse, index, slice |
| Tuples | Immutability, packing/unpacking |
| List comprehension | [x for x in range if condition] |
| Nested lists | 2D arrays / matrices |
| String as sequence | Indexing, slicing, iteration |

#### 💻 Daily Practice Tasks — Days 6–7

```python
# Day 6 Tasks:
# 1. Find max/min in a list without built-ins
# 2. Remove duplicates from a list
# 3. Flatten a nested list
# 4. Reverse a list without .reverse()

# Day 7 Tasks:
# 1. Matrix addition using nested lists
# 2. List comprehension: squares of even numbers 1–50
# 3. Student grade sorter
# 4. Tuple unpacking — swap two variables
```

#### 🚀 Mini Project: Student Grade Manager
```
Build:
- Store student names and marks in a list
- Calculate average, highest, lowest score
- Assign grades (A/B/C/D/F)
- Sort students by grade descending
- Display formatted result table
```

---

## Week 2 (Days 8–14): Python Essentials

---

### 📅 CHAPTER 4 — Data Structures Part 2
**Days 8–10**

#### 🎯 Topics to Learn

| Topic | Key Operations |
|-------|---------------|
| Dictionaries | get, keys, values, items, update, pop, setdefault |
| Sets | union, intersection, difference, issubset, add, remove |
| Dict comprehension | {k: v for k, v in ...} |
| Nested dicts | JSON-like data structures |
| Counter from collections | Most common elements |
| defaultdict | Auto-initializing dict values |

#### 💻 Daily Practice Tasks — Days 8–10

```python
# Day 8 Tasks:
# 1. Word frequency counter using dict
# 2. Phone book CRUD operations
# 3. Find common elements between two lists using sets
# 4. Invert a dictionary (swap key-value)

# Day 9 Tasks:
# 1. Group words by their first letter using defaultdict
# 2. Count vowels and consonants in a sentence
# 3. Find duplicate characters in a string
# 4. Top 3 most frequent words in a paragraph

# Day 10 Tasks:
# 1. Build a simple inventory system using dict
# 2. Convert list of tuples to dict
# 3. Merge two dicts, summing shared key values
# 4. Set operations on two student groups
```

#### 🚀 Mini Project: Contact Book App
```
Build a console Contact Book:
- Add, update, delete, search contacts
- Store name, phone, email in dict
- Save/load from a .txt file (JSON format)
- List all contacts alphabetically
```

---

### 📅 CHAPTER 5 — Functions & Scope
**Days 11–12**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| def, return | Defining and returning from functions |
| Parameters vs arguments | Positional, keyword, default |
| *args and **kwargs | Variable length arguments |
| Lambda functions | Anonymous one-line functions |
| Map, filter, zip | Functional programming |
| Scope: local, global, nonlocal | Variable scoping rules |
| Recursion | Function calling itself |
| Docstrings | Documenting your functions |
| Type hints | def add(a: int, b: int) -> int |

#### 💻 Daily Practice Tasks — Days 11–12

```python
# Day 11 Tasks:
# 1. Fibonacci using recursion
# 2. Factorial using recursion
# 3. Function to check palindrome
# 4. Filter even numbers using filter() + lambda

# Day 12 Tasks:
# 1. Flatten a list using recursion
# 2. Map function: convert Celsius list to Fahrenheit
# 3. Decorator that logs function name and execution time
# 4. Function that accepts *args and returns sorted unique values
```

---

### 📅 CHAPTER 6 — Error Handling & Modules
**Days 13–14**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| try, except, else, finally | Exception handling structure |
| Common exceptions | ValueError, TypeError, KeyError, IndexError |
| raise | Custom exception raising |
| Custom exceptions | class MyError(Exception) |
| import, from...import | Module system |
| Built-in modules | math, random, datetime, os, sys, json, re |
| pip & virtual environments | Package management |
| __name__ == '__main__' | Script vs module behavior |

#### 💻 Daily Practice Tasks — Days 13–14

```python
# Day 13 Tasks:
# 1. Safe division function with proper exception handling
# 2. Age validator with custom exception
# 3. Build a module utils.py with reusable functions
# 4. Use datetime to display days until your birthday

# Day 14 Tasks:
# 1. Password generator using random and string modules
# 2. File size checker using os.path
# 3. Regex: extract all email addresses from a string
# 4. JSON: read and write a config file
```

#### 🚀 Week 2 Real Project: CLI Quiz App
```
Build a Terminal Quiz Application:
- Load questions from a JSON file
- Multiple choice (A/B/C/D)
- Track score and time per question
- Show final score with percentage
- Use functions, error handling, JSON module
- Push to GitHub with README
```

### ✅ WEEK 1–2 MILESTONE CHECKPOINT

```
☐ Can write programs using variables, loops, conditions
☐ Comfortable with all 4 data structures
☐ Can write clean functions with error handling
☐ Understand scope and recursion basics
☐ Built 3+ mini-projects
☐ Code on GitHub (first repo pushed!)
☐ Solved 30+ problems on HackerRank (Easy)
```

---

---

<a name="phase-2"></a>
# 📗 PHASE 2 — INTERMEDIATE PYTHON
## Week 3 (Days 15–21): OOP & File Handling

---

### 📅 CHAPTER 7 — Object-Oriented Programming
**Days 15–18**

#### 🎯 Topics to Learn

| Concept | Description |
|---------|-------------|
| Classes and Objects | Blueprints and instances |
| __init__ constructor | Object initialization |
| Instance vs Class variables | Per-object vs shared attributes |
| Instance methods | Functions belonging to objects |
| Encapsulation | Private (__var) and protected (_var) |
| Inheritance | Single, multiple, multilevel |
| Method overriding | Redefining parent methods |
| super() | Calling parent class methods |
| Polymorphism | Same method, different behavior |
| Abstract classes | abc module, @abstractmethod |
| Dunder/Magic methods | __str__, __repr__, __len__, __eq__, __add__ |
| @property decorator | Getter/setter pattern |
| @classmethod, @staticmethod | Alternative constructors |
| Dataclasses | @dataclass for cleaner models |

#### 📚 Free Resources

| Resource | Link |
|----------|------|
| Corey Schafer OOP Playlist | YouTube — search "Corey Schafer OOP Python" |
| Real Python OOP | realpython.com/python3-object-oriented-programming |
| Python OOP Docs | docs.python.org/3/tutorial/classes.html |

#### 💻 Daily Practice Tasks — Days 15–18

```python
# Day 15: Build a BankAccount class
# - Attributes: owner, balance (private)
# - Methods: deposit, withdraw, get_balance
# - Prevent negative balance with exception

# Day 16: Inheritance — build Employee hierarchy
# - Base class: Employee (name, salary, id)
# - Subclasses: Manager, Developer, Designer
# - Each has unique bonus_calculate() method
# - Override __str__ for each class

# Day 17: Magic methods practice
# - Vector class with __add__, __mul__, __len__, __eq__
# - Fraction class with arithmetic operations
# - Stack class using list, with __len__, __str__

# Day 18: Full OOP system — Library Management
# - Book, Member, Library classes
# - Borrow/return logic with due dates
# - Use @property for read-only attributes
```

#### 🚀 Real Project: Bank Management System (OOP)
```
Build:
├── Account (base): deposit, withdraw, balance
├── SavingsAccount: interest rate, auto-interest
├── CheckingAccount: overdraft limit
├── Customer: name, accounts list, total net worth
├── Bank: register_customer, find_account, generate_report
└── Save data to JSON, load on start
Push to GitHub with full README and class diagram
```

---

### 📅 CHAPTER 8 — File Handling & Regular Expressions
**Days 19–21**

#### 🎯 Topics to Learn

| Topic | Operations |
|-------|-----------|
| Text file I/O | open(), read(), readline(), readlines(), write() |
| File modes | r, w, a, r+, rb, wb |
| with statement | Context manager for safe file handling |
| os & pathlib | File system navigation |
| CSV files | csv module: reader, writer, DictReader, DictWriter |
| JSON files | json.load(), json.dump(), json.loads(), json.dumps() |
| Regular expressions | re.match, re.search, re.findall, re.sub |
| Regex patterns | \d, \w, \s, ^, $, *, +, ?, [], {} |
| Pickle | Serialize Python objects |
| shutil | Copy, move, delete files/dirs |

#### 💻 Daily Practice Tasks — Days 19–21

```python
# Day 19 Tasks:
# 1. Read a text file and count words, lines, characters
# 2. Copy file content to a new file with line numbers added
# 3. Search for a word in a file and report all line numbers
# 4. Write a log system using append mode

# Day 20 Tasks:
# 1. Parse a CSV of students, calculate class average
# 2. Write filtered rows to a new CSV
# 3. Read config.json and update values programmatically
# 4. Convert JSON data to CSV

# Day 21 Tasks:
# 1. Regex: validate email, phone, URL format
# 2. Extract all dates from a text document
# 3. Replace all phone numbers with ***-***-****
# 4. Build a search-replace tool for files
```

#### 🚀 Real Project: Automated Report Generator
```
Build:
- Read raw student data from CSV
- Calculate stats: avg, pass/fail, top 5, bottom 5
- Write summary report to a .txt file
- Save structured results to JSON
- Use regex to validate student IDs
- CLI interface: python report.py --input data.csv --output report.txt
```

---

## Week 4 (Days 22–28): Advanced Python Features

---

### 📅 CHAPTER 9 — Iterators, Generators & Decorators
**Days 22–24**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| Iterators | __iter__, __next__, StopIteration |
| Generators | yield, generator expressions |
| Generator pipelines | Memory-efficient data processing |
| Decorators | Wrapping functions with @decorator |
| Functools | wraps, lru_cache, partial |
| Context managers | __enter__, __exit__, contextlib |
| Closures | Functions remembering their enclosing scope |

#### 💻 Daily Practice Tasks — Days 22–24

```python
# Day 22: Generators
# 1. Infinite counter generator
# 2. Fibonacci generator (memory efficient)
# 3. Read a huge file line by line with generator
# 4. Prime number generator

# Day 23: Decorators
# 1. @timer — measures execution time
# 2. @logger — logs function calls to a file
# 3. @retry(n) — retries function n times on exception
# 4. @cache — simple memoization decorator

# Day 24: Advanced functional
# 1. Build a pipeline using generator chaining
# 2. Context manager for database connection mock
# 3. Use lru_cache to speed up recursive Fibonacci
```

---

### 📅 CHAPTER 10 — Concurrency & Performance
**Days 25–26**

#### 🎯 Topics to Learn

| Topic | Use Case |
|-------|----------|
| threading | I/O-bound tasks (web requests, file ops) |
| multiprocessing | CPU-bound tasks (computation) |
| asyncio | Async/await for concurrent I/O |
| time & timeit | Profiling code performance |
| memory_profiler | Memory usage tracking |
| List vs generator memory | When to use each |

#### 💻 Daily Practice Tasks — Days 25–26

```python
# Day 25: Threading & Async
# 1. Download 5 files concurrently with threading
# 2. Multi-threaded word counter for multiple files
# 3. Async HTTP requests (asyncio + aiohttp)

# Day 26: Performance
# 1. Compare list vs generator memory for 1M items
# 2. Time sorting algorithms: bubble vs quicksort
# 3. Use timeit to benchmark string concatenation methods
```

---

### 📅 CHAPTER 11 — Working with External Libraries
**Days 27–28**

#### 🎯 Topics to Learn

| Library | Purpose |
|---------|---------|
| requests | HTTP API calls |
| BeautifulSoup4 | Web scraping HTML |
| Pillow | Image processing |
| openpyxl | Excel file manipulation |
| sqlite3 | Embedded database |
| SQLAlchemy | ORM for databases |
| dotenv | Environment variables |

#### 🚀 Week 4 Real Project: Web Scraper + Data Saver
```
Build:
- Scrape product names, prices, ratings from books.toscrape.com
- Parse with BeautifulSoup4
- Store in SQLite database using sqlite3
- Export to Excel with openpyxl
- Schedule daily run with schedule library
- Full error handling + logging
Push to GitHub: "web-scraper-project"
```

### ✅ WEEK 3–4 MILESTONE CHECKPOINT

```
☐ Can design class hierarchies using OOP principles
☐ Comfortable reading/writing CSV, JSON, text files
☐ Understand decorators and generators deeply
☐ Built a Bank System and Web Scraper
☐ 2 solid GitHub projects with READMEs
☐ Solved 50+ problems on LeetCode/HackerRank
☐ Comfortable using pip, venv, requirements.txt
```

---

---

<a name="phase-3"></a>
# 📙 PHASE 3 — DEVELOPER SKILLS
## Week 5 (Days 29–35): DSA + Git + APIs

---

### 📅 CHAPTER 12 — Data Structures & Algorithms (DSA Basics)
**Days 29–32**

#### 🎯 Topics to Learn

| Category | Topics |
|----------|--------|
| Arrays & Strings | Two pointers, sliding window, anagram problems |
| Linked Lists | Singly, doubly, reverse, detect cycle |
| Stack & Queue | Using lists and deque, valid parentheses |
| Hash Maps | Frequency count, two-sum pattern |
| Recursion & Backtracking | N-Queens, permutations, subsets |
| Sorting | Bubble, insertion, selection, merge, quick |
| Searching | Binary search and variants |
| Time/Space Complexity | Big O notation, best/worst/average |
| Basic Trees | Binary tree, BFS, DFS, level-order traversal |

#### 📚 Free Resources

| Resource | Type |
|----------|------|
| NeetCode.io | Video solutions + roadmap |
| GeeksforGeeks | Text explanations |
| CS Dojo — Big O | YouTube |
| Abdul Bari Algorithms | YouTube (English) |
| Striver's A2Z DSA Sheet | Structured problem list |

#### 💻 Daily DSA Practice — Days 29–32

```
Day 29 — Arrays:
☐ Two Sum (LeetCode #1)
☐ Maximum Subarray (Kadane's Algorithm)
☐ Move Zeroes
☐ Rotate Array

Day 30 — Strings & Hashing:
☐ Valid Anagram
☐ Group Anagrams
☐ Longest Substring Without Repeating Characters
☐ First Unique Character

Day 31 — Stack/Queue/Linked List:
☐ Valid Parentheses
☐ Min Stack
☐ Reverse Linked List
☐ Detect Cycle in Linked List

Day 32 — Sorting & Searching:
☐ Binary Search
☐ Find First and Last Position
☐ Merge Sorted Arrays
☐ Kth Largest Element
```

#### Practice Platforms

| Platform | Focus |
|----------|-------|
| LeetCode | Interview-style problems |
| HackerRank | Structured learning |
| Codeforces | Competitive programming |
| GeeksforGeeks | DSA explanations + practice |
| NeetCode 150 | Curated interview prep list |

---

### 📅 CHAPTER 13 — Git & GitHub (Version Control)
**Days 33–34**

#### 🎯 Topics to Learn

| Command | Description |
|---------|-------------|
| git init | Initialize repository |
| git add, git commit | Stage and save changes |
| git status, git log | Check state and history |
| git branch, git checkout | Create and switch branches |
| git merge, git rebase | Combine branches |
| git pull, git push | Sync with remote |
| git clone | Copy a repository |
| git stash | Temporarily save changes |
| git diff | View code differences |
| .gitignore | Exclude files from tracking |
| Pull Requests | Code review workflow |
| Git Flow | Feature → dev → main strategy |

#### 📚 Free Resources

| Resource | Link |
|----------|------|
| Pro Git Book | git-scm.com/book/en/v2 |
| GitHub Skills | skills.github.com |
| Atlassian Git Tutorials | atlassian.com/git/tutorials |
| The Odin Project (Git) | theodinproject.com |

#### 🎬 YouTube

| Channel | Playlist |
|---------|----------|
| Kunal Kushwaha | Git & GitHub Full Course (Hindi/English) |
| freeCodeCamp | Git and GitHub for Beginners |
| The Coding Train | Git for Poets |

#### 💻 Git Practice Tasks — Days 33–34

```bash
# Day 33: Git Basics
git init my-project
git add .
git commit -m "Initial commit"
git remote add origin <github-url>
git push -u origin main

# Create branches:
git checkout -b feature/login
# Make changes, commit, merge to main

# Day 34: Collaboration workflow
# 1. Fork a public repo on GitHub
# 2. Clone it, make a fix, push to your fork
# 3. Open a Pull Request with proper description
# 4. Add .gitignore for Python projects
# 5. Write a professional README.md
```

#### 📝 GitHub README Template

```markdown
# Project Name
Brief one-line description

## 🚀 Demo
[Link to demo / screenshot]

## 📦 Installation
pip install -r requirements.txt

## 🛠️ Usage
python main.py --input data.csv

## 📁 Project Structure
project/
├── main.py
├── utils/
└── data/

## 🤝 Contributing
Pull requests are welcome.

## 📄 License
MIT
```

---

### 📅 CHAPTER 14 — REST APIs & Web Requests
**Days 35–36**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| HTTP methods | GET, POST, PUT, DELETE |
| Status codes | 200, 201, 400, 401, 404, 500 |
| requests library | get, post, headers, params, auth |
| JSON responses | .json(), parsing nested data |
| API authentication | API keys, Bearer tokens, OAuth |
| Rate limiting | Handling 429 errors, backoff |
| FastAPI basics | Build your own API endpoint |
| Environment variables | Never hardcode API keys |

#### 🔑 Free Public APIs to Practice

| API | Use Case |
|-----|----------|
| OpenWeatherMap | Weather data |
| NewsAPI | Latest news articles |
| REST Countries | Country information |
| JSONPlaceholder | Fake test API |
| CoinGecko | Cryptocurrency prices |
| NASA API | Space data & images |
| GitHub API | Repository data |

#### 💻 API Practice Tasks — Day 35–36

```python
# Task 1: Weather Dashboard
import requests

API_KEY = "your_key"
city = input("Enter city: ")
url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric"
response = requests.get(url)
data = response.json()
print(f"Temp: {data['main']['temp']}°C")
print(f"Feels like: {data['main']['feels_like']}°C")
print(f"Description: {data['weather'][0]['description']}")

# Task 2: GitHub Profile Analyzer
# - Fetch user repos, stars, languages used
# - Find most starred repo
# - Display in formatted table

# Task 3: Currency Converter
# - Fetch exchange rates from exchangerate-api.com
# - Convert any currency to any other
# - CLI interface
```

#### 🚀 Real Project: Weather + News Dashboard CLI
```
Build a terminal dashboard that:
- Fetches weather for any city (OpenWeatherMap)
- Shows top 5 news headlines (NewsAPI)
- Displays crypto prices (CoinGecko)
- Refreshes every 60 seconds
- Stores history in SQLite
- Uses .env for API keys
```

---

## Week 6 (Days 37–42): Automation & Advanced Dev

---

### 📅 CHAPTER 15 — Python Automation
**Days 37–39**

#### 🎯 Topics to Learn

| Tool | Use Case |
|------|----------|
| os, shutil, pathlib | File & folder operations |
| schedule | Cron-like task scheduling |
| Selenium | Browser automation |
| PyAutoGUI | Desktop GUI automation |
| smtplib | Send automated emails |
| openpyxl | Excel automation |
| watchdog | File system monitoring |
| subprocess | Run system commands |

#### 💻 Automation Practice Tasks — Days 37–39

```python
# Day 37: File Automation
# 1. Auto-organize Downloads folder by file type
# 2. Rename 100 files with sequential numbering
# 3. Find and delete duplicate files by MD5 hash
# 4. Auto-backup folder to zip with timestamp

# Day 38: Excel & Email Automation
# 1. Generate Excel report from CSV data
# 2. Send email with Excel attachment
# 3. Read emails and save important ones to CSV
# 4. Create monthly report from multiple CSVs

# Day 39: Browser Automation
# 1. Auto-login to a website using Selenium
# 2. Scrape dynamic content (JavaScript-rendered)
# 3. Auto-fill a web form
# 4. Screenshot a webpage programmatically
```

#### 🚀 Real Project: File Organizer Bot
```
Build:
- Watch a folder for new files (watchdog)
- Auto-sort by type (images, docs, videos, code)
- Rename files with date prefix
- Log all operations to a CSV file
- Send daily email summary with stats
- Run as a background service
Push to GitHub: "smart-file-organizer"
```

---

### 📅 CHAPTER 16 — Databases & SQL
**Days 40–42**

#### 🎯 Topics to Learn

| Topic | Tool |
|-------|------|
| SQL basics | SELECT, INSERT, UPDATE, DELETE |
| Filtering & sorting | WHERE, ORDER BY, LIMIT |
| Joins | INNER, LEFT, RIGHT, FULL |
| Aggregations | COUNT, SUM, AVG, GROUP BY, HAVING |
| SQLite with Python | sqlite3 module |
| SQLAlchemy ORM | Models, sessions, queries |
| PostgreSQL basics | psycopg2 connector |
| Database design | Normalization, relationships, indexes |

#### 💻 Database Practice Tasks — Days 40–42

```python
# Day 40: SQLite CRUD
# Build a complete TODO app with SQLite:
# - Create tasks table
# - Add, view, complete, delete tasks
# - Filter by status, date
# - Persistent storage

# Day 41: SQL Queries Practice
# Use a sample database (Chinook or Northwind):
# - Top 10 customers by revenue
# - Monthly sales trend
# - Products with no orders
# - Average order value by country

# Day 42: SQLAlchemy ORM
# Refactor the TODO app using SQLAlchemy:
# - Define Task model
# - Use session.add(), session.query()
# - Relationships between User and Task
```

### ✅ WEEK 5–6 MILESTONE CHECKPOINT

```
☐ Solved 80+ LeetCode/HackerRank problems
☐ Comfortable with Git branching workflow
☐ Built and consumed REST APIs
☐ Automated at least 2 real tasks
☐ Comfortable with SQL queries and SQLite
☐ 4+ GitHub repos with proper READMEs
☐ Can explain Big O notation clearly
```

---

---

<a name="phase-4"></a>
# 📊 PHASE 4 — DATA SCIENCE CORE
## Week 7 (Days 43–49): NumPy, Pandas & EDA

---

### 📅 CHAPTER 17 — NumPy (Numerical Python)
**Days 43–44**

#### 🎯 Topics to Learn

| Topic | Operations |
|-------|-----------|
| ndarray creation | np.array, zeros, ones, eye, linspace, arange, random |
| Array attributes | shape, dtype, ndim, size |
| Indexing & slicing | 1D, 2D, fancy indexing, boolean masking |
| Array operations | Element-wise arithmetic, broadcasting |
| Math functions | np.sum, mean, std, min, max, cumsum |
| Linear algebra | np.dot, np.linalg (inv, det, eig) |
| Reshaping | reshape, transpose, flatten, ravel |
| Stacking | vstack, hstack, concatenate |
| Performance | Vectorization vs Python loops |

#### 💻 NumPy Practice Tasks — Days 43–44

```python
# Day 43: NumPy Foundations
import numpy as np

# 1. Create a 5x5 magic square array
# 2. Normalize an array to [0, 1] range
# 3. Replace negative values with 0 (boolean mask)
# 4. Compute moving average of a 1D array
# 5. Matrix multiplication A @ B manually verified

# Day 44: Applied NumPy
# 1. Simulate 10,000 dice rolls, plot distribution
# 2. Implement linear regression from scratch using np.linalg
# 3. Image as numpy array: grayscale conversion
# 4. Benchmark: NumPy sum vs Python sum (1M elements)
```

---

### 📅 CHAPTER 18 — Pandas (Data Manipulation)
**Days 45–47**

#### 🎯 Topics to Learn

| Topic | Operations |
|-------|-----------|
| Series & DataFrame | Creating, indexing, attributes |
| Reading data | read_csv, read_excel, read_json, read_sql |
| Data inspection | head, tail, info, describe, shape, dtypes |
| Selecting data | loc, iloc, column selection, boolean filtering |
| Handling missing data | isnull, fillna, dropna, interpolate |
| Data cleaning | rename, replace, drop, duplicated, drop_duplicates |
| Applying functions | apply, map, applymap, lambda |
| Grouping & aggregation | groupby, agg, pivot_table, crosstab |
| Merging & joining | merge, join, concat |
| Time series | pd.to_datetime, resample, rolling, shift |
| String operations | str.contains, str.split, str.extract |

#### 📚 Free Resources

| Resource | Type |
|----------|------|
| Pandas Official Docs | pandas.pydata.org |
| Kaggle Pandas Course | kaggle.com/learn/pandas |
| Real Python Pandas | realpython.com |
| Keith Galli Pandas YouTube | YouTube |

#### 💻 Pandas Practice Tasks — Days 45–47

```python
# Day 45: DataFrame Basics
# Dataset: Titanic (from Kaggle / seaborn)
# 1. Load and inspect: shape, dtypes, head, describe
# 2. Find % of missing values per column
# 3. Filter: male survivors over age 30 in 1st class
# 4. Add column: FamilySize = SibSp + Parch + 1
# 5. Survival rate by Pclass and Sex using groupby

# Day 46: Data Cleaning
# Dataset: Dirty sales data (messy CSV)
# 1. Standardize column names (lowercase, no spaces)
# 2. Fix date formats using pd.to_datetime
# 3. Handle outliers in Price column (IQR method)
# 4. Fill missing values with median (numerical) and mode (categorical)
# 5. Remove duplicates, validate data types

# Day 47: Advanced Pandas
# Dataset: Sales + Customer data (two CSVs)
# 1. Merge on customer ID
# 2. Pivot table: revenue by region and quarter
# 3. Rolling 7-day average of daily sales
# 4. String: extract area code from phone number column
# 5. Export cleaned data to Excel with formatting
```

---

### 📅 CHAPTER 19 — Data Visualization
**Days 48–49**

#### 🎯 Topics to Learn

| Library | Best For |
|---------|----------|
| Matplotlib | Full control, subplots, custom styling |
| Seaborn | Statistical plots (heatmap, pairplot, violin) |
| Plotly | Interactive charts for dashboards |
| Pandas .plot() | Quick exploratory plots |

#### Chart Selection Guide

| Data Goal | Chart Type |
|-----------|-----------|
| Distribution | Histogram, KDE plot, Boxplot |
| Comparison | Bar chart, Grouped bar |
| Relationship | Scatter plot, Bubble chart |
| Composition | Pie chart, Stacked bar |
| Trend over time | Line chart, Area chart |
| Correlation matrix | Heatmap |
| Feature relationships | Pairplot |

#### 💻 Visualization Practice Tasks — Days 48–49

```python
# Day 48: Matplotlib & Seaborn
# Dataset: Titanic

# 1. Distribution of passenger age (histogram + KDE)
# 2. Survival rate by gender (grouped bar chart)
# 3. Fare distribution by class (boxplot)
# 4. Correlation heatmap of numerical features
# 5. Survival rate by age group (custom bins)

# Day 49: Interactive & Professional Plots
# Dataset: COVID-19 / Global Sales

# 1. Plotly line chart: daily cases over time (interactive)
# 2. Animated bar chart race using Plotly
# 3. Multi-subplot dashboard (matplotlib GridSpec)
# 4. Save all plots at 300 DPI with proper labels
```

#### Visualization Best Practices

```
✅ Always label axes and add titles
✅ Use color palettes suited for colorblind users (ColorBrewer)
✅ Don't use 3D pie charts — they distort data
✅ Add data source and date to plots
✅ Less is more — remove unnecessary gridlines, borders
✅ Use consistent color coding across related plots
✅ Export at 300 DPI for reports/publications
```

---

## Week 8 (Days 50–56): EDA Projects + Statistics

---

### 📅 CHAPTER 20 — Statistics for Data Science
**Days 50–51**

#### 🎯 Topics to Learn

| Topic | Description |
|-------|-------------|
| Descriptive stats | Mean, median, mode, variance, std dev, IQR |
| Probability basics | Events, probability rules, Bayes theorem |
| Distributions | Normal, binomial, Poisson, uniform |
| Hypothesis testing | Null/alternative hypothesis, p-value, α |
| t-test | One-sample, two-sample, paired |
| Chi-square test | Categorical variable independence |
| Correlation | Pearson, Spearman, r value interpretation |
| Central Limit Theorem | Why it matters in ML |
| Confidence intervals | What 95% CI actually means |

#### 📚 Resources

| Resource | Type |
|----------|------|
| StatQuest with Josh Starmer | YouTube (essential!) |
| Khan Academy Statistics | YouTube |
| Think Stats (free book) | greenteapress.com |
| scipy.stats documentation | scipy.org |

#### 💻 Statistics Practice Tasks — Days 50–51

```python
from scipy import stats
import numpy as np

# Day 50: Descriptive + Probability
# 1. Compute all descriptive stats for a sales dataset
# 2. Identify and handle outliers using Z-score and IQR
# 3. Plot distribution of heights — test for normality (Shapiro-Wilk)
# 4. Simulate binomial distribution: 1000 coin flips

# Day 51: Hypothesis Testing
# 1. t-test: Is average revenue different between two cities?
# 2. Chi-square: Is product preference independent of age group?
# 3. Pearson correlation: Does ad spend correlate with sales?
# 4. ANOVA: Compare average salary across 3 departments
```

---

### 📅 CHAPTER 21 — Complete EDA Project
**Days 52–56**

#### 🚀 Real EDA Project: End-to-End Analysis

```
Choose ONE dataset from:
- Kaggle: Titanic, House Prices, Netflix Movies, Airbnb NYC
- UCI ML Repository
- Our World in Data

Complete EDA Workflow:
1. Data Loading & Initial Inspection
   - Shape, dtypes, head, describe, info
   
2. Data Quality Assessment
   - Missing value analysis (heatmap)
   - Duplicate detection
   - Data type validation
   
3. Univariate Analysis
   - Distribution of each feature
   - Outlier detection (boxplots, IQR, Z-score)
   
4. Bivariate Analysis
   - Numerical vs Numerical: scatter, correlation
   - Categorical vs Numerical: boxplot, violin, groupby
   - Categorical vs Categorical: crosstab, chi-square
   
5. Multivariate Analysis
   - Pairplot, correlation heatmap
   - Feature interaction plots
   
6. Business Insights
   - 5–10 specific actionable findings
   - Visualizations for each insight
   
7. Data Preprocessing Summary
   - What needs cleaning before ML
   
8. Notebook Presentation
   - Markdown explanations for every step
   - Professional plots
   - Summary dashboard

Deliverable: Jupyter Notebook pushed to GitHub + Kaggle submission
```

### ✅ WEEK 7–8 MILESTONE CHECKPOINT

```
☐ NumPy vectorization — no more Python loops for math
☐ Can clean any messy dataset with Pandas
☐ Understand and apply 10+ chart types correctly
☐ Perform basic hypothesis tests and interpret p-values
☐ Completed a full EDA project on Kaggle
☐ Notebook on GitHub with professional README
☐ Can explain any visualization to a non-technical audience
```

---

---

<a name="phase-5"></a>
# 📕 PHASE 5 — ML BASICS + PORTFOLIO
## Days 57–60: Machine Learning Introduction & Job Readiness

---

### 📅 CHAPTER 22 — Machine Learning Fundamentals
**Days 57–58**

#### 🎯 ML Concepts to Learn

| Concept | Description |
|---------|-------------|
| Types of ML | Supervised, unsupervised, reinforcement |
| Train/test split | sklearn train_test_split |
| Overfitting/underfitting | Bias-variance tradeoff |
| Feature scaling | StandardScaler, MinMaxScaler |
| Encoding | LabelEncoder, OneHotEncoder |
| Cross-validation | k-Fold, StratifiedKFold |
| Evaluation metrics | Accuracy, precision, recall, F1, RMSE, R² |
| Linear Regression | Fit, predict, coefficients |
| Logistic Regression | Classification, sigmoid |
| Decision Trees | Splits, depth, feature importance |
| Random Forest | Ensemble of trees |
| k-Means Clustering | Unsupervised grouping |
| Pipeline | Preprocessing + model in one object |

#### 📚 Free Resources

| Resource | Link |
|----------|------|
| Andrew Ng ML Course | coursera.org (audit free) |
| Kaggle ML Courses | kaggle.com/learn |
| Sklearn User Guide | scikit-learn.org |
| Hands-On ML (free) | github.com/ageron/handson-ml3 |
| StatQuest ML | YouTube — StatQuest |

#### 🎬 YouTube

| Channel | Focus |
|---------|-------|
| Krish Naik | Hindi/English — full ML tutorials |
| Codebasics | Hindi — end-to-end ML projects |
| Sentdex | Practical Python ML |
| 3Blue1Brown (Neural Networks) | Visual intuition |

#### 💻 ML Practice Tasks — Days 57–58

```python
# Day 57: Regression
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline

# Project: House Price Prediction
# 1. Load housing data
# 2. EDA + feature selection
# 3. Handle missing values + scale features
# 4. Train Linear & Random Forest Regression
# 5. Compare RMSE, R² scores
# 6. Plot actual vs predicted

# Day 58: Classification
# Project: Titanic Survival Prediction
# 1. Feature engineering (Title from Name, FamilySize)
# 2. Encode categoricals
# 3. Train Logistic Regression, Decision Tree, Random Forest
# 4. Confusion matrix + classification report
# 5. ROC-AUC curve comparison
# 6. Hyperparameter tuning with GridSearchCV
```

#### Complete ML Pipeline Template

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

# Define transformers
numeric_transformer = Pipeline([('scaler', StandardScaler())])
categorical_transformer = Pipeline([('encoder', OneHotEncoder(handle_unknown='ignore'))])

preprocessor = ColumnTransformer([
    ('num', numeric_transformer, numeric_features),
    ('cat', categorical_transformer, categorical_features)
])

# Full pipeline
model = Pipeline([
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(n_estimators=100, random_state=42))
])

# Train and evaluate
model.fit(X_train, y_train)
scores = cross_val_score(model, X, y, cv=5, scoring='f1')
print(f"F1: {scores.mean():.4f} ± {scores.std():.4f}")
```

---

### 📅 CHAPTER 23 — Portfolio Building & Job Readiness
**Days 59–60**

---

## 🗂️ GITHUB PORTFOLIO: 10 Project Ideas

| # | Project | Skills Demonstrated | Difficulty |
|---|---------|--------------------|----|
| 1 | CLI Quiz App | Functions, JSON, file I/O | ⭐ |
| 2 | Contact Book | OOP, CRUD, SQLite | ⭐⭐ |
| 3 | Web Scraper | requests, BS4, CSV | ⭐⭐ |
| 4 | File Organizer Bot | os, shutil, automation | ⭐⭐ |
| 5 | Weather + News Dashboard | APIs, .env, argparse | ⭐⭐ |
| 6 | Bank Management System | Advanced OOP, inheritance | ⭐⭐ |
| 7 | Titanic EDA + ML | Pandas, sklearn, visualization | ⭐⭐⭐ |
| 8 | House Price Predictor | Regression, pipeline, deployment | ⭐⭐⭐ |
| 9 | Customer Churn Analysis | Full EDA + classification + report | ⭐⭐⭐ |
| 10 | Automated Report Generator | Pandas + openpyxl + email | ⭐⭐⭐ |

---

## 📝 INDUSTRY CODING PRACTICES CHECKLIST

```
Code Quality:
☐ Follow PEP8 (use Black formatter, Flake8 linter)
☐ Meaningful variable/function names (no x, y, temp)
☐ Docstrings for every function and class
☐ Type hints for all function signatures
☐ Maximum function length: ~30 lines (single responsibility)

Project Structure:
☐ Proper folder structure with separation of concerns
☐ requirements.txt (pip freeze > requirements.txt)
☐ .gitignore (exclude .env, __pycache__, .ipynb_checkpoints)
☐ README.md with demo, installation, usage
☐ config.py or .env for all configuration

Security:
☐ NEVER commit API keys or passwords
☐ Use python-dotenv for secrets
☐ Validate and sanitize all user inputs

Testing:
☐ Write unit tests with pytest
☐ Test edge cases and error conditions
☐ Aim for >70% test coverage

Documentation:
☐ Inline comments for complex logic
☐ Docstrings in Google or NumPy style
☐ Changelog for version updates
```

---

## 💼 JOB READINESS CHECKLIST

```
GitHub Profile:
☐ Professional profile photo and bio
☐ 6+ pinned repositories with clear READMEs
☐ Consistent commit history (green activity graph)
☐ Contribution to at least 1 open-source project

Resume / CV:
☐ List 3-5 Python projects with GitHub links
☐ Skills section: Python, Pandas, NumPy, SQL, Git, APIs
☐ Add any Kaggle competition ranking
☐ Include certifications (CS50P, Google Data Analytics, Kaggle)

LinkedIn:
☐ Add projects to "Projects" section with links
☐ Skills endorsements (Python, Data Analysis)
☐ Connect with 50+ data professionals
☐ Post 2-3 project writeups as LinkedIn articles

Interview Prep:
☐ Practice 150+ LeetCode Easy/Medium problems
☐ Study 50 common Python interview questions
☐ Know how to explain your projects in 2 minutes
☐ Practice mock interviews on Pramp / Interviewing.io
```

---

## 🏆 FREE CERTIFICATIONS TO ADD TO RESUME

| Certification | Provider | Time |
|---------------|----------|------|
| CS50P — Python | Harvard (edX) | 10 weeks |
| Python for Everybody | Coursera (audit) | 8 weeks |
| Pandas, ML, SQL | Kaggle Learn | 2–5 hrs each |
| Google Data Analytics | Coursera (audit) | 6 months |
| Microsoft DA-100 Prep | Microsoft Learn | Free |

---

## 📅 COMPLETE 60-DAY SCHEDULE OVERVIEW

| Week | Days | Focus | Key Deliverable |
|------|------|-------|----------------|
| Week 1 | 1–7 | Python basics, data types, control flow | Calculator, Quiz App |
| Week 2 | 8–14 | Dicts, sets, functions, errors, modules | CLI Quiz App on GitHub |
| Week 3 | 15–21 | OOP, file handling, CSV, JSON, regex | Bank System + Report Generator |
| Week 4 | 22–28 | Generators, decorators, concurrency, DB | Web Scraper + SQLite app |
| Week 5 | 29–35 | DSA basics, Git workflow, REST APIs | Weather Dashboard API |
| Week 6 | 36–42 | Automation, Excel, Selenium, SQL | File Organizer Bot |
| Week 7 | 43–49 | NumPy, Pandas, data visualization | EDA Notebook (Kaggle) |
| Week 8 | 50–56 | Statistics, complete EDA project | Titanic full analysis |
| Days 57–60 | 57–60 | ML pipeline, portfolio polish, prep | House Price Predictor |

---

## 📊 DAILY ROUTINE TEMPLATE

```
Morning (1.5 hrs):
├── 30 min — Review yesterday's code
├── 30 min — Learn new concept (video/docs)
└── 30 min — Write code from scratch (no copy-paste)

Afternoon/Evening (2 hrs):
├── 45 min — Problem solving (LeetCode / HackerRank)
├── 45 min — Work on current project
└── 30 min — Push to GitHub with meaningful commit message

Night (30 min):
├── Review what you learned
├── Write 3 bullet points in your notes
└── Plan tomorrow's topics
```

---

## 🎯 FINAL MILESTONES SUMMARY

| Milestone | Day | Evidence |
|-----------|-----|----------|
| 🔷 First Python script | Day 1 | Hello World + Calculator |
| 🔷 First GitHub push | Day 7 | Quiz App repository |
| 🔷 OOP mastery | Day 18 | Bank System with 3 class types |
| 🔷 File & API expert | Day 36 | Weather dashboard working |
| 🔷 Automation working | Day 39 | File organizer running live |
| 🔷 DSA foundation | Day 35 | 100 LeetCode problems solved |
| 🔷 First EDA notebook | Day 52 | Kaggle notebook published |
| 🔷 First ML model | Day 58 | Titanic predictor > 80% accuracy |
| 🔷 Portfolio complete | Day 60 | 8+ GitHub repos, LinkedIn updated |
| 🏆 JOB READY | Day 60 | Apply confidently! |

---

## 🔗 MASTER RESOURCE LIST

### Learning Platforms
| Platform | URL | Cost |
|----------|-----|------|
| Kaggle | kaggle.com/learn | Free |
| freeCodeCamp | freecodecamp.org | Free |
| CS50 Harvard | cs50.harvard.edu/python | Free |
| Real Python | realpython.com | Free + Paid |
| The Odin Project | theodinproject.com | Free |

### Practice Platforms
| Platform | URL | Focus |
|----------|-----|-------|
| LeetCode | leetcode.com | DSA + Interviews |
| HackerRank | hackerrank.com | Structured learning |
| Kaggle | kaggle.com | Data Science |
| Codewars | codewars.com | Fun challenges |
| Exercism | exercism.org | Mentored practice |

### YouTube Channels (Must Follow)
| Channel | Language | Best For |
|---------|----------|----------|
| Corey Schafer | English | Python (best for beginners) |
| Tech With Tim | English | Projects |
| freeCodeCamp | English | Full courses |
| Krish Naik | Hindi/English | ML & DS |
| Code With Harry | Hindi | Python Hindi |
| Apna College | Hindi | DSA + Python |
| Codebasics | Hindi/English | Data Science projects |
| StatQuest | English | Statistics & ML intuition |
| 3Blue1Brown | English | Math & neural net visualization |

### Essential Python Libraries
| Library | Command | Use |
|---------|---------|-----|
| NumPy | pip install numpy | Array computing |
| Pandas | pip install pandas | Data manipulation |
| Matplotlib | pip install matplotlib | Plotting |
| Seaborn | pip install seaborn | Statistical viz |
| Scikit-learn | pip install scikit-learn | Machine learning |
| Requests | pip install requests | HTTP/APIs |
| BeautifulSoup4 | pip install beautifulsoup4 | Web scraping |
| FastAPI | pip install fastapi | Building APIs |
| SQLAlchemy | pip install sqlalchemy | Database ORM |
| Pytest | pip install pytest | Testing |

---

> **"The best time to start was yesterday. The second best time is now."**
>
> You have everything you need. No more planning — open your terminal, install Python, and write your first line of code today. 60 days from now, you will not recognize your own skill level.
>
> 💪 **Good luck. Commit every day. Ship every week. Learn forever.**

---
*Roadmap Version 1.0 | Generated for self-study | Resources verified as of 2025*
