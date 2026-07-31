# Css Resources

## 01 — CSS Variables

```css
:root {
  --bg: #0b0d0f;
  --surface: #14171a;
  --text: #e9e6de;
  --border: #2a2f35;
}
```

## 02 — Dark Theme

```css
.dark {
  --bg: #0b0d0f;
  --surface: #14171a;
  --text: #e9e6de;
}
```

## 03 — Light Theme

```css
.light {
  --bg: #f5f5f5;
  --surface: #fff;
  --text: #171717;
}
```

## 04 — Responsive Font

```css
h1 {
  font-size: clamp(2rem, 6vw, 5rem);
}
```

## 05 — Responsive Padding

```css
.section {
  padding: clamp(2rem, 6vw, 6rem) 1rem;
}
```

## 06 — Mobile Navigation

```css
@media (max-width: 700px) {
  .links {
    display: none;
  }

  .menu-button {
    display: block;
  }
}
```

## 07 — Safe Images

```css
img {
  display: block;
  max-width: 100%;
  height: auto;
}
```

## 08 — Dark Color Scheme

```css
html {
  color-scheme: dark;
}
```

## 09 — Focus Styles

```css
:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
```

## 10 — Responsive Container

```css
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}
```

