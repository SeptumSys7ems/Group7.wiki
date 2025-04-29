Part 1: You should discuss the setup of the chosen "Googel Database" (firestore or datastore) and structure of stored data. Part 2: show how data is added, updated and removed while using your app. Specify Querries done from the app.

---

# Google Database

This page details how **FashionThief** integrates with **Firebase** (Firestore and Storage) to persist analysis data, user uploads, and application state.

---

## 🔧 Part 1: Database Setup and Structure

### Chosen Database
- **Google Firestore** (Cloud Firestore in Native mode)

### Setup Steps
1. Firebase project: `fashionthief-a6f61`
2. Firestore Database enabled
3. Structured collections:
   - `/users/{userId}/analyses/{analysisId}`
   - Each `analysis` document stores:
     - `imageUrl`: original outfit image
     - `detectedItems`: Vision API results
     - `expensiveOptions`: Gemini AI premium alternatives
     - `affordableOptions`: Gemini AI budget options
     - `timestamp`: date of analysis

### Data Example
```json
{
  "imageUrl": "https://.../uploaded_outfit.jpg",
  "detectedItems": [
    { "type": "Shirt", "description": "White cotton button-down shirt" }
  ],
  "expensiveOptions": [
    { "brand": "Reformation", "name": "Juliette Dress", "price": 248 }
  ],
  "affordableOptions": [
    { "brand": "H&M", "name": "Linen-Blend Shirt", "price": 35 }
  ],
  "timestamp": 1714339000000
}
```

### Firestore Rules
Access to user analyses is secured via Firebase Authentication:
```plaintext
match /users/{userId}/analyses/{docId} {
  allow read, write: if request.auth.uid == userId;
}
```

---

## 📁 Firebase Storage Usage

### Storage Bucket
- Used to hold uploaded images at:
  ```
  /uploads/{userId}/{timestampedFileName}.jpg
  ```

### Upload Flow
1. Image selected in frontend (`imageupload.js`)
2. Sent to backend with `Bearer token`
3. Stored securely in Firebase Storage
4. Public URL generated and stored in Firestore under the analysis document

![](https://i.imgur.com/Zf9R5hA.png)

---

## 🔍 Part 2: Querying and Updating Data

### Querying
- History component (`history.js`) retrieves user-specific analyses:
```javascript
db.collection("users")
  .doc(currentUser.uid)
  .collection("analyses")
  .orderBy("timestamp", "desc")
```
Old posts stay available to view:
![](https://i.imgur.com/eNZtyRO.png)


### Fallback Strategy
- In case of Firestore index errors, a **fallback query** is used to handle unindexed cases.
- Backend auto-creates sessionStorage backups to allow graceful degradation if queries fail.

### Updating
- Users do not directly update past records, but internal updates (like improving image URLs or result corrections) are possible via:
  - Admin SDK on backend
  - Re-analysis on the same image

### Deletion
- Not implemented yet in the UI, but Firestore supports per-user document deletion via:
```javascript
db.collection("users")
  .doc(currentUser.uid)
  .collection("analyses")
  .doc(analysisId)
  .delete()
```

---

## Conclusion
The application ensures each user’s fashion analysis is:
- **Securely stored**
- **Easily retrieved**
- **Backed by sessionStorage**
- **Integrated with Firebase-native permissions**


---


