# Changelog — Mes Livres

All notable changes to this app are listed here, newest first.
Format based on [Keep a Changelog](https://keepachangelog.com/). Versions follow [Semantic Versioning](https://semver.org/).
The service worker cache name (`sw.js`) is bumped with every release so installed apps pick up the update.

## [1.14.2] — 2026-12-28 — cache `bdlib-v27`
### Changed
- Specification: deployment section rewritten with the GitHub repository (`cdumont69/ma-bibliotheque`, branch `main`), the app address on GitHub Pages, one-time Pages setup, the publishing steps (upload, delete obsolete files, follow the Actions tab, check the version) and the rules for the public repository.
- Specification: link to the Google Cloud console page for monitoring the Books API quotas of the project.

## [1.14.1] — 2026-12-28 — cache `bdlib-v26`
### Removed
- "Outils" button at the top of the home screen; the tools page is opened from the "Outils et réglages" link at the bottom.

## [1.14.0] — 2026-12-28 — cache `bdlib-v25`
### Added
- "Outils et réglages" page (`#outils`), opened from an "Outils" button on the home screen or the link at the bottom. It gathers: library (linked file and status, open another library, create a new one, export a copy, load a copy), online update (start, progress, stop, last result, changed series, retry covers not found), Google Books API key, and documentation (specification, changelog, version).
- `CHANGELOG.md` cached for offline reading.
### Changed
- The bottom of the home screen now only shows the link to the tools page, an indicator when an online update is running, and the version.

## [1.13.2] — 2026-12-28 — cache `bdlib-v24`
### Fixed
- Online update of the number of volumes could set a total lower than the volumes already in the series (e.g. Sky Doll: 1 found online while volumes 1 to 3 are recorded, with no total set). The new total is now the maximum of the current total, the number found online and the highest volume number recorded. Series already set too low are corrected on the next update.

## [1.13.1] — 2026-12-28 — cache `bdlib-v23`
### Changed
- Search by title now runs one search per author of the item (one at a time, up to 4, duplicate last names skipped) with the author's last name added to the query (Open Library `author=`, Google Books `inauthor:`), then a last search without author. It stops at the first result with a cover.
- Open Library title search returns up to 50 results instead of 20.

## [1.13.0] — 2026-12-28 — cache `bdlib-v22`
### Added
- Search by series, title, volume number and authors when the ISBN gives nothing (the ISBN known by a source can differ from the one printed on the book) or when there is no ISBN: Open Library `search.json`, then Google Books. A result is kept only if its title contains the series or the item title, has the right volume number, is not a box set or complete edition, and shares at least one author's last name.
- Used by the online update (covers), by the "Chercher" cover button of the edit form, and by a new "Chercher par titre et auteur" button in both add forms.
- "Réessayer les couvertures introuvables" button: searches again every item marked without cover, including those searched before this version.
### Changed
- Items without an ISBN are now included in the cover search (by title and author).
- Authors are only used to check results, not to build the queries, because their order and the presence of translators vary between sources.

## [1.12.2] — 2026-12-28 — cache `bdlib-v21`
### Changed
- `cle-google-books.html` replaced by `specification.html`: functional and technical specification of the app (concepts and rules, screens, add/edit flows, ISBN scanning, online services, saving and sync, offline behaviour, architecture, service worker caches, API endpoints, full file format, browser storage, browser support, release process, security, known limitations), with the Google Books API key procedure as an appendix. Available offline.
### Added
- "Spécification" link at the bottom of the home screen; "Comment obtenir une clé ?" now opens the appendix.

## [1.12.1] — 2026-12-28 — cache `bdlib-v20`
### Added
- `cle-google-books.html`: step-by-step guide (in French) to create a Google Cloud project, enable the Books API, create and restrict an API key, add it to the app, check the quota and troubleshoot errors. Available offline.
- "Comment obtenir une clé ?" link next to the API key setting.

## [1.12.0] — 2026-12-28 — cache `bdlib-v19`
### Added
- Optional Google Books API key, set at the bottom of the home screen ("Ajouter une clé"). Requests then use your Google Cloud project's own daily quota instead of the shared keyless quota. The key is stored only in this device's browser storage: it is never written to the library file nor to the published code, and must be entered on each device.
- The key field rejects OAuth client IDs and client secrets, which must never be put in the app.
- Clearer messages when Google Books refuses a request with a key (key restrictions, invalid key, project quota reached).

## [1.11.0] — 2026-12-28 — cache `bdlib-v18`
### Added
- Number of volumes updated from the Internet: for each series (standalone books excluded), the app searches French editions on Open Library, then Google Books, keeps the highest volume number whose title starts with the series name, and sets the series total to the maximum of that number and the current total.
- Safeguards against wrong numbers: editions such as box sets, complete editions, specials, films, artbooks, guides or novels are ignored, as well as numbers far above what is known for the series.
- Manual lock: lowering by hand a total that was set automatically locks the series; the online update then leaves it alone. A "Réautoriser" link on the series page removes the lock.
- List of the series whose total was changed, shown after the update.
- `totalAuto` and `totalLock` series fields (always written explicitly), documented in the file description.
### Changed
- "Chercher les couvertures" becomes "Mettre à jour depuis Internet": missing covers first, then the number of volumes of every series. The button stays available even when all covers have been searched.

## [1.10.1] — 2026-12-28 — cache `bdlib-v17`
### Changed
- ISBN lookup now queries Open Library first. Google Books is only queried when the title, the authors or the cover are still missing, to save its daily quota. As a result, the price (only provided by Google Books) is filled less often.
- When an Open Library edition has no authors, they are taken from the work it belongs to.

## [1.10.0] — 2026-12-28 — cache `bdlib-v16`
### Changed
- Add forms ("Ajouter à la main" on the home screen and "Ajouter un tome" on series pages) now start with the ISBN field, with "Scanner" and "Rechercher" buttons. A valid ISBN, scanned or typed, triggers the lookup immediately.
- The lookup queries Google Books first, then completes the missing fields with Open Library (including author names and series). It fills title, authors, series and volume number, publisher, publication date, price (when given in euros) and cover. Only empty or automatically filled fields are replaced, never what was typed by hand.
- The series and volume are recognised from the source's series data or from the title; the series name and volume number are removed from the item title.
- "Scanner un ISBN" opens the same form, already filled.
- An ISBN already in the library is reported right away, with a link to it.
- The cover found during the lookup is saved with the item.
### Fixed
- Publication dates in other formats ("Oct 05, 2021", "05/10/2021") are converted; incomplete dates (year only) are left empty.

## [1.9.1] — 2026-12-28 — cache `bdlib-v15`
### Fixed
- Cover search stopping for good after about 780 books: when a service refused to answer (e.g. Google Books quota, code 429), each item counted as an error and the search stopped after 5. Those items are now skipped and left for a later search, and the search goes on through the whole list.
- Google Books is no longer queried after it refuses with code 429 or 403, until the app is reloaded.
### Added
- The result of the last cover search stays visible at the bottom of the home screen, with the reason why some items must be retried (service and error code).

## [1.9.0] — 2026-12-28 — cache `bdlib-v14`
### Added
- Book covers from Open Library (by ISBN), with Google Books as a fallback. Covers are shown in the series list (first volume with a cover), on series pages, and next to each item on series and author pages; the generated tile is kept when there is no cover.
- "Chercher les couvertures" button at the bottom of the home screen: searches every item with an ISBN not searched yet, about one per second (Open Library rate limit), with progress and a stop button. Results are saved every 10 items.
- Automatic cover search for items added with an ISBN.
- Cover URL field in the edit form, with a "Chercher" button; it can be filled by hand or emptied.
- `albums[].c` field in the file description.
- Covers cached by the service worker once displayed, so they also show offline.

## [1.8.0] — 2026-12-28 — cache `bdlib-v13`
### Added
- `description` block at the top of every library file, documenting each field of the format. Written when a library is created and added to existing files when they are opened (kept up to date on every save).
### Changed
- Ownership (`o`) is made explicit when a file is opened: items without the field are set to `true` (owned) and the file is rewritten.
### Removed
- Progress bars under series in the series list.

## [1.7.1] — 2026-12-28 — cache `bdlib-v12`
### Added
- `CHANGELOG.md` (this file), with the full history of the project.
- App version shown at the bottom of the home screen, to check which release is installed.

## [1.7.0] — 2026-12-28 — cache `bdlib-v11`
### Added
- "À lire" (to read) filter chip next to the category chips. It combines with a category; "À lire" and "Lu" are mutually exclusive; "Tout" resets every filter.
### Removed
- "À lire" entry in the sort menu (replaced by the filter chip).

## [1.6.3] — 2026-12-28 — cache `bdlib-v10`
### Changed
- Ownership is always written explicitly (`o: true` / `o: false`) when an item is added or the "Détenu" box is toggled. No more implicit default.

## [1.6.2] — 2026-12-28 — cache `bdlib-v9`
### Changed
- "À lire" now counts every unread item, owned or not (borrowed, to buy…).

## [1.6.1] — 2026-12-28 — cache `bdlib-v8`
### Changed
- Every item counts in "X sur Y tomes", progress bars, totals and the "Plus de tomes" sort, owned or not. "Détenu" only changes how the item is displayed.

## [1.6.0] — 2026-12-28 — cache `bdlib-v7`
### Added
- "Détenu" (owned) checkbox for each item, next to "Lu", also in the add forms (checked by default). Non-owned items are greyed out in the list and outlined in the volume strip.
- "Tout marquer lu" / "Tout marquer non lu" button on each series page.
- "À lire" sort option and "à lire" total in the header counters.
### Fixed
- Edit form overflowing the screen on phones: fields now stack full-width on narrow screens.

## [1.5.0] — 2026-12-27 — cache `bdlib-v6`
### Added
- Edit a volume or book: number, title, authors, ISBN, date, price, series and category. Tapping an owned number in the volume strip opens its edit form.
- Moving an item to another (existing or new) series; an emptied series is deleted automatically.
- Read volumes shown in green in the volume strip.
### Fixed
- Cover initials ignore punctuation ("Darkness (USA)" showed "D(").

## [1.4.0] — 2026-12-27 — cache `bdlib-v5`
### Added
- "Lu" (read) filter chip, combinable with a category.
- "lus" total in the header counters.
### Changed
- App renamed "Mes Livres" (title, home screen name, default file `mes-livres.json`).
### Removed
- "Nouvelle série" button: series are created automatically when an item is added.

## [1.3.0] — 2026-12-27 — cache `bdlib-v4`
### Changed
- New "bookshelf" logo (rounded, maskable and Apple touch icons, plus `icon.svg` favicon).

## [1.2.0] — 2026-12-27 — cache `bdlib-v3`
### Added
- Welcome screen: create a new empty library (new `.json` file) or open an existing one.
- Home footer links: "Ouvrir une autre bibliothèque" and "Créer une nouvelle bibliothèque", with a confirmation when unsaved changes would be lost.
### Removed
- Bubble CSV import.

## [1.1.0] — 2026-12-27 — cache `bdlib-v2`
### Added
- "Livres" category and filter.
- "Par auteur" (by author) view, with author pages grouping items by series.
- "Ajouter à la main" form; the series field is optional (a standalone book becomes a one-shot).
### Fixed
- The word "null" displayed on series pages when a field was empty.

## [1.0.0] — 2026-12-27 — cache `bdlib-v1`
### Added
- Installable PWA (manifest, service worker, icons) hosted on GitHub Pages; works offline.
- ISBN scanner: camera barcode detection, "ISBN …" text recognition (OCR), manual entry. ISBN-10 converted to ISBN-13, checksum validated.
- Online lookup of book details (Google Books, then Open Library).
- "Already in your library" check after a scan.
- Share-to-Drive export on mobile.
### Changed
- Library data no longer embedded in the page: it lives in a `.json` file in Google Drive.

## [0.2.0] — 2026-12-27
### Added
- Offline single-file HTML version, run from Google Drive for desktop.
- Saving to a `.json` file (automatic in Chrome/Edge, manual export elsewhere), local browser copy, conflict prompt between file and browser versions.

## [0.1.0] — 2026-12-27
### Added
- First version as a claude.ai artifact: series list from the Bubble export, search, category filters, sorts, series pages with volume strip, add/remove volumes and series, read status.
