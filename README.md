# 📜 Arcane Scribe - Version History & Readme

**Arcane Scribe** is a specialized web application designed for Dungeons & Dragons 5e players to manage Wizard spellbooks. It provides a digital interface for tracking the physical constraints of scribing magic, including page counts, gold costs, and transcription time.

---

## 🚀 Evolution Summary: v1.0 to v1.6

### **v1.0: The Foundation**
* **Pivot from NPC Tracker:** Stripped the original "Entity" logic to focus on "Spells."
* **Multi-Book Management:** Introduced the concept of treating Google Sheet tabs as individual physical spellbooks.
* **Page Calculation:** Implemented the logic where each spell level consumes 1 page (e.g., a 3rd-level spell takes 3 pages).
* **Dynamic Naming:** Spellbooks now pull their titles directly from the sheet tab names.

### **v1.1: The Scribe’s Workflow**
* **Transcription Progress:** Added a percentage-based tracker to indicate how much of a spell has been copied.
* **Completion Logic:** Introduced a "Completed" status to visually distinguish ready-to-cast spells from those still being scribed.
* **Full CRUD Functionality:** Enabled the ability to Edit and Delete spells after they have been added.
* **Local Persistence:** Integrated `localStorage` so data remains between browser refreshes even without a cloud connection.

### **v1.2: The Chronomancer Update**
* **Time-Based Tracking:** Replaced simple percentages with a "Hours Contributed" system.
* **Class Specialty Toggle:** Added the "Wizard Specialty" discount, automatically halving scribing time and gold cost for spells within a wizard's specific school.
* **Real-Time Calculator:** Added a dynamic calculation box in the modal that predicts remaining hours and gold required based on level and specialty.

### **v1.3: Master’s Instructions**
* **Embedded Documentation:** Added full Google Apps Script and Spreadsheet setup instructions directly into the "Setup" screen.
* **QR Code Integration:** Integrated `qrcode.js` to generate a "Scan to Join" code for mobile syncing.
* **Short Link Support:** Added URL parameter detection (`?gas=...`) allowing DMs to share a pre-configured link that automatically connects players to the correct database.

### **v1.4: Finalized Integration**
* **Restored Options Menu:** Re-implemented the global configuration panel for setting max book capacity and base scribing rates.
* **Standardized Backend:** Finalized the Google Apps Script to enforce a strict column order: `name`, `level`, `hours`, `special`, `completed`, `notes`.

### **v1.5: The Library Architect**
* **Book Manager:** Added the ability to create and delete entire spellbooks from within the app interface.
* **Dynamic Sheet Sync:** Updated the backend to automatically create or delete actual tabs in the Google Spreadsheet to match the app's state.
* **Export Protocol:** Enforced header validation to ensure human-readable spreadsheets.

### **v1.6: The Omniscient Search (Current)**
* **Global Search Bar:** Added a header search that scans every book in the library simultaneously.
* **Search Context:** Implemented "Book Tags" in search results so users know exactly which grimoire a result belongs to.
* **Teleportation Logic:** Added a "Go to Book" feature that switches tabs and highlights a spell found via search.

---

## 🛠️ Technical Setup

### **Google Sheet Headers**
To ensure compatibility with the sync engine, every tab in your spreadsheet must contain these headers in Row 1:
`name` | `level` | `hours` | `special` | `completed` | `notes`

### **Deployment Code**
The application requires a **Google Apps Script** deployed as a **Web App** with access set to **"Anyone"**. This script acts as the bridge between the HTML interface and your Google Drive.

---

## 🧪 Current Feature Set
* **Real-time Progress Bars:** Visual feedback on scribing status.
* **Automatic Costing:** Calculations based on standard 5e rules ($50gp/2hrs per level$).
* **Capacity Alerts:** Monitors "Ink Capacity" (pages used vs. book limit).
* **Cloud & Local Sync:** Hybrid storage ensures you can work offline and sync when ready.
