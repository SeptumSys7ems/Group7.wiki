# Code Styling and Comments

This page outlines our approach to consistent code styling and in-line documentation across the **FashionThief** codebase.

---

## ✍️ Code Style Conventions

### General
- **Language**: JavaScript (React, Node.js, Express)
- **Style**: Consistent **CamelCase** for variables and functions
- **Indentation**: 2 spaces (default for ESLint and Prettier)
- **Quotes**: Double quotes `" "` in JSX, single `' '` in JS logic
- **Braces**: Always use curly braces `{}` even for single-line blocks
- **Semicolons**: Required at the end of every statement

### Example
```javascript
function handleUpload() {
  if (!file) return;

  setUploading(true);
  setError('');
}
```

🧼 Linting and Formatting
**Linting**: ESLint with Airbnb-style rules (modified for React)
**Formatting**: Prettier to ensure consistent spacing, line breaks, and formatting
**IDE**: Visual Studio Code, Webstorm, Jetbrains + ESLint + Prettier plugin


## ✅ Commenting Guidelines

We followed the rule: **“Comment every decision, not every line.”**

### 1. Function-level Comments
Every exported function includes a docblock:
```javascript
/**
 * Uploads an image to Firebase Storage and triggers analysis.
 * Returns the analysisId to redirect to results page.
 */
async function handleUpload() { ... }
```

### 2. Complex Logic Commentary
For backend services such as vision.js and gemini.js, logic flow is explained:

```java
// For local files, extract the path and read content directly
if (imageUrl.includes('localhost')) {
  ...
}
```

3. Edge Case Explanation
In results.js, we handle broken images and placeholder replacements:
```javascript
// If image failed to load, fallback to color-coded placeholder
if (!imageSrc || imageSrc === 'placeholder.jpg') {
  imageSrc = getPlaceholderImage(item, isPremium);
}
```

4. Security Considerations
In routes and services:
```javascript
// Prevent path traversal by sanitizing filename
const sanitizedName = path.basename(uploadedFile.name);
```

### 📂 Commented Files Snapshot


<html><head></head><body>
File | Commented? | Notes
-- | -- | --
/backend/routes/analysis.js | ✅ | Documented all Vision and Gemini API calls
/services/vision.js | ✅ | Added error logging and fallback code comments
/services/gemini.js | ✅ | Explained parsing and error handling
/frontend/components/* | ✅ | Comments above each React hook or complex section
/server.js | ✅ | Comments added for middleware, error handling, and routing logic
di
</body></html>

## Developer Note
The commit 560a421f ("Add code comments") by Crispino Madamba formally introduced the bulk of structured documentation.
The vast majority of code comments were then done by Jessie.

