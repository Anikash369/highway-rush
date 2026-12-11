HIGHWAY RUSH — Online + Offline Web Game

Files:
- index.html: the game, updated with PWA metadata and service-worker registration
- manifest.json: installable web-app settings
- sw.js: caches the game shell for offline use after the first successful online visit
- icons/: app icons

Run locally:
1. Extract this folder.
2. Open a terminal in this folder.
3. Run: python -m http.server 8000
4. On the same computer open: http://localhost:8000

Important:
- Service workers require HTTPS on a hosted website, or localhost for local testing.
- For offline play, open the hosted game once while online and wait for it to finish loading.
- Then install/add it to the home screen if desired. After the first successful cache, it can launch offline.
- The game stores coins, best score, and car ownership in browser localStorage. Data is local to that browser/device and is not synced between devices.
- When publishing an update, change CACHE_NAME in sw.js (for example v2) so devices fetch the new app shell.
