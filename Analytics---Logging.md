# Analytics+Logging

The analytics tracking and API logging mechanisms implemented in the **FashionThief** application.

---

## 📈 Analytics Implementation

### Frontend Analytics

- **Google Analytics** was integrated into the React frontend to track user activity.
- Key metrics tracked:
  - Page views (`FeedPage`, `ResultsPage`, `ProfilePage`, etc.)
  - User session durations
  - Button clicks (e.g., "Analyze Outfit", "Post to Feed", "View Product")
  - Image uploads and photo picker interactions

### Analytics Setup
- Installed Google Analytics library
- Inserted tracking ID into the frontend environment variables (`REACT_APP_GA_TRACKING_ID`)
- Connected events inside `App.js` and critical user actions

```javascript
import ReactGA from 'react-ga';
ReactGA.initialize(process.env.REACT_APP_GA_TRACKING_ID);

ReactGA.pageview(window.location.pathname + window.location.search);
```

Custom events example:

```javascript
ReactGA.event({
  category: 'User',
  action: 'Clicked Analyze Outfit'
});
```

### 🧾 Backend Logging
The Express server (server.js) and services (vision.js, gemini.js, analysis.js) implement detailed logging for all major operations.

#### Logged Events
|Component|Logged Actions|
|---|---|
|`server.js`|Incoming API requests, server errors|
|`vision.js`|Image analysis requests, Vision API responses, error handling|
|`gemini.js`|Gemini API prompts and responses, parsing failures|
|`analysis.js`|Image upload completion, analysis flow progress|

### Example Log
```bash
[INFO] Upload received: image.jpg
[DEBUG] Analyzing image with Vision API
[INFO] Vision analysis complete. Sending data to Gemini.
[DEBUG] Gemini response parsed successfully
[ERROR] Firestore save failed: Missing permissions
```

### 🛠️ Debugging Features
**Download Debug Logs**: Google Photo Picker component (photoPicker.js) allows downloading session logs for offline review.
**Session Storage Backups**: In case of Firestore retrieval failures, user results are backed up temporarily to sessionStorage.

### 📄 Analytics Report PDF
A separate **Analytics_Report.pdf** summarizes:
Traffic statistics (Google Analytics dashboard)
Logged API call examples
Findings from backend logs


[[analytics.pdf](https://drive.google.com/file/d/1nw9xzIGhBc8ant77guGupZOuzs6cYJea/view?usp=sharing)]



