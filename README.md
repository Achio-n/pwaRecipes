#  Savorly Recipe Manager (PWA)

**Author:** Jesse Newberry  
**Course:** INF 694G_VA
**Date:** October 23, 2025

---

##  Overview
**Savorly** is a responsive recipe manager demo built with **Materialize CSS** that demonstrates key Progressive Web App (PWA) features:
- Offline functionality using a **Service Worker**
- Installable via a **Web App Manifest**
- Local storage with **IndexedDB**
- Optional Firebase sync for online updates

Users can view, add, and manage recipes whether online or offline.

---

## Technologies Used
- HTML5, CSS3, JavaScript (ES Modules)
- [Materialize CSS](https://materializecss.com/)
- IndexedDB (via [idb](https://github.com/jakearchibald/idb))
- Firebase Realtime Database (optional)
- Service Worker + Manifest for PWA functionality

---

## PWA Features
- **Offline caching:** essential files are stored locally by the service worker  
- **Installable:** includes `site.webmanifest` and PWA icons  
- **Fallback page:** `offline.html` shown when offline pages aren’t cached  
- **Sync indicator:** shows online/offline status  

---

## Running the App
1. Clone this repository:
   ```bash
   git clone https://github.com/Achio-n/pwaRecipes.git
   cd pwaRecipes

2. Start a local server (PWA requires https or localhost)
   bash
   npx serve .

3. Open http://localhost:3000
    The sergvice worker will register and cache assets

Testing Offline
1. Open DevTools → Network → choose Offline

2. Reload the page — cached content should still load