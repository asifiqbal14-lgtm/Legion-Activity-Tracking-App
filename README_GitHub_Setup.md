# Legion Tracker B17 — GitHub Pages PWA package

This package includes the updated Legion Tracker app, existing game-style icons, PWA manifest, service worker, and setup instructions.

## What's updated in B17

- Added a Pilot Focus box immediately after the player filter.
- Added a category-grouped pilot dropdown in SSR, SR, R, N order, with alphabetical pilot names in each category.
- Pilot Focus shows each pilot's current Stars and Upgrade status, editable dropdowns, basic attributes, and passive skill highlighted in purple.
- Added a Hide/Show control for Pilot Badges, Pieces, and Training Guides inventory cards; the preference is remembered on that device.
- Added the supplied SSR unlock, evolution, and upgrade criteria. Unknown SSR 4-star and 9th/10th upgrade requirements remain explicitly marked as not provided and are not guessed.
- Added the supplied N Pilot evolution and upgrade criteria. N Pilot Awakening cost remains marked as not provided.
- Changed completed Done checklist buttons to a dark tone with white text; Not Done cross buttons are unchanged.
- Existing B11 shop tile, keyboard navigation, install support, themes, and app data model are retained.

## Upload the extracted files

**Upload the files inside this ZIP to the root of your existing GitHub repository. Do not upload the ZIP itself and do not create a nested folder.**

The repository root should contain:

```text
index.html
legion-manifest.json
legion-sw.js
legion-icon-192.png
legion-icon-512.png
legion-icon-maskable-512.png
legion-icon-180.png
favicon-32.png
.nojekyll
README_GitHub_Setup.md
```

1. Download and extract this ZIP.
2. Open the extracted folder.
3. Select all files inside it, including `.nojekyll`.
4. Upload them to the root of your existing GitHub repository.
5. Replace matching files when prompted and add new files.
6. Commit the changes to the branch used by GitHub Pages, normally `main`.
7. Wait for GitHub Pages deployment to complete.
8. Open the published HTTPS website once while connected to the internet, then close and reopen the installed app.

## Data safety

B17 retains the existing `legionTrackerV1` local-storage key and does not intentionally reset existing player or PMS records. Export a JSON backup before replacing the deployed app.

## PWA installation

Use the published HTTPS GitHub Pages URL in Chrome on Android. The in-app Install App button or Chrome menu can be used to install it. On iPhone, open the URL in Safari and use Share → Add to Home Screen.


## B17 Custom Pilot Creator

- Add future pilots without editing the HTML source.
- New pilots are stored in the tracker's saved data and included in JSON backups.
- New pilots automatically inherit the current shared evolution and upgrade criteria for their selected rarity.
- Manage shared SSR, SR, R, and N rarity templates once; changes apply to all pilots of that rarity, including pilots added later.
- Criteria fields accept comma-separated `resource=amount` entries. Supported keys: `badges`, `shards`, `gold`, `purple`, `blue`, `gBasic`, `gStd`, `gAdv`, `gExp`.
- Blank criteria stages remain unconfigured rather than being guessed.


## B17 PMS shard editor

- Pilot Focus now includes an editable Pilot Shards quantity directly under Stars and Upgrade.
- Collapsible alphabetical A–Z shard inventory across SSR, SR, R, N and all custom pilots.
- Both inputs update the same selected player's saved pilot shard quantity immediately and update evolution/upgrade readiness.
- PMS calculations refresh without rebuilding the actively edited field, preventing keyboard focus loss.
- Enter advances downward through visible pilot rows, wraps at the bottom, and can move through other PMS inputs.
- Existing player data, custom pilots, criteria, themes, and other app tabs are preserved.
- Take a JSON backup before replacing the app. Local browser data is not automatically cloud synced.


## B17 December 2026 calendar import

The December 2026 event dates from the uploaded calendar are merged into existing event records without duplicating matching entries. Artisan Project is excluded. Christmas Carnival is listed as a non-functional event until its mechanics are supplied.

Important: the current Tesseract OCR reads event names, not coloured-bar date geometry. The December 2026 ranges in this build were visually verified and preloaded. Future calendar images still require date confirmation in Advanced schedule controls.


## B17 Events tab redesign

- Replaces the calendar image OCR panel with a PDF schedule reader using PDF.js.
- Extracts event names and start/end dates from selectable-text PDFs and previews rows before import.
- Skips Artisan Project rows.
- Adds a dropdown for all built-in/listed event types with manual start/end date entry; repeated occurrences are supported.
- Keeps a separate custom-event form for event names not in the built-in list.
- Removes the calendar grid, saved-event-dates table, active-today panel, and next-event projections from the visible Events tab.
- The December 2026 dates are corrected from the user-provided PDF; four Artisan Project entries are excluded.
- PDF.js is loaded from cdnjs on demand; internet access is needed for the first PDF read.

- If the PDF does not print a year, set the Schedule year field before reading/importing it.


## B18 Cursor Navigation & Shop Resource Manager

- Adds one persistent cursor dock with both Move Down and Move Right controls.
- Enter/Next moves right across the current Players & Power row, then to the next player's row; in other data-entry views it moves down.
- Cursor movement uses one focus engine for the buttons and mobile keyboard and restores focus after event forecast refreshes.
- Adds Drills Shop and Fighter Recycling Shops to every existing install.
- Adds a master General Resource Item List automatically populated from all item names already present in shop price lists.
- Add a resource item once, then add it to any shop through the price-list dropdown and set that shop's Qty, Cost and Stock.
- Adds an Add New Shop option; each shop gets its own points entry for every player.
- Mech Spirit event forecast calculates buyable Mech Spirit Tickets across all shops for the selected player, including shop-by-shop quantities, shortage coverage and remaining shortage.
- Purchasing Mech Spirit Tickets automatically adds the purchased quantity to that player’s Mech Spirit event inventory. Purchases of Pilot Tickets, Titan Keys, Diamonds, Rhenites and Modified Chips also update their matching event inventory fields.
- Existing data, player records, shop points, item prices, purchases, themes and events are retained.

Before replacing repository files, export a JSON backup from the app.
