# Css Resources

## 01 — Glass Effect

```css
.glass {
  background: rgb(255 255 255 / .08);
  border: 1px solid rgb(255 255 255 / .15);
  backdrop-filter: blur(16px);
}
```

## 02 — Shadow

```css
.shadow {
  box-shadow: 0 12px 30px rgb(0 0 0 / .15);
}
```

## 03 — Gradient

```css
.gradient {
  background: linear-gradient(135deg, #111, #444);
}
```

## 04 — Text Ellipsis

```css
.ellipsis {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

## 05 — Multi-Line Clamp

```css
.clamp {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

## 06 — Hide Scrollbar

```css
.no-scrollbar {
  scrollbar-width: none;
}

.no-scrollbar::-webkit-scrollbar {
  display: none;
}
```

## 07 — Selection

```css
::selection {
  background: currentColor;
  color: white;
}
```

## 08 — Custom Scrollbar

```css
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-thumb {
  border-radius: 999px;
}
```

## 09 — Aspect Card

```css
.media-card {
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 14px;
}
```

## 10 — Utility Center

```css
.center {
  display: grid;
  place-items: center;
}
```

