# Firebase Resources

## 01 — Firestore Rules

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null
        && request.auth.uid == userId;
    }
  }
}
```

## 02 — Public Read Rule

```text
match /public/{document} {
  allow read: if true;
  allow write: if request.auth != null;
}
```

## 03 — Authenticated Rule

```text
allow read, write: if request.auth != null;
```

## 04 — Storage Rules

```text
rules_version = '2';

service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{fileName} {
      allow read, write: if request.auth != null
        && request.auth.uid == userId;
    }
  }
}
```

## 05 — Firebase CLI Login

```bash
firebase login
```

## 06 — Initialize Hosting

```bash
firebase init hosting
```

## 07 — Deploy Hosting

```bash
firebase deploy --only hosting
```

## 08 — Deploy Firestore Rules

```bash
firebase deploy --only firestore
```

## 09 — Local Emulator

```bash
firebase emulators:start
```

## 10 — Project Alias

```bash
firebase use --add
```

