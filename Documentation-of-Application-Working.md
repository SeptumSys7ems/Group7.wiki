
----

# Demonstration

Working functionality of the **FashionThief** application, based on live tests by different team members.

## Team Member Demonstrations

### Arthur (Kronaeon)
- Uploaded a fashion image via Dragging into the upload area.
- Successfully received outfit analysis and affordable alternatives.
- Results in clickable links
**Dragging File:**
![Screenshot 2025-04-29 at 2 51 41 AM](https://github.com/user-attachments/assets/a095f90e-4333-4b23-af23-b4d060fb41af)
**Uploaded:**
![Screenshot 2025-04-29 at 2 50 14 AM](https://github.com/user-attachments/assets/75b77188-f26b-4f13-b655-65a7b0cd7c8d)
**Processed (analysis and affordable alternatives):**
![Screenshot 2025-04-29 at 2 49 21 AM](https://github.com/user-attachments/assets/a2c649c8-8749-418c-89e6-d4245f0909de)
![Screenshot 2025-04-29 at 2 49 11 AM](https://github.com/user-attachments/assets/492022ca-6000-4361-9417-88494ef9148b)
**Product:**
![image](https://github.com/user-attachments/assets/5b9a81ab-20c7-4176-870b-c1d6e53a8040)


##### This all results in the changes homepage!

![image](https://github.com/user-attachments/assets/619a8f9c-862e-46c6-af78-47aa18977748)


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

## Issues Board:

<img width="1270" alt="Screenshot 2025-04-29 at 9 47 07 AM" src="https://github.com/user-attachments/assets/5969ac06-b9c6-4251-99f0-977585a84bdb" />


### Example Fixes:

**Fixes are linked through their commit link, and the issues are closed.**
<img width="979" alt="Screenshot 2025-04-29 at 9 47 42 AM" src="https://github.com/user-attachments/assets/d19134ed-0d71-424c-862b-391d37786205" />

**Some Fixes require multiple implementations, and can only be partially patched at times:**
<img width="754" alt="Screenshot 2025-04-29 at 9 45 08 AM" src="https://github.com/user-attachments/assets/3d4ad3a5-f95d-4f10-b7d9-544ec2855d5f" />

---

## Conclusion
The FashionThief application has been thoroughly tested across different users and scenarios. All functionalities — uploading, analyzing, retrieving alternatives, posting, and storing to database — are working as intended.

---




