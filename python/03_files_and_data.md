# Python Resources

## 01 — Read Text File

```python
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

## 02 — Write Text File

```python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("Hello from Python!")
```

## 03 — Append File

```python
with open("data.txt", "a", encoding="utf-8") as file:
    file.write("\nAnother line.")
```

## 04 — JSON Read

```python
import json

with open("data.json", "r", encoding="utf-8") as file:
    data = json.load(file)

print(data)
```

## 05 — JSON Write

```python
import json

data = {
    "name": "Lemon",
    "projects": 5
}

with open("data.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=2)
```

## 06 — CSV Read

```python
import csv

with open("data.csv", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

## 07 — CSV Write

```python
import csv

rows = [
    ["Name", "Age"],
    ["Lemon", 18]
]

with open("people.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerows(rows)
```

## 08 — Directory Listing

```python
from pathlib import Path

folder = Path(".")

for item in folder.iterdir():
    print(item)
```

## 09 — Create Folder

```python
from pathlib import Path

folder = Path("my_folder")
folder.mkdir(exist_ok=True)

print("Folder ready!")
```

## 10 — Pickle Data

```python
import pickle

data = {"score": 100, "level": 5}

with open("save.pkl", "wb") as file:
    pickle.dump(data, file)

with open("save.pkl", "rb") as file:
    loaded = pickle.load(file)

print(loaded)
```

