# Picture books 9th part 2

An interactive English picture-book website for young readers: 19 RAZ Level H books, from
*Maria's Thanksgiving* to *What Lives in This Hole?* Tap a book, read along with large text,
and tap the picture or the speaker to hear each page. Every picture is a new, original
animated drawing.

The shelf shows **two books a day** (the rotation started on 15 December 2026). Every book
appears once before any comes back, and no book shows on two days in a row.
Add `?all` to the address to see every book.

## Folders

- `index.html`, `books/` — the website (each book: `cover.svg`, `pictures.js`, MP3s).
- `drawing-scripts/` — the Python scripts that draw the pictures (`make9b_*.py`), prepare the
  audio (`site-tools/audio9b.py`), build `index.html` (`site-tools/build_index9b.py`), check the
  clips (`check9b.py`) and test the site (`test9b.py`, `sim9b.py`).

## Publishing

The site is served by GitHub Pages from the repository root: Settings → Pages → Branch `main`,
folder `/ (root)`. The `.nojekyll` file makes Pages serve the files as they are.
