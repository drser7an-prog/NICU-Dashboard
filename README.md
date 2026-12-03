# NICU Dashboard – website (GitHub Pages)

Note: the hospital network blocks github.io – inside the hospital use https://bit.ly/nicu-database or the Android app.

Installable website of the MCH-HB NICU dashboard (Dashboard 2.0 + Dashboard view, 2.0 by default).
Works on iPhone, Android and desktop. Planned link: https://drser7an-prog.github.io/NICU-Dashboard/

## Update the website
The screens come from Apps Script (Deploy → New version) – this repo only changes when the loader itself changes.

## Install
- iPhone/iPad: open the link in Safari → Share → **Add to Home Screen**.
- Android: Chrome → ⋮ → **Install app** / **Add to Home screen**.
- Desktop (Chrome / Edge): the install icon in the address bar.

## Changing the Google Apps Script link (developer only)
1. Deploy the new Apps Script link and check it opens.
2. On the **old** link, sign in as developer → **Settings → Server link** → paste the new …/exec link → *Test & save link*.
3. Every website and app that opens the old link moves to the new one by itself.
4. Keep the old deployment running for at least 2 weeks.
New installs use the link built into `index.html` (`API_DEFAULT`); change it there too when convenient.
