# FORGE v1.0
Static personal workout tracker. No backend, subscription or external dependencies.

## Publish on GitHub Pages
1. Create a new public repository named `forge-workout` (do not use your existing game repository).
2. Extract this ZIP and upload the files directly to the root of the new repository. Commit them to main.
3. Open Settings > Pages. Under Build and deployment, choose Deploy from a branch, main, / (root), then Save.
4. Wait for the Pages URL to appear, then open it in Safari on iPhone. Share > Add to Home Screen.

The app code is public; personal records are stored locally in the browser, not committed to GitHub. Export JSON backups from Settings and keep them somewhere private. Data is not synced between devices. Offline caching requires a successful initial hosted visit. Rest timer runs while the page is active; no background notification guarantee.

For desktop local testing, run `python -m http.server 8000` from this folder and visit http://localhost:8000.
