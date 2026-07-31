# Vercel Resources

## 01 — List Domains

```bash
vercel domains ls
```

## 02 — Add Domain

```bash
vercel domains add example.com
```

## 03 — Inspect Project

```bash
vercel inspect
```

## 04 — Project Information

```bash
vercel project ls
```

## 05 — Git Status

```bash
git status
```

## 06 — Git Branch

```bash
git branch
```

## 07 — Deploy Preview

```bash
vercel
```

## 08 — Production Workflow

```bash
git add .
git commit -m "Production update"
git push
vercel --prod
```

## 09 — Environment Workflow

```bash
vercel env add API_KEY production
vercel env ls
```

## 10 — Simple Project Layout

```text
my-site/
├── public/
├── api/
├── src/
├── index.html
├── package.json
└── vercel.json
```

