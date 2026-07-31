# Firebase Resources

## 01 — Upload File

```js
import { ref, uploadBytes } from "firebase/storage";

const fileRef = ref(storage, `uploads/${file.name}`);
await uploadBytes(fileRef, file);
```

## 02 — Get Download URL

```js
import { getDownloadURL, ref } from "firebase/storage";

const url = await getDownloadURL(
  ref(storage, "uploads/example.png")
);

console.log(url);
```

## 03 — Delete Storage File

```js
import { deleteObject, ref } from "firebase/storage";

await deleteObject(ref(storage, "uploads/example.png"));
```

## 04 — Realtime Write

```js
import { ref, set } from "firebase/database";

await set(ref(database, "status/user123"), {
  online: true
});
```

## 05 — Realtime Read

```js
import { get, ref } from "firebase/database";

const snapshot = await get(ref(database, "status/user123"));

if (snapshot.exists()) {
  console.log(snapshot.val());
}
```

## 06 — Realtime Listener

```js
import { onValue, ref } from "firebase/database";

onValue(ref(database, "status"), snapshot => {
  console.log(snapshot.val());
});
```

## 07 — Realtime Update

```js
import { ref, update } from "firebase/database";

await update(ref(database, "status/user123"), {
  online: false
});
```

## 08 — Realtime Delete

```js
import { ref, remove } from "firebase/database";

await remove(ref(database, "status/user123"));
```

## 09 — File Input

```html
<input id="file" type="file">

<script type="module">
  const file = document.querySelector("#file");
  file.addEventListener("change", () => {
    console.log(file.files[0]);
  });
</script>
```

## 10 — Upload Progress

```js
import { getDownloadURL, ref, uploadBytesResumable } from "firebase/storage";

const task = uploadBytesResumable(
  ref(storage, `uploads/${file.name}`),
  file
);

task.on("state_changed", snapshot => {
  const percent = snapshot.bytesTransferred / snapshot.totalBytes * 100;
  console.log(`${percent.toFixed(0)}%`);
}, console.error, async () => {
  console.log(await getDownloadURL(task.snapshot.ref));
});
```

