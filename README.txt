21-Day Reset Tracker — PWA package

Files:
- index.html: tracker
- manifest.webmanifest: installable app metadata
- sw.js: offline caching
- icons/: app icons

IMPORTANT:
A Progressive Web App must be served from HTTPS (or localhost). It cannot be installed as a PWA directly from a file:// URL.

Quick deployment with GitHub Pages:
1. Create a GitHub repository (for example: 21-day-reset).
2. Upload all files and folders from this package to the repository root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for the Pages URL, which looks like https://YOUR-USERNAME.github.io/21-day-reset/.
6. Open that URL in Chrome on Android.
7. Tap ⋮ > Install app (or Add to Home screen) and confirm.

Your tracker data is saved in the browser's local storage on that device. Do not clear Chrome site data if you want to keep it. Use Export my data periodically for a backup.
