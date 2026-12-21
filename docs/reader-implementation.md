# Reader implementation notes

## Build 8 — local-first Reader foundation

The Reader imports the user's Project Aon ZIP archive locally in the browser. Book text and illustrations are not committed to this repository or served through GitHub Pages.

This is intentional: the supplied Project Aon licence states that the Internet Editions and illustrations must not be redistributed. The user may view/download the editions for personal use. The app therefore extracts the selected book in the browser and stores its section data and referenced illustrations in IndexedDB on that device.

### Current scope

- Book 1, *Flight from the Dark*, imported from the Kai archive's `book1/` folder.
- Numbered sections rendered from the original HTML main-text content.
- Original `sectNNN.htm` choices converted to in-app section navigation.
- Referenced section illustrations embedded into the local IndexedDB record.
- Reading position, back/history, bookmarks and text search stored locally.
- Other book options remain disabled in the Reader until their import and validation paths are implemented.

### Book 1 source validation

The supplied Kai ZIP contains 350 numbered sections (1–350). An archive audit found 563 internal numbered-section links and no unresolved targets. All 66 unique image filenames referenced by numbered sections were present in the Book 1 folder.

### Technical notes

- ZIP central-directory parsing and DEFLATE extraction run client-side.
- Imported section HTML is parsed and sanitised before display; scriptable elements and event attributes are removed.
- Imported book data is stored in IndexedDB (`loneWolfReader.v1`); reading history and bookmarks use localStorage.
- The source ZIP is not transmitted to a server.
- The Reader currently supports Book 1 only. Non-section reference pages (such as the Random Number Table) are not yet rendered as integrated reference documents.
- Browsers must support the Web Streams `DecompressionStream('deflate-raw')` API for compressed ZIP entries.

### Next Reader milestones

1. Complete the Book 1 reference-page and navigation experience.
2. Test import and persistence on real iOS Safari and Android Chrome devices.
3. Generalise archive import for Books 2–20, validating each book's section count, link targets and referenced assets before enabling it.
4. Add robust import error reporting and optional local backup/restore of imported book data.
