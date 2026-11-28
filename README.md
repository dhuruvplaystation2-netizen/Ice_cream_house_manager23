# Ice Cream House Manager V19 — Fire HD 10 OAuth test build

Android owner/staff billing app with menu management, editable checkout, receipts, sales/expense reports, and Google Drive folder-based sync.

## V19 OAuth changes
- Replaces Google Play services authorization with AppAuth external-browser authorization using PKCE.
- Uses the existing Android OAuth client ID; no purchased domain or Web OAuth client is intended for this approach.
- Keeps the Drive API folder browser and existing file-based sync behavior.
- Adds refresh-token support so Drive access can renew after the short-lived access token expires.

## Required before build
Edit root `gradle.properties` and set `driveOAuthClientId` to the full existing Android OAuth client ID. Then follow `DRIVE_API_FOLDER_PICKER_SETUP.md` to enable Custom URI scheme in the Android OAuth client if that option is available.

## Status
Source ZIP prepared for GitHub Actions. It has not yet been built in this environment or tested on an Amazon Fire HD 10. Treat it as a test build, not a verified fix.


## Version 20.0 OAuth prompt fix

Fixed the AppAuth browser authorization startup error by setting Google OAuth `prompt=consent` with `AuthorizationRequest.Builder.setPrompt("consent")`, rather than passing it as an additional parameter. `access_type=offline` remains an additional parameter. App versionCode is 20. Rebuild with the existing Android OAuth client ID configured in `gradle.properties`; no client secret or credentials JSON is needed. This source patch addresses the reported startup exception but has not been built or tested on the Fire tablet in this environment.


Version 21 fix: thermal receipt subtotal, discount, and total labels now use ASCII `Rs.` instead of the unsupported Unicode Indian rupee symbol. Some ESC/POS printers render the UTF-8 rupee glyph as CJK-looking characters and corrupt adjacent digits. Item amounts and all bill calculations are unchanged. App versionCode is 21.


## V22 update (manual menu sync + delete fix)
- Menu item/category add, edit, rename, hide/show, image, and delete operations no longer mark Drive sync for automatic upload. Use the Google Drive page's **SYNC ALL SHOP DATA TO DRIVE** button when you want to upload menu changes.
- Fixed deleted default menu items reappearing: the default catalog is now inserted only when the database is first created, not every time the app opens.
- Item deletion now checks the SQLite delete result and reports whether the row was actually removed. Existing saved bill lines remain intact.
- Kept the checkout quantity controls (−, quantity, +, delete) from the supplied V21 source.
- Version code/name updated to 22 / 22.0-manual-menu-sync-delete-fix.
