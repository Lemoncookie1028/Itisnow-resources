# Css Resources

## 01 — Card

```css
.card {
  padding: 1.25rem;
  border: 1px solid #ddd;
  border-radius: 16px;
  background: white;
}
```

## 02 — Button

```css
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: .7rem 1rem;
  border: 0;
  border-radius: 10px;
  cursor: pointer;
}
```

## 03 — Input

```css
input {
  width: 100%;
  padding: .75rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  font: inherit;
}
```

## 04 — Navbar

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
}
```

## 05 — Badge

```css
.badge {
  display: inline-block;
  padding: .25rem .6rem;
  border-radius: 999px;
  font-size: .8rem;
}
```

## 06 — Modal

```css
.modal {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
  padding: 1rem;
  background: rgb(0 0 0 / .6);
}
```

## 07 — Avatar

```css
.avatar {
  width: 48px;
  aspect-ratio: 1;
  border-radius: 50%;
  object-fit: cover;
}
```

## 08 — Divider

```css
.divider {
  height: 1px;
  background: #ddd;
  margin-block: 1rem;
}
```

## 09 — Alert

```css
.alert {
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 10px;
}
```

## 10 — Skeleton

```css
.skeleton {
  height: 1rem;
  border-radius: 6px;
  background: #ddd;
  animation: pulse 1.2s infinite alternate;
}

@keyframes pulse {
  to { opacity: .45; }
}
```

