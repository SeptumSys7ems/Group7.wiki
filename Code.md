# Code

An Overview of the code structure.

---

## 📦 GitHub Repository

You can find the complete codebase, including frontend, backend, and deployment scripts, at:

**[Repository URL](https://github.com/SeptumSys7ems/Group7)**:

---

## 🗂️ Code Structure

The project is organized into two main parts: **Backend** and **Frontend**.

### Backend (`/backend/`)
- **server.js**: Express server setup, middleware, API routes
- **routes/**:
  - `auth.js`: Authentication routes
  - `analysis.js`: Analyze images via Vision API and Gemini API
  - `upload.js`: Handles image uploads to Firebase
  - `photos.js`: (Placeholder for future integration)
- **middleware/**:
  - `auth.js`: Middleware to authenticate API requests using Firebase ID tokens
- **services/**:
  - `vision.js`: Google Vision API logic
  - `gemini.js`: Google Gemini API logic
  - `creds.json`: Firebase service account credentials
- **uploads/**:
  - Stores temporarily uploaded images

### Frontend (`/fashion-lookup/`)
- **src/**:
  - `App.js`: Main app routing
  - `firebase.js`: Firebase client initialization
  - `contexts/AuthContext.js`: Authentication context provider
  - **components/**:
    - `imageupload.js`: Upload component (local file or Google Photos)
    - `photoPicker.js`: Google Photos Picker integration
    - `feedpage.js`: Displays all posts in a feed layout
    - `results.js`: Shows outfit analysis and recommendations
    - `post.js`: Post sharing component
    - `profilepage.js`: User profile
    - `aboutpage.js`, `contactpage.js`, etc.

- **services/api.js**:
  - Frontend API service to communicate with the backend securely

---

## 📜 Other Important Files
- **firebase.json**: Firebase hosting configuration
- **firestore.indexes.json**: Indexes for Firestore database queries
- **storage.rules**, **firestore.rules**: Firebase security rules

---

## 📄 Deployment Setup
- Frontend deployed to **Google App Engine** (GAE) under URL:  
  **[https://frontend-dot-fashionthief-a6f61.uc.r.appspot.com/](https://frontend-dot-fashionthief-a6f61.uc.r.appspot.com/)**

- Backend integrated with environment variables to securely access APIs.

---

# API_summary:

### Firebase Project Setup
1. Created a Firebase project ("fashionthief-a6f61")
2. Enabled Google Authentication for user login
3. Set up Firestore Database for storing fashion analyses
4. Configured Firebase Storage for storing uploaded images
5. Generated a service account for backend access

### Google Cloud Services
1. Enabled Vision API on the same project as Firebase
2. Granted Vision API access permissions to the Firebase service account
3. Acquired a Gemini API key for AI-powered recommendations

### Developer Note
_The commit: [57fedea8](https://github.com/jaskirat12/CS651-Group7/commit/57fedea895a4c4b5329fff82017228fe44100149) ("Refactor: Transform FashionThief from utility tool to social platform with enhanced UI/UX, security, and reliability") by Arthur Dean implemented the vast majority of the API's._


## Reminder

> All code, HTML, CSS, JS, images, and config files are included in the GitHub repository according to CS651 Project 2 requirements.

---

