# Dominion Noble Standard Safety of Nigeria (DNSS) — Project Directory

## Folder guide

- `01_Main_Website/`
  - `index.html` — main DNSS website. Use this as the website home page.
- `02_School_Registration_Form/`
  - `schoolform.html` — standalone school security registration form.
- `03_Assets/Logo/`
  - `dnss-logo.jpg` — DNSS logo used by the standalone form.
- `04_Previous_Versions/`
  - Earlier website versions retained for backup and reference.
- `05_Source_Files/`
  - Original supplied website source text.

## Important upload notes

1. Upload the contents of `01_Main_Website` to the website's public web root if this is the main site.
2. Upload `schoolform.html` to the location where you want the standalone form to be accessible.
3. The standalone form already points to the shared logo at `../03_Assets/Logo/dnss-logo.jpg`.
   Preserve this folder relationship when uploading, or update the image path if you move either file.
4. The form currently prepares an email enquiry to `info@dnss.com.ng`; it does not save submissions to a database.
5. Do not upload the files in `04_Previous_Versions` over the active `index.html` unless you intentionally want to restore an older version.

## Current main files

- Main website: `01_Main_Website/index.html`
- Standalone school form: `02_School_Registration_Form/schoolform.html`
- Logo asset: `03_Assets/Logo/dnss-logo.jpg`
