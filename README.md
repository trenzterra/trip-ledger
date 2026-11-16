# Trip Ledger

A personal, offline trip expense tracker for Android, like Splitwise but private and free.

- Trips with dates, a home currency, any number of foreign currencies (for multi-country trips) and an optional budget
- Exchange rates per currency at three levels: a trip default, per day (with one-tap historical rates), or per expense; plus an optional "actually charged" amount
- Scan a receipt: on-device text recognition (Google ML Kit, works offline; Latin, Japanese, Chinese, Korean) fills in the amount, date, shop name, category and currency
- Optional: read receipts with Google Gemini using a free API key from aistudio.google.com (Settings ▸ Receipt reading). Better on messy or foreign receipts, translates items, and picks up card charges in your home currency
- Expenses by category (Food, Transport, Hotel, Flights, Shopping, Activities, Groceries, Other; editable in Settings)
- Itemised expenses: list items on any expense; split "by item" (tap who had what, shared items split equally, tax/service shared in proportion). Scanned receipts fill in the items
- Receipt photos (camera or gallery) and PDF receipts attached to each expense
- Optional travel buddies: paid-by, equal or exact splits, net balances, suggested settle-ups, recorded payments
- Summary by category, by day and by person; search and category filter
- Telegram bot: trip members post expenses ("3200 ramen", /add 45 taxi for me) or receipt photos in a group chat; the app pulls them in when opened and the bot replies with balances and summaries. No server needed. Set up in Settings ▸ Telegram bot, then trip ⋯ ▸ Link a Telegram group
- CSV export per trip; full backup/restore (including receipt photos) in Settings
- All data lives in a local database on the phone. Nothing is uploaded anywhere.

## Get the APK

### Option A: let GitHub build it (no Android tools needed)

1. Create a **private** GitHub repo and push this folder to it. From a Mac terminal, inside this folder:
   ```
   git init && git add . && git commit -m "Trip Ledger"
   gh repo create trip-ledger --private --source . --push
   ```
   (Or create the repo on github.com and `git push` to it.)
2. GitHub Actions builds the app automatically (about 5 minutes). Watch it in the repo's **Actions** tab.
3. On your phone, open the repo's **Releases** page and download `TripLedger.apk`.
4. Open the file and allow "Install unknown apps" for your browser when Android asks.

Every push to `main` builds a new release, and it installs **as an update over the old one**, so your data is kept.

### Option B: build it on your Mac with Android Studio

```
npm install
npx cap sync android
npx cap open android        # then Build ▸ Build App Bundle(s) / APK(s) ▸ Build APK(s)
```
Or from the terminal, with the Android SDK installed: `npm run apk`.
The APK ends up at `android/app/build/outputs/apk/release/app-release.apk`.

## Changing the app

The whole app is `www/index.html`. Edit it, then push (Option A) or re-run `npx cap sync android` and build (Option B).
To try it in a desktop browser, run `npx serve www` and open it at phone width.

## Important

- **Keep the repo private.** `android/app/tripledger.keystore` and `android/keystore.properties` are the app's signing key.
  Every build must be signed with the same key to install as an update. If the key is lost, you'd have to uninstall,
  which wipes the data, so back up first.
- **Back up now and then** (Settings ▸ Back up everything) and save the file to Drive/Telegram/email.
  Uninstalling the app or clearing its storage deletes all trips and receipts.
- Restoring a backup **replaces** everything on the phone.
