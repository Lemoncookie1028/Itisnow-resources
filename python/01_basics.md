# Python Resources

## 01 — Hello World

```python
print("Hello, world!")
```

## 02 — Variables

```python
name = "Lemon"
age = 18
print(name, age)
```

## 03 — User Input

```python
name = input("What is your name? ")
print(f"Hello, {name}!")
```

## 04 — If Statement

```python
age = 18

if age >= 18:
    print("Adult")
else:
    print("Under 18")
```

## 05 — For Loop

```python
for number in range(1, 6):
    print(number)
```

## 06 — While Loop

```python
count = 0

while count < 5:
    print(count)
    count += 1
```

## 07 — Lists

```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)
```

## 08 — Dictionaries

```python
user = {
    "name": "Lemon",
    "role": "student"
}

print(user["name"])
```

## 09 — Try/Except

```python
try:
    number = int(input("Enter a number: "))
    print(number)
except ValueError:
    print("Please enter a valid number.")
```

## 10 — Basic Calculator

```python
a = float(input("First number: "))
b = float(input("Second number: "))

print("Add:", a + b)
print("Subtract:", a - b)
print("Multiply:", a * b)
print("Divide:", a / b)
```

