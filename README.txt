Tempo Chess Coach - offline-ready PWA package

This folder contains the app, icons, Stockfish engine files, and an offline service worker.

1. Upload ALL files in this folder to the same folder in a GitHub repository (or another HTTPS host).
2. Open the hosted app while connected to the internet. Keep it open until it finishes loading.
3. Close and reopen it once while still online. This lets the service worker activate and cache the app and its dependencies (including the chess.js CDN script and Google Fonts when requested).
4. Test by enabling Airplane mode and reopening the app. The app shell and Stockfish engine should be available offline after they have been cached.
5. To package as an Android APK, enter the HTTPS app URL at https://www.pwabuilder.com and generate an Android package.

Important:
- The first visit and first cache setup require internet. A PWA/TWA APK is not guaranteed to work on its very first launch with no connection.
- The chess.js library and Google Fonts are loaded from CDNs. They are cached after a successful online load; if the CDN requests fail before caching, those parts may not work offline.
- Keep the file names and folder structure unchanged.

Stockfish:
- Engine files included: stockfish-19-lite-single.js and stockfish-19-lite-single.wasm.
- In Menu > Settings, check that "Engine in use" says Stockfish after loading online.
