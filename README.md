# Light Bill Calculator

A simple, free electricity bill calculator for rented houses and rooms. It runs entirely in your browser from a single HTML file: no installation, no server, no sign-up.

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

Click **Sign in to sync** to keep the same data on all your devices. After you sign in, your data is also saved in your own Firebase (Google) database, so it is stored on Google's servers as well as in your browser.

- It is optional. The app works fully without signing in, and offline.
- Edits sync automatically a moment after you make them, and show up on your other signed-in devices.
- The first time you sign in on a device that already has different data, the app asks which copy to keep, and keeps a safety copy of the one it replaces on that device.
- **Sign out** stops syncing and leaves a copy of the data on that device.
- Keep using **Backup all data (JSON)** as an extra safety copy.

#### Setting up your own Firebase project

The Firebase settings in `index.html` (`FIREBASE_CONFIG`) belong to the owner's project. If you host your own copy, create your own:

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com) (the free Spark plan needs no card).
2. **Authentication → Sign-in method:** turn on **Google** and/or **Email/Password** (for Email/Password, add your user under Authentication → Users).
3. **Authentication → Settings → Authorized domains:** add your site's domain, for example `yourname.github.io`.
4. **Firestore Database:** create a database in production mode, then open the **Rules** tab and paste the contents of [`firestore.rules`](firestore.rules) after replacing `YOUR_EMAIL@example.com` with your own email. Click **Publish**. These rules let only your verified email read or write your data.
5. **Project settings → Your apps → Web app:** copy the config and replace `FIREBASE_CONFIG` in `index.html`.

The config values in the page are public identifiers, not passwords. Your data is protected by the sign-in and the Firestore rules in step 4, so do not skip that step.

## Printing tips

- In the print dialog, choose your printer or "Save as PDF", with paper size **A4**.
- If the browser still prints its own date or title line at the top or bottom, untick **Headers and footers** under More settings.

## Run it yourself

It is one file. Download `index.html` and open it in any modern browser (Chrome, Edge, Firefox or Safari). It works offline.

## Hosting

The app is hosted for free with GitHub Pages. To host your own copy, fork or copy this repository, then go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

## License

Released under the [MIT License](LICENSE).
