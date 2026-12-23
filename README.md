# Our money

## 1. Google Sheet
1. Upload `google-sheet-template.xlsx` to Google Drive, open it, then **File > Save as Google Sheets**. Use the new Google Sheet.
2. **File > Settings**: set your time zone.
3. Edit the sample accounts and their opening balances.

## 2. Backend
1. In the Sheet: **Extensions > Apps Script**. Replace the contents of `Code.gs` with this `Code.gs`.
2. **Project Settings > Script properties**: add `PASSCODE` with a long passphrase.
3. **Deploy > New deployment > Web app**. Execute as **Me**, access **Anyone**. Authorise, then copy the `/exec` URL.

After editing the code later: **Deploy > Manage deployments > Edit > New version** (keeps the same URL).

## 3. GitHub Pages
1. Create a repository and upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`.
2. **Settings > Pages > Deploy from a branch > main / root**.

## 4. Each phone or computer
Open the Pages link, paste the `/exec` URL and passcode, tap your name. Use **Add to Home Screen** to install it.

## Notes
- Anyone with both the URL and passcode can read and edit the data. Never put either in the repository.
- The Jon / Meiyee buttons label entries; they are not separate logins.
- Adding entries needs an internet connection.
- Don't rename tabs or column headers. Renaming an account or category does not update old transactions.
- The Balances tab covers the first 30 accounts.
