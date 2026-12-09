# FOCUS GUARD

A mobile-friendly study dashboard web app with:
- Curated YouTube lesson library (only videos manually added by the user appear)
- Focus timer with 25/45/60/custom minute sessions
- Study-time and completed-session tracking
- Visible active time tracking inside this web app
- Weekly analytics, daily goal and streak
- Local browser storage and JSON data export
- Installable PWA shell

## Run locally
Open `index.html` in a browser for basic use. For service worker/PWA features, serve the folder over HTTPS or localhost.

## Deploy to Vercel (phone or computer)
1. Extract the ZIP.
2. Create a GitHub repository named `focus-guard`.
3. Upload all files from this folder to the repository root (not inside an extra nested folder).
4. In Vercel, choose **Add New → Project**, import `focus-guard`.
5. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (or leave default if Vercel detects static files).
6. Deploy. Open the generated HTTPS URL.

## YouTube library
Open **Study YouTube → Add approved video**. Enter a lesson title, channel name and YouTube video URL. The app extracts the video ID and embeds it using YouTube's privacy-enhanced domain. The app only lists videos you manually add.

Important: the app does not independently verify that a video belongs to the channel name entered. It is a personal curated whitelist. It cannot filter the official YouTube app or stop a user opening YouTube elsewhere.

## Screen-time limitation
A normal website cannot inspect Android Digital Wellbeing or usage of other apps. This build records visible active time spent in FOCUS GUARD and section-level time only. Whole-device usage requires a native Android app with Android Usage Access permission, granted by the device owner.

## Data and privacy
All data is stored in localStorage in the current browser on the current device. There is no account, cloud sync or backend in this starter version. Clearing browser data may erase records. Export data in Settings before clearing browser data.

## Next upgrade options
- Supabase login and cloud sync across devices
- Android companion app for whole-device usage (with explicit permission)
- Server-side curated channel verification / YouTube Data API integration
- Admin-managed channel catalogue
