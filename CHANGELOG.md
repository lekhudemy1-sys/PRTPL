# Changelog

## [3.0.3] — 2026-12-19

### Changed
- **Activity console** (`sys-health-7c1e.html`): one card per account. Devices of the same account are listed inside it, and the user filter and events match the account regardless of case or extra spaces. CSV export gains an `account` column.
- **Activity tracker** (`activity-tracker.js`): the account name is normalised (trimmed, lower case) when it is recorded, so one person gets one actor key.
- **Data assistant mapping** (`ai-chat.js`) now follows *PRTPL Portal: Sheets, Projects and Tables*: project labels (jz, pc, lf, nl = gc prtpl_amm), `pjpb_mis_columns`, `amm_box_rates`, and the activity tables are mapped to their folders.
- **Backup** (`need backup`): each table is paged in primary-key order (previously `id` only, so tables without `id` could repeat or drop rows). A table whose server count is missing is flagged in `manifest.csv` instead of passing as `ok`.
- Service worker cache bumped to `prtpl-v2.8`.

## [3.0.2] — 2026-12-19

### Changed
- **Pending sheet** rebuilt: AMM cards (Gujarat, HZL, NALCO/NLOD, PJPB, BALCO) now have Month / Start date / End date filters. Gujarat and HZL show total rakes with pending quality and coal bill (Gujarat) or recv wt (HZL) counts, plus an Open AMM button. NALCO shows total rakes and pending recv. PJPB and BALCO show total rakes and last Excel upload time.
- Added KSK group (Dispatch multi upload, D.O. details single upload), Daily Rake card (today's total rakes, updated date), Coal India card (SECL last rake date and upload) and ODR upload dates for HZL and NALCO.
- The old per-card "Last rake · Recv / Rake 2" expander was removed.
- Data assistant backup (`need backup`): the new Pending-page tables are now filed in their own folders (HZL RCR, BALCO, PJPB, Jhabua RCR, KSK RCR billing). Tables with no mapping still go to `other`.

## [3.0.1] — 2026-11-04

### Added
- Data assistant: type **need backup** to download every table of the three databases (jz, pc, lf) as one zip. The zip has a folder per area (coal india, odr hzl, odr nalco, amm hzl, amm gujarat, amm pjpb, amm daily loading, ksk, other), one CSV per table, a `manifest.csv` with row counts checked against the server, and a `README.txt`.

### Changed
- Service worker cache bumped to `prtpl-v2.4` so the new assistant code reaches browsers.

## [3.0.0] — 2026-10-27

### Added
- Proper asset pipeline: `assets/css/prtpl.css`, `assets/js/prtpl.js`, `assets/img/`
- Completely rewritten Service Worker (`prtpl-v3.0`) with cache-first assets + network-first HTML
- Enhanced web app manifest with more shortcuts and better metadata
- This changelog

### Changed
- **Breaking (internal)**: All pages that previously inlined ~1100 lines of shared CSS+JS now load external files
- Page sizes reduced dramatically (e.g. `index.html` 1522 → ~400 lines)
- Loader timings made snappier
- Session stale refresh window tightened to 8 minutes
- Version bumped across the board to 3.0

### Fixed
- Maintenance burden of copy-pasting the entire shared layer into every HTML file
- Icon and image paths updated for new structure
- Service worker now correctly prioritizes own static assets for instant loads

### Security
- Re-emphasized that data-entry password checks must be moved to Supabase RPCs

---

## [2.x] — previous

Original monolithic single-file architecture with inlined shared layer.
