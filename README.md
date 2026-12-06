# Light Bill Calculator

A simple, free electricity bill calculator for rented houses and rooms. It runs in your browser from a single HTML file: no installation and no server needed. Signing in to sync across devices is optional.

**Live app:** https://rizwankhaan.github.io/light-bill-calculator/

## What it does

Enter each meter's old and new reading and the app works out the units used and the amount to pay:

> units = new reading − old reading
> amount = units × per-unit price (rounded to the nearest rupee)

## Features

- **Batches of meters.** Group meters into batches (for example Meters 1–6 in Batch 1, Meters 7–12 in Batch 2). Each batch has its own per-unit price.
- **Flexible batches.** Every batch can have a different number of meters. Add or remove batches and meters at any time.
- **Editable names.** Rename any batch or meter (tenant) whenever you like.
- **Monthly history.** Type a billing month name freely, or pick a saved month from the suggestions to load it. Past readings stay editable.
- **Start new month.** Last month's new readings automatically become this month's old readings.
- **Live totals.** Units and amounts update as you type, with a total for each batch and a grand total.
- **Print / Save as PDF.** A one-page A4 summary of all meters with a Note column for marking paid or unpaid by hand.
- **Print tenant slips.** One slip per tenant, 12 per A4 page, showing the readings, units, rate, total amount and the last date of payment (the app asks for the date when you print). Slips are numbered and have dashed borders for cutting.
- **Export and backup.** Export the current month as CSV, or back up and restore all data as a JSON file.
- **Backup reminder.** The app shows the date of your last backup and a banner when you have not backed up for 14 days. It also offers a backup before you start a new month if the last one is over a week old.
- **Reading checks.** Orange notes appear under a meter when its new reading is lower than the old one, the old reading differs from last month's new reading, or the units are far higher or lower than last month. You are asked to confirm before printing if any warnings remain.
- **Compare with last month.** Each meter shows last month's units with a ▲/▼ percentage change, so unusual usage stands out.
- **Share on WhatsApp.** **Share bill on WhatsApp** sends the main bill as an image, and the **Share** button on each tenant row sends that tenant's slip (with the last payment date you typed in the date box). On a phone this opens the share sheet so you can pick WhatsApp; on a computer the image is saved so you can attach it in WhatsApp Web.
- **Dark mode.** The screen follows your device's light or dark setting. Printouts always stay black on white.
- **Install as an app.** On Chrome or Edge click **Install app** when it appears; on iPhone use Share → Add to Home Screen. Once installed (or visited once), it opens offline with its own icon.

## How to use

1. Open the app and enter your property name and the billing month.
2. Set the per-unit price for each batch and enter the old and new readings.
3. Click **Print / Save as PDF** for the summary sheet, or **Print tenant slips** for individual slips.
4. At the start of the next month, click **Start new month**.

## Where your data is stored

By default all data is stored in your browser's local storage and nothing is sent anywhere. This repository never receives your readings.

- Without signing in, data is saved per browser and per device, so another phone or computer starts empty.
- Clearing your browser data erases the saved data. Use **Backup all data (JSON)** regularly, and **Restore from JSON** to move your data to another device.
- Please do not upload backup or CSV files to this repository, as they contain your tenants' names and readings.

### Optional cloud sync (sign in)

Click **Sign in to sync** and choose **Continue with Google** (or email and password) to keep the same data on all your devices. Once signed in, your data is also saved in a private Firebase (Google) database, so it is stored on Google's servers as well as in your browser. The top of the page shows the status, for example *signed in as you@gmail.com — synced*.

- **Optional.** The app works fully without signing in, and offline. Firebase is only loaded when you sign in.
- **Automatic.** Edits are saved to the cloud a moment after you make them and appear on your other signed-in devices within a few seconds.
- **Offline.** If you are offline, keep working as normal; changes sync when you are back online.
- **First sign-in on a device with different data.** The app asks which copy to keep, and keeps a safety copy of the one it replaces on that device.
- **Sign out** stops syncing and leaves a copy of the data on that device.
- **Deleting is permanent everywhere.** Sync is not a backup, so keep using **Backup all data (JSON)**, especially before starting a new month.
- **Shared access.** Everyone you list in the Firestore rules (for example you and a family member) signs in with their own Google account and sees and edits the same data. If two people edit at the same moment, the latest change wins.
- **Private.** Only the Google accounts listed in your Firestore rules can read or write the data.

#### Setting up your own Firebase project

The Firebase settings in `index.html` (`FIREBASE_CONFIG`) belong to the owner's project. If you host your own copy, create your own (the free Spark plan needs no card):

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com).
2. **Authentication → Sign-in method:** turn on **Google** (set a support email, and optionally a friendlier public-facing project name) and/or **Email/Password** (then add your user under Authentication → Users). Ignore the Android SHA-1 notice.
3. **Authentication → Settings → Authorized domains → Add domain:** add your site's domain without `https://`, for example `yourname.github.io`. Do not put it in the "Safelist client IDs" box, which is for something else.
4. **Firestore Database → Create database:** choose a nearby location (for example `asia-south1`) and **production mode**. Open the **Rules** tab, paste the contents of [`firestore.rules`](firestore.rules) after replacing the two placeholder emails with the exact Google accounts that should have access (use the same email twice if only one person needs it), and click **Publish**. These rules let only those verified emails read or write the shared data and block everything else. Keep real email addresses out of the repository: edit them in the Firebase console, not in the file you commit.
5. **Project settings → Your apps → Web app (`</>`):** register an app, copy the config block, and replace `FIREBASE_CONFIG` in `index.html`. Leave Firebase Hosting unticked, since the site is on GitHub Pages.

The config values in the page are public identifiers, not passwords. Your data is protected by the sign-in and the Firestore rules in step 4, so do not skip that step.

#### Troubleshooting sync

| Message | What it means and what to do |
|---|---|
| *This account is not allowed to use the database* | The Firestore rules do not match the signed-in email. Check the signed-in account's email is listed in the rules exactly (including any new family member), that the rules are **Published**, and wait a minute before retrying. |
| *This website address is not authorised in Firebase* | Add your site's domain under Authentication → Settings → Authorized domains. |
| *This sign-in method is not turned on* | Enable Google or Email/Password under Authentication → Sign-in method. |
| *Could not load sign-in. Are you online?* | The Firebase scripts could not be downloaded. Check your internet connection. The app keeps working with local data. |
| Another device shows old data | Refresh the page. If it still looks wrong, sign out and sign in again; the app will ask which copy to keep. |

## Printing tips

- In the print dialog, choose your printer or "Save as PDF", with paper size **A4**.
- If the browser still prints its own date or title line at the top or bottom, untick **Headers and footers** under More settings.

## Run it yourself

It is one file. Download `index.html` and open it in any modern browser (Chrome, Edge, Firefox or Safari). It works offline.

## Hosting

The app is hosted for free with GitHub Pages. To host your own copy, fork or copy this repository, then go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

## License

Released under the [MIT License](LICENSE).
