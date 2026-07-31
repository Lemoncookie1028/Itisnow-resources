# Firebase Resources

## 01 — Email Sign Up

```js
import { createUserWithEmailAndPassword } from "firebase/auth";

await createUserWithEmailAndPassword(
  auth,
  "user@example.com",
  "password123"
);
```

## 02 — Email Sign In

```js
import { signInWithEmailAndPassword } from "firebase/auth";

await signInWithEmailAndPassword(
  auth,
  "user@example.com",
  "password123"
);
```

## 03 — Sign Out

```js
import { signOut } from "firebase/auth";

await signOut(auth);
```

## 04 — Auth State

```js
import { onAuthStateChanged } from "firebase/auth";

onAuthStateChanged(auth, user => {
  console.log(user ? user.uid : "Signed out");
});
```

## 05 — Google Login

```js
import { GoogleAuthProvider, signInWithPopup } from "firebase/auth";

const provider = new GoogleAuthProvider();
await signInWithPopup(auth, provider);
```

## 06 — Update Profile

```js
import { updateProfile } from "firebase/auth";

if (auth.currentUser) {
  await updateProfile(auth.currentUser, {
    displayName: "Lemon"
  });
}
```

## 07 — Password Reset

```js
import { sendPasswordResetEmail } from "firebase/auth";

await sendPasswordResetEmail(auth, "user@example.com");
```

## 08 — Current User

```js
const user = auth.currentUser;

if (user) {
  console.log(user.uid, user.email);
}
```

## 09 — Protect a Page

```js
onAuthStateChanged(auth, user => {
  if (!user) {
    window.location.href = "/login.html";
  }
});
```

## 10 — Auth Error Handling

```js
try {
  await signInWithEmailAndPassword(auth, email, password);
} catch (error) {
  console.error(error.code, error.message);
}
```

