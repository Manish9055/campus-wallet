# Campus Wallet 3.0

A mobile-first offline-capable personal finance PWA, with a completely separate trip expense ledger. No actual bank connection or payment processing. Amounts are in INR.

## 1. Create and configure Firebase (Spark plan)

1. Go to https://console.firebase.google.com/ and create a project (Campus Wallet). Analytics is optional and not used. Keep the free Spark plan; no billing upgrade needed for ordinary personal use.
2. Project overview > Add app > Web (`</>`). Register the app; Firebase Hosting is not required. The supplied **Web app config** is already installed in `firebase-config.js` for project `campus-wallet-8da70`. No further configuration edits are needed for this project. This public configuration is not an admin credential. Never include service account keys or passwords.
3. Build > Authentication > Get started > Sign-in method > Google > Enable. Select a support email and save.
4. Build > Firestore Database > Create database > Standard edition if asked > choose a suitable region (e.g. Mumbai if offered) > production mode. In Rules, replace the default rules with the contents of `firestore.rules`, then Publish. Do not leave test-mode rules enabled. Access is restricted by authenticated UID.
5. Authentication > Settings > Authorized domains > Add your actual GitHub Pages hostname (e.g. `yourusername.github.io`, no protocol or repository path).

## 2. Deploy to GitHub Pages

Create or reuse public repository `campus-wallet`. Upload the **contents** of this ZIP at the repository root, not the ZIP or an enclosing folder. Commit changes. In Settings > Pages choose Deploy from a branch > main > /(root) > Save. Open the resulting HTTPS URL. Do not upload personal JSON/CSV backups.

If upgrading 2.0, first export its JSON backup; use the same URL to retain local data if available, or restore that backup. The 3.0 app can read 2.0 backup files. A first Google sign-in offers to copy guest data; if a cloud wallet already exists, choose the correct version after exporting a backup.

## 3. Install and verify

Android: open in Chrome > menu > Install app / Add to Home screen. iPhone: Safari > Share > Add to Home Screen. Open More > Sign in with Google while online; if popup blocked, use the regular browser first. If the browser and standalone app do not share authentication, sign in inside the installed app when possible. Check that More says Synced to cloud. Create a small test transaction, open on a second device with the same Google account, and verify it appears. Test offline entry, close/reopen, reconnect and verify synchronization. Test sign-out and account isolation. Do not use real sensitive data until verified.

## 4. Daily use

Home: see money available and safe daily limit. Add: income, expenses, borrowing/lending, repayments and savings transfers. Budget: set monthly total and protected categories; copy a previous plan. Debts: view people. Trips: create separate groups, enter payer and selected participants, record partial settlements, archive, share via phone share sheet (if supported), or copy/export. More: history, monthly/yearly reports, recurring bills, purchases, cloud controls, backup. Recurring bills are reminders; record the actual payment manually. Trips are isolated: if your own trip costs should affect your personal cash, enter them manually in the personal ledger, avoiding duplicates.

## 5. Storage and limitations

Local mode is ready without configuration. Once Firebase is configured, Google sign-in and cloud sync are implemented but must be tested against your own project. One revision-checked wallet snapshot per user is used, with a practical 850,000 UTF-8 byte limit (not unlimited); export backups and contact the developer for a migration to individual transaction documents if needed. This is a personal app, not a shared multi-user trip editor. Trip reports can be shared, but friends cannot edit them remotely. Concurrent conflicting edits on two devices require choosing a copy; export backups first. Use one device at a time until synced. Local storage and SDK caching are subject to browser behavior and eviction. If the Firebase SDK or auth cannot load offline, guest mode is available; reconnect before editing the signed-in wallet. No automatic bank/UPI integration, background push reminders, PIN or separate account ledger in this release. Public Firebase client configuration is included; no private admin credentials are included. Keep private backups; device storage is not encrypted by the app.
