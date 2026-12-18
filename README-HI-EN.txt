# Star Catcher — GitHub Pages + Offline PWA

This folder is ready to upload to the **root** of a GitHub repository.

## Files
- `index.html` — your original Star Catcher game, with only PWA metadata and service-worker registration added. Its CSS and JavaScript remain embedded.
- `manifest.json` — app name, install display settings, and icons.
- `sw.js` — caches the game and icons for offline use.
- `icons/` — 192px and 512px app icons.

## Publish for free with GitHub Pages
1. Create a **Public** repository on GitHub.
2. Upload the contents of this folder (not the outer folder itself) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. Open the `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` link after deployment finishes.

## Install and test offline
1. Open the published link while online and let the game finish loading.
2. Wait a few seconds for the service worker to install and cache the files.
3. Install from the browser menu (Android Chrome / desktop Chrome or Edge). On iPhone, use Safari → Share → Add to Home Screen.
4. Close the game, turn off the internet, and open it again from its installed icon.

## Important
- The first visit requires internet. Offline play is available after the game has been opened online and the cache has completed.
- The game itself is self-contained (inline CSS/JavaScript and Web Audio sound effects), so its current gameplay does not need external assets or APIs.
- If you update the game later, change `CACHE_NAME` in `sw.js` (for example, `star-catcher-pwa-v2`) so devices download the new version.
- This creates an installable web app (PWA), not an Android APK or Play Store listing.
