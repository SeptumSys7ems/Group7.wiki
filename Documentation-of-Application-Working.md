#### SHOW A SEPERATE SCREEN SHOT showing results for each user in your team (minimum 2 people must be demonstrated) SHOW A SCREEN SHOT after adding a new image to the facebook account and the resulting change in output when running the Application Screenshots of the data stored in "Google Database" Screenshots showing how the application uses the Google Vision API and what calls are made and example of returned results

----

# Demonstration

Working functionality of the **FashionThief** application, based on live tests by different team members.

## Team Member Demonstrations

### Arthur (Kronaeon)
- Uploaded a fashion image via Dragging into the upload area.
- Successfully received outfit analysis and affordable alternatives.
- Posted the results to the community feed.

> 📸 _(Insert a screenshot of Arthur’s analysis result page here.)_

---

### Praveen (praveenbhandari)
- Uploaded an outfit image manually from local storage.
- Verified correct detection of clothing categories using Vision API.
- Viewed premium and budget alternatives on the results page.

> 📸 _(Insert a screenshot of Praveen’s analysis result page here.)_

---

### Crispino (Onipsirc)
- Added a new outfit image after initial login.
- Confirmed automatic update of history and feed after a new analysis was performed.

1. Initial Page
![image](https://github.com/user-attachments/assets/c322e2ce-7c1f-477a-8580-464b12aa7708)
2. Upload Image Dropdown
![image](https://github.com/user-attachments/assets/40ef0426-9eae-467b-bd91-7ecf83166279)
3. Analyze Outfit appears after uploading image.
![image](https://github.com/user-attachments/assets/aa4254b0-cb9e-4283-bcc9-437cd4248192)
4. Results Page with Premium and Affordable options.
![image](https://github.com/user-attachments/assets/d0d64573-1271-4665-9d6f-63d4112f3638)
5. Going Back to Feed will list all previous outfits uploaded by user.
![image](https://github.com/user-attachments/assets/2b7fe4e8-7e4c-451d-ae51-d1d055342f8d)

---

## Uploading New Images to Social Network X (Google Photos)

- Uploaded a **new outfit photo** via Google Photos Picker.
- Selected the image from the Photos API.
- Confirmed that the new photo was analyzed without previous duplication.

![image](https://github.com/user-attachments/assets/a2a361d7-b5d0-4ecf-84d9-85e690606b2d)

---

## Example Database Storage View (Firestore)

- Saved results for each analysis in Firestore:
  - Original uploaded image URL
  - Detected clothing items
  - Premium and affordable product recommendations
  - Timestamps and user metadata

![image](https://github.com/user-attachments/assets/47e0c924-40de-4c76-b922-91798405bce8)

---

## API Usage Demonstrations

### Vision API

- Each uploaded image sent to Vision API.
- Successfully detected labels like "shirt," "pants," "sneakers," etc.

![image](https://github.com/user-attachments/assets/888c89aa-e4eb-4ecb-82f2-c59817b29277)

---

### Gemini API

- Each detection set (labels + objects) used as prompt for Gemini API.
- Gemini returned structured JSON with alternative clothing options.

![image](https://github.com/user-attachments/assets/ce783fe4-fbb7-457d-90a8-cbd5ea1533de)

---

## Conclusion
The FashionThief application has been thoroughly tested across different users and scenarios. All functionalities — uploading, analyzing, retrieving alternatives, posting, and storing to database — are working as intended.

---




