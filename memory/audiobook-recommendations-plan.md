# Plan: audiobook recommendations on prompt cards

> Status: saved for later. Not started.

## Context
Jane wants each prompt/location card to show books from her own Libro.fm audiobook library that fit the prompt, so she can add one with a click instead of only seeing the prompt text. Decisions so far: books are matched once by Claude (not keyword matching), and the data is for Jane only (the repo and GitHub Pages site are public, so her list must never be committed).

## What Libro.fm gives us (verified)
Per Libro.fm's support article, purchases can be exported from https://libro.fm/user/library (or directly https://libro.fm/user/library/export.csv) while logged in. The CSV contains: audiobook name, author(s), narrator(s), publication date, purchase date. It does NOT contain a synopsis, genre, ISBN or cover. Wishlist/gift handling is not documented. Source: https://support.libro.fm/support/solutions/articles/48001267215-can-i-export-a-list-of-my-libro-fm-audiobook-purchases-

So synopses must come from a separate lookup by title + author.

## What Jane needs to do
1. Log in to Libro.fm and download the purchase export from https://libro.fm/user/library/export.csv.
2. Save it in the project folder as `my-library/libro-export.csv` (this folder will be git-ignored).
3. Tell me if wishlist or gifted books matter (the export may not include them).
4. After the first run, re-export and ask me to re-match whenever she buys more books.

## Build steps
1. **Privacy first:** add `.gitignore` entries for `my-library/` (export, synopses, matches). Nothing personal gets committed or deployed.
2. **Synopsis lookup script** (`tools/fetch-synopses.mjs`, Node, no dependencies, runs locally): read `my-library/libro-export.csv`, look up each title+author in the Google Books API (fallback: Open Library), write `my-library/library.json` with title, author, narrator, synopsis, genres, cover URL where found. Books with no synopsis are flagged so they can be matched on title/author alone. Only title/author strings are sent to those public APIs.
3. **Matching (Claude, in a session):** read `my-library/library.json` and the prompts in `data.js` (all Core/Honors prompts, the Night School prompts, Club/Event prompts, Study Session prompts), and write `my-library/matches.json`: for each prompt id, a ranked list of up to ~3 books with a one-line reason. Rules: only genuine fits; skip books she has already logged (matching titles in her progress); one book may fit several prompts (the app already enforces one-book-per-requirement when she logs it).
4. **App change in `index.html`:** on load, try `fetch('my-library/matches.json')`. If missing (public site, friends), nothing changes. In `fillModal()` add a "From your library" block beneath the prompt (near `massigned`, line ~262/704), listing matches with a "Use this book" button that mirrors the existing `useAssigned` handler (sets `e.title`, `e.author`, and the cover if known, then `save()` + `fillModal()`). Look up matches by the prompt's source id; `promptOf()` (line ~449) already swaps in Night School prompts, so key lookups by whichever prompt is shown.
5. **Docs:** add a "Library recommendations" section to `PRD.md` (data flow, privacy rule, how to refresh) and a changelog line.

## Files
- Modified: `index.html` (load matches, modal block, small CSS), `memory/PRD.md`, new `.gitignore`.
- New: `tools/fetch-synopses.mjs`. Git-ignored data: `my-library/*`.
- Reuse: `useAssigned` pattern in `fillModal()`, `entry()`/`save()`, `promptOf()`.

## Verification
- Run the script on a small sample CSV; confirm `library.json` has synopses and failures are listed.
- Spot-check 10 matches by reading blurb vs prompt.
- Run the app locally (`npm run dev`): open a prompt, see recommendations, click "Use this book" and confirm title/author fill in and persist after reload.
- Delete `my-library/` and confirm the app loads normally with no errors (what friends see on GitHub Pages).
- `git status` shows no files under `my-library/`.

## Risks / open items
- Google Books blurbs can be missing or wrong for audiobooks; Libro.fm's own book pages have better blurbs but scraping them is not planned.
- Matching quality depends on blurb quality; I will list low-confidence picks separately for Jane to veto.
- The Libro.fm export column names are unknown until we see the file; the script will read the header row rather than assume.
