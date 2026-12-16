# YIHUI · R&D

The R&D workspace is a static web app intended for GitHub Pages.

## GitHub Pages
In repository Settings → Pages, select **Deploy from a branch**, **main**, **/(root)**, then Save. The published URL is https://yhcoffee.github.io/rnd/.

## Firebase setup (rndev-7eadf)
1. Open Firebase Console → rndev → Authentication → Sign-in method, enable Anonymous.
2. Open Realtime Database. If not yet created, create in locked mode. Confirm the database URL matches `firebase-config.js`.
3. In Realtime Database → Rules, publish the contents of `database.rules.json` before using cloud sync. These rules assume the database is dedicated to R&D. If it contains unrelated applications, merge the rules carefully without granting a parent-level public read/write.
4. Open the deployed app; it will authenticate anonymously in the background and sync automatically. No device IDs, device approval, or manual login are required.
5. The shared workspace is saved automatically at `rnd/workspace`. Never put actual recipe data in this GitHub repository. No login screen is shown. Anonymous authentication happens in the background. Anyone who visits the public app can read and modify the shared workspace; do not store confidential data. Export regular backups.

## Local data and conflict handling
The app continues saving data to browser storage when offline. An older device cannot automatically overwrite a newer cloud revision; if both versions changed independently, sync pauses until a user exports or chooses which workspace to retain. Browser selection and comparison overlays remain local.
For an existing local workspace, export a JSON backup from the old HTML app, then restore it in the published app. If a cloud workspace already exists, resolve the conflict explicitly.
