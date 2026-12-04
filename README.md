# EM Events — Cash Bill Maker

Interactive A4 Cash Bill Maker for **EM Events Management** featuring a black, white, and gold theme, login session protection, automatic bill history storage (**View Old Bills** with **View**, **Edit**, and **Delete**), A4 Print / Save as PDF, and PNG export.

## Features

- **Login Session:** Protected sign-in screen (`User ID` / `Password`) with persistent session and **Logout** control.
- **Exact A4 Cash Bill Layout:**
  - Black & gold contoured header and footer with subtle flowing wave patterns and **EM Events** logo.
  - `CASH BILL` banner, `To:`, `Invoice No.:`, `Date:` (`DD / MM / YYYY`).
  - 3-column billing table (`S.No`, `Particulars`, `Amount (₹)`) with 15 numbered rows by default, add/remove row controls, and live `TOTAL` calculation (`en-IN`).
  - `Notes:` box, `Thank You` ornament, and `For EM Events / Proprietor` signature area.
- **View Old Bills:**
  - Automatically stores generated bills (`Print / PDF`, `Save PNG`, `Share`) or manually saved bills (`Save Bill`) in browser storage.
  - Search by customer name, invoice number, date, or item description.
  - **View** (A4 preview + quick Print/Export), **Edit** (load back into the editor and update), and **Delete**.
- **Android App:** Downloadable APK available in `downloads/EM-Events-Bill-Maker.apk`.

## Publish as a Live Link via GitHub Pages

1. Create a new repository on GitHub (for example, `em-events-bill-maker`).
2. Push this folder to GitHub:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial commit: EM Events Cash Bill Maker"
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**:
   - Under **Build and deployment → Source**, choose **GitHub Actions** (uses `.github/workflows/pages.yml`) or **Deploy from a branch** (`main` / `(root)`).
4. Once deployed, your shareable live link will be available at:
   `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`
