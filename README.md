# Monarch Photo Album (home-screen launcher)

A home-screen launcher for the Monarch Photo Album, a staff photo directory built on Google Apps Script.

Apps Script pages can't be installed as phone apps. This page gives the album its own name and butterfly icon. Opened from the home screen, it goes straight to the Apps Script app. Opened in a browser, it shows the install steps.

- **`index.html`**: the launcher, which holds the Apps Script `/exec` URL in `APP`. A new Apps Script deployment means editing that and pushing. (Deploying a *new version* of the same deployment keeps the URL, so nothing changes here.)
- **`manifest.webmanifest`** and **`icons/`**: the app name and icons, made from `student-photo-album/assets/logo-1024.png`.
- **`sw.js`**: an empty service worker that makes the launcher installable. It caches nothing.

No student data is here. Signing in and who can see the album are still handled by Apps Script (staff list in the Sheet).
