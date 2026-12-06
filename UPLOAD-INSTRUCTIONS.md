# Uploading to GitHub (https://hotelvanashree.github.io/Hotelvanashree-/)

Your customer data lives in each phone's browser (IndexedDB "vanashreeDB"). Uploading new files does NOT touch it.
**Before updating, open the old site on each device and tap: इतर पर्याय → बॅकअप / सेटिंग → बॅकअप घ्या.**

1. Unzip `Hotelvanashree-site.zip` on your computer.
2. Open your repository on github.com → **Add file → Upload files**.
3. Drag in ALL of these, keeping the folders:
   - `index.html`, `manifest.json`, `service-worker.js`
   - the `icons` folder (icon-192.png, icon-512.png)
   - the `lib` folder (html2pdf.bundle.min.js and its LICENSE file)
4. Write a message like "Update billing app" → **Commit changes** (same branch GitHub Pages uses).
5. Wait ~1 minute. Open the site on the phone. A green bar "नवीन आवृत्ती उपलब्ध आहे → अपडेट करा" may appear; tap it. If not, close and reopen the app once.
6. Check: orders list shows your old bills; open one bill; try PDF download.

Later updates: when you change only index.html, nothing else is needed. If you ever change files in `lib/` or `icons/`,
also change `const CACHE = 'vanashree-v3'` in service-worker.js to `v4`, `v5`... so phones fetch the new copy.

Project structure (all paths are relative, so they work under /Hotelvanashree-/):
index.html, manifest.json, service-worker.js, icons/icon-192.png, icons/icon-512.png, lib/html2pdf.bundle.min.js
