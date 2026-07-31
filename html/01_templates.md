# HTML Resources

## 01 — Basic HTML Page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
</head>
<body>
  <h1>Hello, world!</h1>
</body>
</html>
```

## 02 — Landing Page

```html
<header class="hero">
  <nav><a href="/">Logo</a><a href="#about">About</a><a href="#contact">Contact</a></nav>
  <div class="hero-content">
    <h1>Build something great.</h1>
    <p>A simple landing page starter.</p>
    <a class="button" href="#start">Get Started</a>
  </div>
</header>
```

## 03 — Portfolio Page

```html
<main>
  <section class="intro">
    <h1>Your Name</h1>
    <p>Web developer & creator.</p>
  </section>
  <section class="projects">
    <article><h2>Project One</h2><p>Project description.</p></article>
    <article><h2>Project Two</h2><p>Project description.</p></article>
  </section>
</main>
```

## 04 — Blog Page

```html
<main>
  <article>
    <header>
      <h1>My First Post</h1>
      <time datetime="2026-07-31">July 31, 2026</time>
    </header>
    <p>Your blog content goes here.</p>
  </article>
</main>
```

## 05 — Documentation Page

```html
<div class="docs">
  <aside>
    <a href="#intro">Introduction</a>
    <a href="#install">Installation</a>
    <a href="#usage">Usage</a>
  </aside>
  <main>
    <h1 id="intro">Introduction</h1>
    <p>Documentation content.</p>
  </main>
</div>
```

## 06 — Pricing Page

```html
<section class="pricing">
  <article class="plan"><h2>Free</h2><strong>£0</strong><button>Choose</button></article>
  <article class="plan"><h2>Pro</h2><strong>£9</strong><button>Choose</button></article>
  <article class="plan"><h2>Team</h2><strong>£19</strong><button>Choose</button></article>
</section>
```

## 07 — Contact Page

```html
<main>
  <h1>Contact Us</h1>
  <form>
    <label>Name <input name="name" required></label>
    <label>Email <input type="email" name="email" required></label>
    <label>Message <textarea name="message"></textarea></label>
    <button type="submit">Send Message</button>
  </form>
</main>
```

## 08 — Dashboard

```html
<div class="dashboard">
  <aside><a href="#">Dashboard</a><a href="#">Settings</a></aside>
  <main>
    <h1>Dashboard</h1>
    <div class="stats">
      <div>Users <strong>1,204</strong></div>
      <div>Views <strong>8,492</strong></div>
    </div>
  </main>
</div>
```

## 09 — Product Page

```html
<article class="product">
  <img src="product.jpg" alt="Product">
  <div>
    <h1>Product Name</h1>
    <p>A short product description.</p>
    <strong>£24.99</strong>
    <button>Add to Cart</button>
  </div>
</article>
```

## 10 — 404 Page

```html
<main class="error-page">
  <h1>404</h1>
  <p>The page you're looking for doesn't exist.</p>
  <a href="/">Return Home</a>
</main>
```

