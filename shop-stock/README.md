# Shop stock

The shop's stock and buying-price app. It runs on phones like an app, and all data stays in your private Google Sheet.

## 1. Update the script in your Google Sheet
1. Open the Google Sheet → **Extensions → Apps Script**.
2. Open **Code.gs**, select everything, delete it, and paste in the new **Code.gs**. Press **Save**.
3. You can delete the **Index** file on the left. The app now lives here on GitHub.
4. At the top, pick **setup** in the function menu and press **Run**. This adds a **Mobile** column to the Staff tab and creates a **Drafts** tab.
5. In the **Staff** tab, type each person's 10-digit mobile number. Staff sign in with mobile number + PIN.
6. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Copy the **Web app** link (it ends in `/exec`).
   (No deployment yet? **Deploy → New deployment → ⚙ Web app → Execute as: Me → Who has access: Anyone → Deploy.**)

## 2. Put the app on GitHub
1. On github.com: **+ → New repository** → name it `shop-stock` → **Public** → **Create repository**.
2. Click **uploading an existing file**, drag in every file from this folder, then **Commit changes**.
3. **config.js** already has your web app link in it. If you ever make a new deployment with a different link, edit config.js and paste it between the quotes.
4. **Settings → Pages** → Source: **Deploy from a branch** → Branch **main**, folder **/ (root)** → **Save**.
   After 1–2 minutes your app is at `https://YOUR-GITHUB-NAME.github.io/shop-stock/`.

The code is public, but your data is not: it stays in your Google Sheet and needs a mobile number and PIN.

## 3. Put it on each phone
- **Android:** open the link in Chrome → tap **Install app** on Home (or ⋮ → **Add to Home screen**). After that, "Hey Google, open Shop stock" works, and pressing and holding the icon shows **Speak an entry**.
- **iPhone:** open the link in Safari → **Share → Add to Home Screen**.
- First time: sign in with mobile number + PIN, then turn on fingerprint / Face ID.

## Changing things later
- **Script:** paste the new Code.gs → **Deploy → Manage deployments → Edit → New version**. The link stays the same.
- **App:** upload the changed files to GitHub with the same names. Phones get them the next time the app opens.
