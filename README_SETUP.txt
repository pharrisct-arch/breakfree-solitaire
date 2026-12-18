Breakfree Solitaire - PWA Setup Guide
=====================================

This folder contains the PWA wrapper files needed to install Breakfree Solitaire
onto your iPhone or iPad Home Screen as a full-screen offline app:
  - manifest.json  (app name, theme color, full-screen standalone mode)
  - sw.js          (Service Worker for offline caching)
  - icon.svg       (broken-chain app icon)

Step 1: Add your game HTML as index.html
----------------------------------------
Rename your "Breakfree Solitaire.html" file to "index.html" and place it
inside this same folder (alongside manifest.json, sw.js, and icon.svg).

Step 2: Paste these two snippets into index.html
------------------------------------------------
A) Inside <head> ... </head>, replace the existing <meta name="viewport" ...> line with:

  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Breakfree" />
  <meta name="theme-color" content="#051f13" />
  <link rel="manifest" href="./manifest.json" />
  <link rel="apple-touch-icon" href="./icon.svg" />

B) Just before </body>, add this Service Worker registration script:

  <script>
    if ('serviceWorker' in navigator) {
      window.addEventListener('load', () => {
        navigator.serviceWorker.register('./sw.js').catch(() => {});
      });
    }
  </script>

Step 3: Deploy on Netlify (Drag & Drop)
---------------------------------------
1. Go to https://app.netlify.com/drop
2. Drag this entire folder (containing index.html, manifest.json, sw.js, and icon.svg)
   into the upload box.
3. Wait a few seconds for your live HTTPS URL (e.g., https://your-site.netlify.app).

Step 4: Install on iPhone or iPad
---------------------------------
1. Open your Netlify URL in Safari on your iPhone or iPad (must be Safari).
2. Tap the Share button (square with an upward arrow).
3. Scroll down and tap "Add to Home Screen".
4. Tap "Add".

Done! Open the Breakfree icon from your Home Screen. Load it once while online so
the Service Worker caches the game and CDN scripts for offline play.
