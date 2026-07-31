# Firebase Resources

## 01 — Get Document

```js
import { doc, getDoc } from "firebase/firestore";

const snapshot = await getDoc(doc(db, "users", "user123"));

if (snapshot.exists()) {
  console.log(snapshot.data());
}
```

## 02 — Get Collection

```js
import { collection, getDocs } from "firebase/firestore";

const snapshot = await getDocs(collection(db, "messages"));

snapshot.forEach(item => console.log(item.id, item.data()));
```

## 03 — Update Document

```js
import { doc, updateDoc } from "firebase/firestore";

await updateDoc(doc(db, "users", "user123"), {
  online: false
});
```

## 04 — Delete Document

```js
import { deleteDoc, doc } from "firebase/firestore";

await deleteDoc(doc(db, "messages", "message123"));
```

## 05 — Query Documents

```js
import { collection, getDocs, query, where } from "firebase/firestore";

const q = query(
  collection(db, "users"),
  where("online", "==", true)
);

const snapshot = await getDocs(q);
snapshot.forEach(item => console.log(item.data()));
```

## 06 — Order Results

```js
import { collection, getDocs, orderBy, query } from "firebase/firestore";

const q = query(
  collection(db, "messages"),
  orderBy("createdAt", "desc")
);

const snapshot = await getDocs(q);
```

## 07 — Limit Results

```js
import { collection, getDocs, limit, query } from "firebase/firestore";

const q = query(
  collection(db, "messages"),
  limit(20)
);

const snapshot = await getDocs(q);
```

## 08 — Real-Time Listener

```js
import { collection, onSnapshot } from "firebase/firestore";

const unsubscribe = onSnapshot(
  collection(db, "messages"),
  snapshot => {
    snapshot.forEach(doc => console.log(doc.data()));
  }
);

// Call unsubscribe() when no longer needed.
```

## 09 — Server Timestamp

```js
import { serverTimestamp } from "firebase/firestore";

await addDoc(collection(db, "messages"), {
  text: "Hello",
  createdAt: serverTimestamp()
});
```

## 10 — Pagination Start

```js
import { collection, getDocs, limit, orderBy, query } from "firebase/firestore";

const q = query(
  collection(db, "messages"),
  orderBy("createdAt", "desc"),
  limit(20)
);

const snapshot = await getDocs(q);
```

