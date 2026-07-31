# HTML Resources

## 01 — Login Form

```html
<form>
  <label>Email <input type="email" required></label>
  <label>Password <input type="password" required></label>
  <button type="submit">Log In</button>
</form>
```

## 02 — Sign Up Form

```html
<form>
  <input name="name" placeholder="Full name" required>
  <input type="email" name="email" placeholder="Email" required>
  <input type="password" name="password" placeholder="Password" required>
  <button>Create Account</button>
</form>
```

## 03 — Search Form

```html
<form role="search">
  <label for="search">Search</label>
  <input id="search" type="search" placeholder="Search...">
  <button>Search</button>
</form>
```

## 04 — Contact Form

```html
<form>
  <input name="name" placeholder="Name" required>
  <input name="email" type="email" placeholder="Email" required>
  <textarea name="message" placeholder="Message" required></textarea>
  <button>Send</button>
</form>
```

## 05 — Select Form

```html
<label>
  Choose a plan
  <select name="plan">
    <option>Free</option>
    <option>Pro</option>
    <option>Team</option>
  </select>
</label>
```

## 06 — Radio Form

```html
<fieldset>
  <legend>Choose a size</legend>
  <label><input type="radio" name="size" value="s"> Small</label>
  <label><input type="radio" name="size" value="m"> Medium</label>
  <label><input type="radio" name="size" value="l"> Large</label>
</fieldset>
```

## 07 — Checkbox Form

```html
<label><input type="checkbox" name="updates"> Send me updates</label>
<label><input type="checkbox" name="terms" required> Accept terms</label>
```

## 08 — File Upload

```html
<form enctype="multipart/form-data">
  <label>Upload a file
    <input type="file" name="file">
  </label>
  <button type="submit">Upload</button>
</form>
```

## 09 — Feedback Form

```html
<form>
  <label>Rating
    <input type="range" min="1" max="5" value="5">
  </label>
  <textarea placeholder="Your feedback"></textarea>
  <button>Submit Feedback</button>
</form>
```

## 10 — Newsletter Form

```html
<form>
  <label for="newsletter">Email address</label>
  <input id="newsletter" type="email" placeholder="you@example.com" required>
  <button type="submit">Subscribe</button>
</form>
```

