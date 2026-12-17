UC 33 Chak Shafi - Android Installable Website (PWA)

Files:
- index.html: the existing worker management website, adapted for PWA installation
- manifest.json: app name, icon, standalone display settings
- sw.js: offline app-shell cache
- icon-192.png and icon-512.png: Android app icons

Publish these files in the ROOT of the SAME GitHub Pages repository, replacing the old index.html and adding the other files. Keep the same repository and GitHub Pages URL.

IMPORTANT DATA NOTES:
1. Existing worker records are stored in the browser's localStorage under the key uc33_workers. Publishing these files does not delete that browser storage, but browser/app storage is device- and browser-profile-specific.
2. Open the same GitHub Pages URL on the same phone/browser that currently has the records. Do not clear browser data or uninstall/reset the browser before confirming a backup.
3. Your existing share-link feature puts worker personal details (including CNIC and mobile) in the URL fragment. Treat such links as private. Share only with trusted recipients.
4. The original HTML option is spelled “Sanitary Worker” (not “Sentry Worker”); it has been kept exactly as in the supplied code. Driver and Assistant Supervisor, plus Ration Card Yes/No, are retained.
5. The app shell can open offline after it has loaded once, but localStorage data is not automatically synced or backed up online.
