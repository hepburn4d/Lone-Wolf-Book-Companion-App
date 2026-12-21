# Reader implementation notes

## Build 9 — 20-book local library database

The Reader now imports one personal-use Lone Wolf library database file (`.lwdb`) containing Books 1–20. The package is selected locally, parsed in the browser, and each book is stored in the browser's IndexedDB database (`loneWolfReader.v1`). Book text and illustrations are not committed to this repository or served through GitHub Pages.

This is intentional: the supplied Project Aon licences state that the Internet Editions and illustrations must not be redistributed. The package is for the user's own personal use only and must not be shared or uploaded to a public repository or hosting service. Each book's original `license.htm` is retained inside the package.

### Database package

- File: `lone-wolf-books-01-20.lwdb`
- Format: ZIP container with a `manifest.json` catalogue and the original per-book source folders.
- Books: 1–20 across Kai, Magnakai and Grand Master.
- Contains the original numbered-section HTML, per-book images, supporting HTML/reference files and each book's Project Aon licence.
- SHA-256: `c74271587b26425c487ad2bfccc7a273df50f4c58800ba565de49ce645c822f7`
- The database file is a separate personal-use artifact; it is not stored in this public repository.

### Reader capabilities

- Import all 20 books in one operation.
- Store each imported book locally in IndexedDB.
- Switch between imported books and open numbered sections.
- Preserve section links as in-app navigation, including links within each book.
- Keep reading position, history and bookmarks book-aware.
- Search the currently selected book.
- Continue using the original source ZIPs is no longer necessary once the database is imported on a device.

### Source validation

All 20 books were audited from the supplied three source archives:

| Book | Title | Sections | Section links | Referenced images |
|---:|---|---:|---:|---:|
| 1 | Flight from the Dark | 350 | 563 | 66 |
| 2 | Fire on the Water | 350 | 582 | 62 |
| 3 | The Caverns of Kalte | 350 | 605 | 62 |
| 4 | The Chasm of Doom | 350 | 576 | 62 |
| 5 | Shadow on the Sand | 400 | 688 | 46 |
| 6 | The Kingdoms of Terror | 350 | 590 | 46 |
| 7 | Castle Death | 350 | 642 | 40 |
| 8 | The Jungle of Horrors | 350 | 573 | 43 |
| 9 | The Cauldron of Fear | 350 | 566 | 44 |
| 10 | The Dungeons of Torgar | 350 | 535 | 43 |
| 11 | The Prisoners of Time | 350 | 533 | 44 |
| 12 | The Masters of Darkness | 350 | 516 | 44 |
| 13 | The Plague Lords of Ruel | 350 | 530 | 45 |
| 14 | The Captives of Kaag | 350 | 538 | 47 |
| 15 | The Darke Crusade | 350 | 498 | 46 |
| 16 | The Legacy of Vashna | 350 | 526 | 46 |
| 17 | The Deathlord of Ixia | 350 | 554 | 45 |
| 18 | Dawn of the Dragons | 350 | 496 | 44 |
| 19 | Wolf's Bane | 350 | 532 | 46 |
| 20 | The Curse of Naar | 350 | 568 | 44 |

- Total numbered sections: 7,000.
- Total internal numbered-section links audited: 11,677.
- Missing numbered sections: 0 across all books.
- Unresolved numbered-section links: 0 across all books.
- Referenced section images missing from source archives: 0.
- Database ZIP integrity test: passed.
- Every manifest section count was checked against the packaged section files.

### Technical notes and limitations

- ZIP parsing and DEFLATE extraction run client-side using the browser's `DecompressionStream('deflate-raw')` support.
- Imported section HTML is parsed and sanitised before display; scriptable elements and event attributes are removed.
- The Reader currently resolves numbered-section links within each book. Non-section reference links (such as random number tables and rules pages) are not yet integrated into in-app navigation, although the supporting source pages are retained in the package.
- The import is a one-time operation per device/browser. Browser site-data deletion may remove the imported library.
- Real-device iOS Safari and Android Chrome testing is still required, particularly for the 45 MB import and IndexedDB storage quota.

### Next Reader milestones

1. Test the 20-book import on iOS Safari and Android Chrome.
2. Integrate reference pages and cross-reference navigation.
3. Add local backup/restore for the imported library and reading data.
4. Continue improving reader typography, accessibility and navigation.
