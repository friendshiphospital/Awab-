# German A1 Mastery Studio — phone install package

This is an offline-capable Progressive Web App (PWA) for Android and iPhone.

## Android
1. Host this folder on an HTTPS website.
2. Open the URL in Chrome.
3. Choose **Install app** or **Add to Home screen**.

## iPhone / iPad
1. Host this folder on an HTTPS website.
2. Open the URL in Safari.
3. Tap **Share** → **Add to Home Screen** → **Add**.

Open the app once while online so the service worker caches the app shell. After that, the lessons, quizzes, flashcards, and exam work offline. Google Fonts may fall back to local fonts when offline.

Important: iPhone does not install a PWA from a local `file://` HTML file. It must be served over HTTPS.
