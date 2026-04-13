# 📜 Arcane Scribe - Project Readme

**Arcane Scribe** is a specialized D&D 5e productivity tool designed for Wizards and Game Masters. It manages the logistical complexities of maintaining multiple physical spellbooks, calculating transcription costs, and tracking arcane material wealth.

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

### **v1.6: The Omniscient Search **
* **Global Search Bar:** Added a header search that scans every book in the library simultaneously.
* **Search Context:** Implemented "Book Tags" in search results so users know exactly which grimoire a result belongs to.
* **Teleportation Logic:** Added a "Go to Book" feature that switches tabs and highlights a spell found via search.

## 🚀 Version Evolution: v1.0 to v2.5

### **v1.0 - v1.5: The Core Pivot**
* **Total Rebrand:** Transitioned from a generic NPC tracker to a dedicated spellbook manager.
* **The Library Architect:** Implemented a multi-tab system where each tab represents a physical book, synced directly to unique tabs in a Google Spreadsheet.
* **Transcription Logic:** Built-in rules for spell levels (1 page per level) and scribing mechanics.
* **Wizard Specialty:** Added support for half-cost and half-time scribing for specialized schools.

### **v1.6 - v1.8: UX & Discovery**
* **Omniscient Search:** Added a global search bar in the header to find spells across all grimoires simultaneously.
* **React-Style Feedback:** Replaced intrusive modals and alerts with a seamless **Toast Notification** system for saving and loading states.
* **Short Links & QR Codes:** Integrated a dynamic QR generator on the setup screen for instant mobile sharing via URL parameters (`?gas=...`).
* **Continuous Persistence:** Implemented a debounced **Autosave** engine that pushes changes to the cloud after every edit.

### **v1.9 - v2.2: Advanced Logistics**
* **The Chronometer:** Shifted from simple hours to granular **Hours & Minutes** tracking with quick-adjust buttons.
* **Arcane Inventory:** Created a global "Component GP" ledger shared across all books to track ink and fine dust stocks.
* **Automated Ledger:** Version 2.0 introduced automatic GP deduction from inventory upon spell completion (and refunds upon rollback).
* **Capacity Hard Limits:** Added "Max Page" configuration per book. The app now prevents scribing new spells if a physical book is full.

### **v2.3 - v2.5: PHB Compliance & Final Polish**
* **PHB Defaults:** Standardized the app to default to D&D 5e rules: 2 hours and 50gp per spell level.
* **Persistent Config:** Global scribing rates and book capacities are now saved to a dedicated `Config` sheet in the Google Spreadsheet, ensuring shared libraries stay consistent.
* **Cantrip Correction:** Refined the level-tracking logic to properly distinguish Cantrips (Level 0) while maintaining the 1-page minimum required for physical storage.

---

**Current Version:** 2.5  
**Built for:** Dungeons & Dragons 5th Edition (Wizard Class)
---

## 🛠️ Technical Implementation

### **Data Architecture**
The application uses a **hybrid storage model**:
1.  **Local Storage:** High-speed cache for immediate UI responsiveness.
2.  **Google Sheets (via GAS):** Primary database for cross-device syncing and permanent backups.

### **Google Sheet Requirement**
To utilize the cloud features, your spreadsheet must contain:
* **Spellbook Tabs:** Named after your books.
* **Config Tab:** To store global variables and book capacities.
* **Headers (Row 1):** `name`, `level`, `hours`, `m`, `special`, `completed`, `notes`.

### **Cloud Deployment**
The application requires the **Arcane Scribe Apps Script** (provided in the Setup menu) to be deployed as a Web App with access set to "Anyone."

---

## 🧪 Key Features at a Glance
* **Granular Scribing:** Log precise minutes of study during rests.
* **Inventory Guard:** Visual warnings if your arcane component stock is too low to finish a spell.
* **Teleportation Search:** Jump from a global search result directly into the correct book and edit screen.
* **Shareable Grimoires:** Generate a QR code that your DM or party can scan to see your current spellbook in real-time.
