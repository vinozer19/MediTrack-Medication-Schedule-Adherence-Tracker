# 💊 MediTrack — Medication Schedule & Adherence Tracker

> A modern, privacy-focused web application for organizing medication schedules, tracking adherence, managing reminders, and viewing medication activity through a clean and responsive dashboard.

## ✨ Features

* 🏠 **Dashboard** — Get an overview of your medication routine and upcoming activities.
* ⏰ **Schedule Management** — Organize medications according to their reminder times and frequency.
* 💊 **Medication Management** — Add, manage, and track medication details.
* 📊 **Adherence Analytics** — Monitor medication-taking patterns and adherence.
* 📅 **Calendar View** — View medication schedules based on dates.
* 🔔 **Browser Notifications** — Enable reminder notifications through the browser.
* 💾 **Local Data Storage** — Store application data directly in the browser using LocalStorage.
* 📱 **Responsive Design** — Optimized for desktop, tablet, and mobile screens.
* 🔐 **Privacy Focused** — No backend database is required for the current implementation.

## 💊 Medication Information

Each medication can include:

* Medication name
* Dosage
* Frequency
* Reminder time
* Start date
* End date
* Personal notes

### Supported Frequencies

* Once daily
* Twice daily
* Three times daily
* As needed

## 🛠️ Tech Stack

| Technology            | Usage                              |
| --------------------- | ---------------------------------- |
| HTML5                 | Application structure              |
| CSS3                  | Styling and responsive UI          |
| JavaScript            | Application logic and interactions |
| LocalStorage          | Client-side data persistence       |
| Web Notifications API | Browser reminders                  |
| Google Fonts          | Inter typography                   |

## 📂 Project Structure

```text
MediTrack-Medication-Schedule-Adherence-Tracker/
│
├── index.html
├── style.css
├── app.js
└── README.md
```

### `index.html`

Contains the main application structure, navigation, dashboard container, medication form, modal, and interface elements.

### `style.css`

Handles:

* Responsive layouts
* Dashboard components
* Navigation
* Forms
* Cards
* Modal styling
* Buttons
* Mobile layouts

### `app.js`

Handles the application's functionality, including:

* Medication management
* Schedule handling
* Adherence tracking
* LocalStorage
* Notifications
* Analytics
* Calendar functionality
* Dynamic UI rendering

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/vinozer19/MediTrack-Medication-Schedule-Adherence-Tracker.git
```

### Navigate to the Project

```bash
cd MediTrack-Medication-Schedule-Adherence-Tracker
```

### Run the Application

Open `index.html` directly in your browser.

For development, you can use **VS Code with Live Server**.

## 💾 Data Storage

MediTrack uses the browser's **LocalStorage API** to store application data.

```text
User
  │
  ▼
MediTrack
  │
  ▼
Browser LocalStorage
  │
  ├── Medications
  ├── Schedules
  └── Tracking Data
```

The current version does not require a backend server or external database.

> **Note:** Clearing the browser's site data or LocalStorage may remove locally stored application information.

## 🔔 Notifications

MediTrack can use the browser's **Notification API** to provide medication reminder notifications.

Users must grant notification permission in their browser for this functionality to work.

## 📱 Responsive Design

MediTrack adapts its interface for:

* 💻 Desktop
* 💻 Laptop
* 📱 Mobile
* 📲 Tablet

The responsive layout adjusts navigation, forms, cards, and content according to the available screen size.

## 🔐 Privacy & Safety

MediTrack is designed with a **privacy-first, local-storage-based approach**.

* Data is stored locally in the user's browser.
* No backend database is required in the current version.
* Medication information is intended for personal tracking.
* The application does not provide medical diagnosis or treatment recommendations.

> ⚠️ **Disclaimer:** MediTrack is a medication organization and tracking tool. It is not a medical device and should not replace advice from a qualified healthcare professional.

## 🎯 Project Goals

MediTrack demonstrates the development of a practical frontend application featuring:

* Interactive dashboards
* CRUD-style data management
* Browser-based persistence
* Notification functionality
* Data visualization
* Calendar organization
* Responsive web design
* Accessible UI components

## 🔮 Future Enhancements

* [ ] User authentication
* [ ] Cloud data synchronization
* [ ] Multi-device synchronization
* [ ] Advanced adherence reports
* [ ] PDF/CSV export
* [ ] Medication history
* [ ] Recurring notification improvements
* [ ] Backup and restore
* [ ] Progressive Web App (PWA) support
* [ ] Offline functionality
* [ ] Caregiver sharing with user consent

## 👨‍💻 Author

**Vinozer Shahul F**

---

⭐ **If you find this project useful, consider giving it a star!**

**MediTrack — Track medications. Stay organized. Put privacy first.**
