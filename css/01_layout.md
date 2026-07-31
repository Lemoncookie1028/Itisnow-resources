# Css Resources

## 01 — Center Container

```css
.container {
  width: min(1100px, 92%);
  margin-inline: auto;
}
```

## 02 — Flex Row

```css
.row {
  display: flex;
  align-items: center;
  gap: 1rem;
}
```

## 03 — Flex Column

```css
.column {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
```

## 04 — Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

## 05 — Responsive Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```

## 06 — Sticky Header

```css
header {
  position: sticky;
  top: 0;
  z-index: 100;
}
```

## 07 — Full Height

```css
.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
}
```

## 08 — Sidebar Layout

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  min-height: 100vh;
}
```

## 09 — Mobile Layout

```css
@media (max-width: 700px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
```

## 10 — Aspect Ratio

```css
.preview {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}
```

