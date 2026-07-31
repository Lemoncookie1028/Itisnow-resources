# Css Resources

## 01 — Fade In

```css
.fade {
  animation: fade-in .4s ease;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

## 02 — Slide Up

```css
.slide {
  animation: slide-up .4s ease;
}

@keyframes slide-up {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
```

## 03 — Hover Lift

```css
.card {
  transition: transform .2s ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

## 04 — Button Press

```css
.button {
  transition: transform .1s ease;
}

.button:active {
  transform: scale(.96);
}
```

## 05 — Spinner

```css
.spinner {
  width: 32px;
  height: 32px;
  border: 3px solid #ccc;
  border-top-color: currentColor;
  border-radius: 50%;
  animation: spin .8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

## 06 — Pulse

```css
.pulse {
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  50% { opacity: .5; }
}
```

## 07 — Shake

```css
.shake {
  animation: shake .3s ease;
}

@keyframes shake {
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}
```

## 08 — Gradient Animation

```css
.gradient {
  background: linear-gradient(90deg, #111, #777, #111);
  background-size: 200% 100%;
  animation: move-gradient 3s linear infinite;
}

@keyframes move-gradient {
  to { background-position: 200% 0; }
}
```

## 09 — Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
  }
}
```

## 10 — Smooth Hover

```css
.link {
  color: inherit;
  text-decoration: none;
  transition: opacity .2s ease;
}

.link:hover {
  opacity: .65;
}
```

