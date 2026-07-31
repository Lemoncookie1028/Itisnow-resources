# Python Resources

## 01 — Basic Function

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Lemon"))
```

## 02 — Default Arguments

```python
def greet(name="World"):
    print(f"Hello, {name}!")

greet()
greet("Lemon")
```

## 03 — Multiple Arguments

```python
def add(a, b):
    return a + b

print(add(5, 7))
```

## 04 — Lambda

```python
double = lambda number: number * 2

print(double(5))
```

## 05 — List Comprehension

```python
numbers = [1, 2, 3, 4, 5]
squares = [n ** 2 for n in numbers]

print(squares)
```

## 06 — Filter

```python
numbers = [1, 2, 3, 4, 5, 6]

even = list(filter(lambda n: n % 2 == 0, numbers))
print(even)
```

## 07 — Map

```python
numbers = [1, 2, 3, 4]

squares = list(map(lambda n: n ** 2, numbers))
print(squares)
```

## 08 — Recursion

```python
def countdown(number):
    if number <= 0:
        print("Done!")
        return

    print(number)
    countdown(number - 1)

countdown(5)
```

## 09 — Generator

```python
def count_up_to(limit):
    number = 1

    while number <= limit:
        yield number
        number += 1

for number in count_up_to(5):
    print(number)
```

## 10 — Decorator

```python
def log_call(function):
    def wrapper():
        print("Function started")
        function()
        print("Function finished")

    return wrapper

@log_call
def hello():
    print("Hello!")

hello()
```

