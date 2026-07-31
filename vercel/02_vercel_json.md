# Vercel Resources

## 01 — Basic Config

```json
{
  "version": 2
}
```

## 02 — Redirect

```json
{
  "redirects": [
    {
      "source": "/old",
      "destination": "/new",
      "permanent": true
    }
  ]
}
```

## 03 — Rewrite

```json
{
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "/api/:path*"
    }
  ]
}
```

## 04 — Headers

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        }
      ]
    }
  ]
}
```

## 05 — Clean URL

```json
{
  "cleanUrls": true
}
```

## 06 — Trailing Slash

```json
{
  "trailingSlash": true
}
```

## 07 — Static Build

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}
```

## 08 — Framework Hint

```json
{
  "framework": "vite"
}
```

## 09 — Function Memory

```json
{
  "functions": {
    "api/*.js": {
      "memory": 1024
    }
  }
}
```

## 10 — Custom 404 Route

```json
{
  "routes": [
    {
      "src": "/(.*)",
      "status": 404,
      "dest": "/404.html"
    }
  ]
}
```

