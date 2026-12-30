SSC GD 2027 — PWA package

Files:
- index.html: your supplied checklist, with PWA metadata and service-worker registration
- manifest.json: app name, display mode and icons
- sw.js: basic offline cache for the app shell
- icons/: install icons

Publish for free:
1. Create a PUBLIC GitHub repository.
2. Upload the CONTENTS of this folder (index.html, manifest.json, sw.js, icons folder) to the repository root.
3. Open Settings > Pages.
4. Choose Deploy from a branch, branch main, folder /(root), then Save.
5. Open the published HTTPS URL in Chrome on Android and choose Install app / Add to Home screen.

Notes:
- App name currently set to "SSC GD 2027" based on the uploaded filename/content.
- Keep the repository public for GitHub Pages on GitHub Free.
- Checklist progress uses browser localStorage. It remains on that browser/device and is not synced between devices.
- Offline support caches the app shell. Any third-party resources, if later added, may need separate offline handling.
