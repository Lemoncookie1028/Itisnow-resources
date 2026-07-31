# Firebase Resources

## 01 — Firebase SDK

```html
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/12.1.0/firebase-app.js";

  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID"
  };

  const app = initializeApp(firebaseConfig);
</script>
```

## 02 — Firebase App Module

```js
import { initializeApp } from "firebase/app";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID"
};

export const app = initializeApp(firebaseConfig);
```

## 03 — Firestore Setup

```js
import { getFirestore } from "firebase/firestore";
import { app } from "./firebase.js";

export const db = getFirestore(app);
```

## 04 — Authentication Setup

```js
import { getAuth } from "firebase/auth";
import { app } from "./firebase.js";

export const auth = getAuth(app);
```

## 05 — Storage Setup

```js
import { getStorage } from "firebase/storage";
import { app } from "./firebase.js";

export const storage = getStorage(app);
```

## 06 — Realtime Database Setup

```js
import { getDatabase } from "firebase/database";
import { app } from "./firebase.js";

export const database = getDatabase(app);
```

## 07 — Firebase Hosting Config

```json
{
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  }
}
```

## 08 — Basic Firestore Document

```js
import { doc, setDoc } from "firebase/firestore";
import { db } from "./firebase.js";

await setDoc(doc(db, "users", "user123"), {
  name: "Lemon",
  online: true
});
```

## 09 — Firestore Collection

```js
import { collection, addDoc } from "firebase/firestore";
import { db } from "./firebase.js";

await addDoc(collection(db, "messages"), {
  text: "Hello Firebase!",
  createdAt: new Date()
});
```

## 10 — Firebase Environment Variables

```js
const config = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID
};
```

