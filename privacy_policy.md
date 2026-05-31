# Privacy Policy for ScanVault

**Effective Date: May 31, 2026**

This Privacy Policy describes how **ScanVault** ("we", "us", or "our") handles, processes, and protects your information when you use our mobile application, ScanVault - PDF Scanner & OCR (the "App").

We are committed to maintaining the absolute privacy and security of your personal data. Because ScanVault is designed as an **offline-first application**, we do not collect, store, share, or upload any of your files, images, or documents to external servers.

---

## 1. Summary of Core Privacy Principles
* **100% Offline-First:** All document scanning, OCR (Optical Character Recognition) text extraction, PDF generation, and search queries are performed entirely offline on your mobile device.
* **No Server Uploads:** Your documents, images, text selections, and security passwords never leave your device.
* **No Tracking or Analytics:** We do not integrate any third-party tracking, profiling, or analytical SDKs in the App.

---

## 2. Permissions We Request & Why
To deliver the core scanning and reading features, the App requests access to specific device permissions. These are used strictly on-device:

### A. Camera Permission (`android.permission.CAMERA`)
* **Purpose:** Allows you to capture physical paper documents, receipts, or agreements using your device's camera.
* **Data Handling:** Photos taken inside the App are temporarily processed in your device's memory, warped/cropped per your settings, and saved directly into the App's local sandboxed directory. We never upload your camera feed or scanned images.

### B. Storage Permissions (`READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`)
* **Purpose:** Required to let you import existing PDF documents from your device's downloads, documents, or file manager folders into your App library, and to save compiled PDF files back to your device's shared storage.
* **Data Handling:** Files are secure-copied and indexed inside the App's offline sandboxed folder structure.

---

## 3. Data Storage & Security
* **Relational SQLite Indexing:** Your library index, categories, and OCR search content are stored locally in an encrypted sandboxed SQLite database file (`scans.db`) managed natively by your device's operating system.
* **Password Encryption:** If you opt to set password protection locks on your compiled PDFs, they are hashed and verified completely offline using standard hashing algorithms.
* **Data Deletion:** Deleting a document project from your App library permanently wipes all corresponding physical image assets and database indices from your device. Uninstalling the App instantly and completely erases all App data and documents from your storage.

---

## 4. Third-Party Services & Data Sharing
ScanVault does **not** sell, trade, rent, or share any user data. The App:
* Does not contain advertisements.
* Does not integrate third-party analytics (such as Google Analytics or Firebase Analytics).
* Does not link to any social media platforms or external cloud storage integrations by default.

---

## 5. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. Since the App is fully offline and does not connect to the internet, any changes will be made available through App store updates. You are advised to review this policy periodically for any changes.

---

## 6. Contact Us
If you have any questions or feedback regarding this Privacy Policy or our offline-first data handling methods, please contact us at:

* **Email:** [support@yourdomain.com] (Update this with your official support email)
