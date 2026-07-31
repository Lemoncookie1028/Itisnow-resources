# HTML Resources

## 01 — Toggle Menu

```js
const menu = document.querySelector(".menu");
const button = document.querySelector(".menu-button");
button.addEventListener("click", () => menu.classList.toggle("open"));
```

## 02 — Dark Mode Toggle

```js
const button = document.querySelector("#theme");
button.addEventListener("click", () => {
  document.documentElement.classList.toggle("dark");
});
```

## 03 — Modal Toggle

```js
const modal = document.querySelector(".modal");
document.querySelector("#open").onclick = () => modal.hidden = false;
document.querySelector("#close").onclick = () => modal.hidden = true;
```

## 04 — Tab Switcher

```js
document.querySelectorAll(".tabs button").forEach(button => {
  button.addEventListener("click", () => {
    document.querySelector(".tabs .active")?.classList.remove("active");
    button.classList.add("active");
  });
});
```

## 05 — Character Counter

```js
const input = document.querySelector("textarea");
const count = document.querySelector("#count");
input.addEventListener("input", () => count.textContent = input.value.length);
```

## 06 — Copy Button

```js
async function copyText(text) {
  await navigator.clipboard.writeText(text);
}
```

## 07 — Confirm Delete

```js
function confirmDelete() {
  return confirm("Are you sure you want to delete this?");
}
```

## 08 — Current Year

```js
document.querySelector("#year").textContent = new Date().getFullYear();
```

## 09 — Form Submit

```js
document.querySelector("form").addEventListener("submit", event => {
  event.preventDefault();
  console.log("Form submitted");
});
```

## 10 — Smooth Scroll

```js
document.querySelectorAll('a[href^="#"]').forEach(link => {
  link.addEventListener("click", event => {
    event.preventDefault();
    document.querySelector(link.getAttribute("href"))?.scrollIntoView({
      behavior: "smooth"
    });
  });
});
```

