# Vercel Resources

## 01 — Basic API

```js
export default function handler(request, response) {
  response.status(200).json({
    message: "Hello from Vercel"
  });
}
```

## 02 — GET Check

```js
export default function handler(request, response) {
  if (request.method !== "GET") {
    return response.status(405).json({ error: "Method not allowed" });
  }

  response.json({ ok: true });
}
```

## 03 — POST JSON

```js
export default function handler(request, response) {
  const { name } = request.body || {};

  response.status(200).json({
    message: `Hello, ${name || "user"}`
  });
}
```

## 04 — Query Parameter

```js
export default function handler(request, response) {
  const { name = "world" } = request.query;

  response.json({ message: `Hello ${name}` });
}
```

## 05 — Environment Variable

```js
export default function handler(request, response) {
  response.json({
    configured: Boolean(process.env.API_KEY)
  });
}
```

## 06 — Status Codes

```js
export default function handler(request, response) {
  if (!request.query.id) {
    return response.status(400).json({
      error: "Missing id"
    });
  }

  response.status(200).json({
    id: request.query.id
  });
}
```

## 07 — CORS

```js
export default function handler(request, response) {
  response.setHeader("Access-Control-Allow-Origin", "*");
  response.setHeader("Access-Control-Allow-Methods", "GET,POST,OPTIONS");

  if (request.method === "OPTIONS") {
    return response.status(204).end();
  }

  response.json({ ok: true });
}
```

## 08 — API Health Check

```js
export default function handler(request, response) {
  response.status(200).json({
    status: "online",
    timestamp: new Date().toISOString()
  });
}
```

## 09 — Error Response

```js
export default function handler(request, response) {
  try {
    throw new Error("Example error");
  } catch (error) {
    response.status(500).json({
      error: "Internal server error"
    });
  }
}
```

## 10 — API Route Structure

```text
api/
├── hello.js
├── users.js
└── status.js
```

