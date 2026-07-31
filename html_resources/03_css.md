# HTML Resources

## 01 — Center Content

```css
.container {
  width: min(1100px, 92%);
  margin-inline: auto;
}
```

## 02 — Card CSS

```css
.card {
  padding: 1.5rem;
  border: 1px solid #ddd;
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(0,0,0,.08);
}
```

## 03 — Button CSS

```css
.btn {
  border: 0;
  border-radius: 10px;
  padding: .75rem 1.1rem;
  cursor: pointer;
  font: inherit;
}
```

## 04 — Responsive Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```

## 05 — Flex Navigation

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
```

## 06 — Dark Theme

```css
:root {
  color-scheme: dark;
  --bg: #0b0d0f;
  --surface: #14171a;
  --text: #e9e6de;
}
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
}
```

## 07 — Hover Effect

```css
.card {
  transition: transform .2s, box-shadow .2s;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(0,0,0,.15);
}
```

## 08 — Sticky Header

```css
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(12px);
}
```

## 09 — Responsive Text

```css
.hero h1 {
  font-size: clamp(2rem, 6vw, 5rem);
  line-height: 1;
}
```

## 10 — Smooth Scrolling

```css
html {
  scroll-behavior: smooth;
}
```

