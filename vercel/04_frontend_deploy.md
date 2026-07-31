# Vercel Resources

## 01 — Vite Build

```bash
npm run build
```

## 02 — Vite Preview

```bash
npm run preview
```

## 03 — Basic HTML

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Vercel Site</title>
</head>
<body>
  <h1>Hello Vercel!</h1>
</body>
</html>
```

## 04 — Git Deployment

```bash
git add .
git commit -m "Update site"
git push
```

## 05 — Ignore Files

```text
node_modules
.env
.env.local
.vercel
dist
```

## 06 — Environment File

```text
VITE_API_URL=https://example.com/api
```

## 07 — Vite Environment

```js
const apiUrl = import.meta.env.VITE_API_URL;
console.log(apiUrl);
```

## 08 — SPA Fallback

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

## 09 — Static Assets

```html
<img src="/images/logo.png" alt="Logo">
```

## 10 — Deployment Check

```bash
vercel --prod
vercel ls
```

