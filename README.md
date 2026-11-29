# Spendly – Income & Expense Tracker (LKR)

A mobile-friendly web app (installable PWA) for tracking income and expenses. No backend, no build step. Data is stored in your own browser (localStorage). Use **Profile → Backup & restore** to keep a JSON backup.

## Put it online with GitHub Pages
1. Create a new GitHub repository (for example `spendly`).
2. Upload everything in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the `icons` folder, `README.md`) to the repository root.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
4. After about a minute your app is live at `https://<your-username>.github.io/<repo-name>/`. Share that link.

## Install on a phone
- **Android (Chrome):** open the link, tap the ⋮ menu, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

It then opens full screen like a normal app and works offline.

## Good to know
- Each person's data lives only on their own device and browser. Sharing the link does not share your entries.
- Clearing browser data erases entries, so download a backup now and then.
- To release an update, change the files and bump `C='spendly-v1'` in `sw.js` (for example to `spendly-v2`) so phones fetch the new version.
