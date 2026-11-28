MY LIFE OS V8.0 ULTIMATE EDITION
Upgrade from V3 or V4. Existing Firebase owner account, project, and record paths retained.

BEFORE UPGRADING
1. On the old app, wait for Cloud synced. Home > Export backup. Save the JSON privately.
   Never upload your backup, password, or customer records to GitHub. Confirm the backup opens.
2. Close old app tabs and installed app windows on every device. Avoid old V3/V4 after V8 starts writing.
3. Extract the ZIP. Upload ONLY the seven files inside site/ to the root of the existing GitHub repository:
   index.html, staff.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, qr.js.
   Code > Add file > Upload files > select all seven > Commit changes to main.
   Keep the same GitHub Pages URL and Firebase credentials. Do not upload the site folder itself.
4. Once Pages deployment completes, open the existing site on a laptop online (Ctrl+Shift+R).
   Verify the footer says Version 8.0 Ultimate. Reload again after the service worker updates.
   On iPhone, open online and reload; if using an installed icon, close and reopen it.
   Do not clear site storage or uninstall while any unsynced changes remain.
5. Confirm old records are visible. Try dummy records before using important data.

NEW MODULES
- Repair studio: existing customer job IDs, locally generated QR labels (only the job ID), workflow current status, warranty, compressed JPEG before/after photos (up to six per job; each 150,000 data URL characters maximum), Diagnostic lab and IC knowledge base.
- Finance lab: manually maintained cash/bank/KPay balances, MMK/USD/THB/CNY, manually maintained FX rate per 100 units, assets and capital, supplier directory, budgets matched to Money Manager expense category, separate overheads, estimated net worth, operating profit, break-even and three-month what-if scenario.
- Smart assistant: local search, predefined profit/low-stock/outstanding-payment queries, in-app reminders, optional browser speech recognition (may send audio to browser provider). No generative AI or AI API key.
- Recycle bin: supported deletions can be restored; permanent purge available. Stock, sales, habits, and photos are not soft-deleted. Photos linked to a deleted job remain until restored or purged. Not a full audit log.
- Four accent themes, Ctrl/Cmd+K search shortcut outside input fields, browser Print / Save as PDF for finance report. V4 modules and PWA retained.

DATA & PRIVACY
- Current owner rules are sufficient. No Firebase rule change needed for owner features.
- Optional staff setup: unchanged from V4; use firestore-staff.rules only if deliberately enabling staff.
  See STAFF-SETUP.txt. Test with dummy accounts; no staff access to owner profit or photos.
- Firebase sync is not a backup. Restore replaces all owner records, online only, 450 changed-document limit.
- V8 reads V3/V4 backups with absent new arrays added. V3/V4 apps cannot read the expanded record collection after V8 writes. Do not downgrade casually.
- Photos are private-owner Firestore documents, not Cloud Storage. Obtain consent; avoid screens, faces, customer credentials, or personal content. Not end-to-end encrypted. Photos consume Firestore reads/storage and backup size. Delete unnecessary photos. Free tier quotas still apply.
- Manual wallet balances and estimated net worth are not automatic accounting. Avoid duplicate entries (including repair receivables in Debt Manager). Rates are not live. Foreign balances without rates are excluded. Currency amounts are whole units. Business gross profit follows repair received-date reporting and product/phone sale dates, not audited accounting. Overheads are separate. Forecast is a scenario, not an AI prediction.
- PIN is a local screen lock, not encryption. No biometric login, real background push, formal audit trail, full bilingual translation, automatic double-entry accounting or generative AI backend. These require further implementation/testing, not included. Browser voice input depends on support/permission. PWA/offline cache can be evicted; inventory transactions and first login require internet.

TEST STATUS
- JS syntax, manifest parsing, V3/V4 sample migration, expanded record compatibility, sample profit/balance calculations and QR encode/decode passed.
- Chromium inline UI with mocked Firebase: existing job/task startup, search, monthly insight, QR, break-even, wallet save, recycle/restore passed. Hosted navigation is blocked by build environment; real Firebase, PWA update/offline, photo upload, password reset, staff permissions, voice recognition and actual device tests remain unverified.
- Recommended live tests: old records visible on both devices; add dummy wallet and confirm sync; create dummy job, QR and compressed photo; confirm recycle/restore; export new backup; verify offline launch and reconnect; test staff separately before real customer records.
