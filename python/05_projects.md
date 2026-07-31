# Python Resources

## 01 — Number Guessing Game

```python
import random

secret = random.randint(1, 100)

while True:
    guess = int(input("Guess the number: "))

    if guess == secret:
        print("Correct!")
        break
    elif guess < secret:
        print("Too low!")
    else:
        print("Too high!")
```

## 02 — To-Do List

```python
tasks = []

while True:
    command = input("add, list, done, or quit: ")

    if command == "add":
        tasks.append(input("Task: "))

    elif command == "list":
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")

    elif command == "done":
        index = int(input("Task number: ")) - 1
        tasks.pop(index)

    elif command == "quit":
        break
```

## 03 — Password Generator

```python
import secrets
import string

characters = string.ascii_letters + string.digits + string.punctuation

password = "".join(secrets.choice(characters) for _ in range(16))

print(password)
```

## 04 — Countdown Timer

```python
import time

seconds = int(input("Seconds: "))

while seconds:
    print(seconds)
    time.sleep(1)
    seconds -= 1

print("Time's up!")
```

## 05 — File Word Counter

```python
from pathlib import Path

text = Path("data.txt").read_text(encoding="utf-8")
words = text.split()

print("Words:", len(words))
```

## 06 — Simple Quiz

```python
questions = [
    ("What is 2 + 2?", "4"),
    ("What language are we using?", "python")
]

score = 0

for question, answer in questions:
    user_answer = input(question + " ")

    if user_answer.lower() == answer:
        score += 1
        print("Correct!")
    else:
        print("Wrong!")

print(f"Score: {score}/{len(questions)}")
```

## 07 — Stopwatch

```python
import time

input("Press Enter to start...")
start = time.perf_counter()

input("Press Enter to stop...")
elapsed = time.perf_counter() - start

print(f"Elapsed: {elapsed:.2f} seconds")
```

## 08 — Random Password Check

```python
import re

password = input("Password: ")

checks = {
    "8+ characters": len(password) >= 8,
    "uppercase": bool(re.search(r"[A-Z]", password)),
    "lowercase": bool(re.search(r"[a-z]", password)),
    "number": bool(re.search(r"\d", password))
}

for name, passed in checks.items():
    print("✓" if passed else "✗", name)
```

## 09 — Simple Logger

```python
from datetime import datetime

def log(message):
    timestamp = datetime.now().isoformat(timespec="seconds")

    with open("app.log", "a", encoding="utf-8") as file:
        file.write(f"[{timestamp}] {message}\n")

log("Application started")
log("User logged in")
```

## 10 — Mini Notes App

```python
from pathlib import Path

notes = Path("notes.txt")

while True:
    command = input("write, read, or quit: ")

    if command == "write":
        text = input("Note: ")
        with notes.open("a", encoding="utf-8") as file:
            file.write(text + "\n")

    elif command == "read":
        if notes.exists():
            print(notes.read_text(encoding="utf-8"))
        else:
            print("No notes yet.")

    elif command == "quit":
        break
```

