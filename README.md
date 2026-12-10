# LifeVault

A privacy-first, offline-capable Progressive Web App (PWA) for personal daily tracking, habits, hydration, journaling, and personal finance management.

**Live App:** [dingdong0001.github.io/lifevault](https://dingdong0001.github.io/lifevault/)

---

## Key Features

- **100% Local-First Privacy:** All entries, logs, and financial records stay exclusively inside your device's browser (`localStorage`). Zero external servers or tracking.
- **Offline Progressive Web App (PWA):** Powered by a custom Service Worker (`sw.js`) and Web App Manifest (`manifest.json`) for instant, full-screen standalone launch on Android, iOS, and Desktop—even without an internet connection.
- **Portable JSON Backups:** Built-in export and import tools let you back up your vault or transfer data across devices anytime.
- **Minimalist Dark Interface:** Designed for low-glare daily use with a clean monochrome aesthetic.

---

## Project Structure

```text
lifevault/
├── index.html      # Core single-file application (UI, logic, and local storage engine)
├── manifest.json   # PWA configuration for standalone full-screen installation
├── sw.js           # Service worker for offline caching and background updates
├── icon.svg        # Scalable monochrome vector app icon
└── README.md       # Project documentation
```

---

## Installation (Mobile & Desktop)

1. Open **[https://dingdong0001.github.io/lifevault/](https://dingdong0001.github.io/lifevault/)** in Chrome, Edge, or Safari.
2. Open the browser menu (`⋮` on Android Chrome) and tap **Install app** (or **Add to Home screen**).
3. Launch **LifeVault** directly from your home screen or app drawer.

---

## Data Backup Notice

Because LifeVault stores all data locally in your browser rather than a cloud database, clearing your browser's site data will erase your records. Use the in-app **Export JSON** feature periodically to keep a safe backup.