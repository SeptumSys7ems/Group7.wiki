Welcome to the Group7 wiki!


# ![Group7Logo_red](https://github.com/user-attachments/assets/481f2f77-1920-423e-9e9f-04af2da13abc) Fashion Lookup - Wiki Home

Welcome to the **Fashion Thief** project documentation!  
This is the official wiki for our CS651 Project 2 submission.

---


## 🌐 Live Deployed App
> [Fashion Lookup Web App](https://frontend-dot-fashionthief-a6f61.uc.r.appspot.com/results/Sd5uHDzappFCGQ6ySitW)  

It's up right now, get ready to steal his look:

<img width="522" alt="Screenshot 2025-04-29 at 9 10 06 AM" src="https://github.com/user-attachments/assets/a24ba257-f67f-45cc-af0e-2ae3ee831937" />

<img width="986" alt="Screenshot 2025-04-29 at 9 18 47 AM" src="https://github.com/user-attachments/assets/ba7062f6-044d-45ba-910c-cf64fca425ed" />



---

## 📜 Project Description

Fashion Thief is a full-stack, cloud-native Single Page Application (SPA) that allows users to upload or pick outfit photos, analyzes the fashion items using **Google Vision API**, and recommends **affordable** and **premium** alternatives generated via **Google Gemini AI**.  

The application leverages:

- ReactJS frontend (fashion-lookup/)
- Node.js/ExpressJS backend (backend/)
- Firebase Authentication + Firestore Database
- Google Cloud Vision API for image analysis
- Google Gemini API for intelligent recommendation generation
- Google Cloud Storage for image hosting
- Google Photos integration for photo picking
- Hosted on Google Cloud Platform


### Structure:

<!--- ![websystem-min (1)](https://github.com/user-attachments/assets/a5686a75-3569-417b-bd6d-21f268107427) -->
![sysdiag](https://github.com/user-attachments/assets/527244c2-8aec-41ba-80a6-68b5763d9c3e)


---

## 📂 Repo Structure

<pre>
```
.  
├── FashionThief  
│   ├── backend  
│   │   ├── Dockerfile  
│   │   ├── app.yaml  
│   │   ├── docker-compose.txt  
│   │   ├── env.yaml  
│   │   ├── middleware  
│   │   │   └── auth.js  
│   │   ├── node_modules  
│   │   ├── package-lock.json  
│   │   ├── package.json  
│   │   ├── routes  
│   │   │   ├── analysis.js  
│   │   │   ├── auth.js  
│   │   │   ├── photos.js  
│   │   │   └── upload.js  
│   │   ├── server.js  
│   │   ├── services  
│   │   │   ├── creds.json  
│   │   │   ├── gemini.js  
│   │   │   └── vision.js  
│   │   ├── t.env  
│   │   └── uploads  
│   ├── fashion-lookup  
│   │   ├── README.md  
│   │   ├── app.yaml  
│   │   ├── node_modules  
│   │   ├── package-lock.json  
│   │   ├── package.json  
│   │   ├── public  
│   │   │   ├── favicon.ico  
│   │   │   ├── index.html  
│   │   │   ├── logo192.png  
│   │   │   ├── logo512.png  
│   │   │   ├── manifest.json  
│   │   │   └── robots.txt  
│   │   ├── src  
│   │   │   ├── App.css  
│   │   │   ├── App.js  
│   │   │   ├── App.test.js  
│   │   │   ├── assets  
│   │   │   │   ├── FashionLogo.js  
│   │   │   │   └── logoR.png  
│   │   │   ├── components  
│   │   │   │   ├── GooglePhotosPicker.js  
│   │   │   │   ├── aboutpage.css  
│   │   │   │   ├── aboutpage.js  
│   │   │   │   ├── contactpage.css  
│   │   │   │   ├── contactpage.js  
│   │   │   │   ├── dashboard.css  
│   │   │   │   ├── dashboard.js  
│   │   │   │   ├── feedpage.css  
│   │   │   │   ├── feedpage.js  
│   │   │   │   ├── history.css  
│   │   │   │   ├── history.js  
│   │   │   │   ├── imageupload.css  
│   │   │   │   ├── imageupload.js  
│   │   │   │   ├── login.css  
│   │   │   │   ├── login.js  
│   │   │   │   ├── mainlayout.css  
│   │   │   │   ├── mainlayout.js  
│   │   │   │   ├── navbar.css  
│   │   │   │   ├── navbar.js  
│   │   │   │   ├── photoPicker.js  
│   │   │   │   ├── post.css  
│   │   │   │   ├── post.js  
│   │   │   │   ├── profilepage.css  
│   │   │   │   ├── profilepage.js  
│   │   │   │   ├── results.css  
│   │   │   │   └── results.js  
│   │   │   ├── contexts  
│   │   │   │   └── AuthContext.js  
│   │   │   ├── firebase.js  
│   │   │   ├── index.css  
│   │   │   ├── index.js  
│   │   │   ├── logo.svg  
│   │   │   ├── reportWebVitals.js  
│   │   │   ├── services  
│   │   │   │   ├── ap.js.dw  
│   │   │   │   ├── api.js  
│   │   │   │   └── apio.js.dw  
│   │   │   └── setupTests.js  
│   │   └── t.env  
│   ├── firebase.json  
│   ├── firestore.indexes.json  
│   ├── firestore.rules  
│   ├── public  
│   │   └── index.html  
│   ├── storage.rules  
│   └── treeStructure.txt  
└── treeStructure.txt
```
</pre>


17 directories, 75 files

---







