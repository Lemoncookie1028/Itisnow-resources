# Python Resources

## 01 — Simple HTTP Request

```python
import urllib.request

url = "https://example.com"

with urllib.request.urlopen(url) as response:
    html = response.read().decode("utf-8")

print(html[:500])
```

## 02 — JSON API Request

```python
import urllib.request
import json

url = "https://api.github.com"

with urllib.request.urlopen(url) as response:
    data = json.load(response)

print(data)
```

## 03 — Local HTTP Server

```python
from http.server import HTTPServer, SimpleHTTPRequestHandler

server = HTTPServer(("localhost", 8000), SimpleHTTPRequestHandler)

print("Serving on http://localhost:8000")
server.serve_forever()
```

## 04 — Flask App

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Flask!"

if __name__ == "__main__":
    app.run(debug=True)
```

## 05 — Flask JSON API

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/api/status")
def status():
    return jsonify({
        "status": "online",
        "version": "1.0"
    })

app.run(debug=True)
```

## 06 — Query Parameters

```python
from urllib.parse import parse_qs, urlparse

url = "https://example.com/?name=Lemon&mode=dark"

query = parse_qs(urlparse(url).query)

print(query["name"][0])
print(query["mode"][0])
```

## 07 — Download File

```python
import urllib.request

url = "https://example.com/file.txt"

urllib.request.urlretrieve(url, "file.txt")
print("Downloaded!")
```

## 08 — URL Encode

```python
from urllib.parse import urlencode

params = {
    "search": "hello world",
    "page": 2
}

print(urlencode(params))
```

## 09 — Socket Server

```python
import socket

server = socket.socket()
server.bind(("localhost", 5000))
server.listen(1)

print("Waiting for connection...")

connection, address = server.accept()
connection.sendall(b"Hello from Python!")

connection.close()
server.close()
```

## 10 — Environment Variables

```python
import os

api_key = os.getenv("API_KEY")

if api_key:
    print("API key loaded.")
else:
    print("API key not found.")
```

