Budget – PWA package

Files:
- index.html: Budget application
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell caching
- icons/: application icons

Important:
1. Upload the CONTENTS of this folder to an HTTPS static host (or localhost for testing). Opening index.html directly as a file will not enable PWA installation/offline caching.
2. Open the hosted URL once while online. Wait for the page to load; the service worker will cache the app shell.
3. Android: use the browser menu > Install app / Add to Home screen.
4. iPhone: open in Safari > Share > Add to Home Screen.
5. Existing Budget records remain in this browser's LocalStorage on this device. This stage does NOT yet provide user accounts, cloud backup, or cross-device sync. Those are planned for the next backend stage.
6. Do not clear browser/site data until the cloud migration and backup features are implemented.
