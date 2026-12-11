---
name: piano-score-library
description: Keep a folder of piano sheet music (PDFs read on a tablet) in order. Download public-domain scores from IMSLP, name and file them by one rule, and tidy newly added scores. Use when the user asks to find or download a score, mentions IMSLP, wants etudes or technique books, or asks to sort or rename their sheet music. Only public-domain scores or scores the user has bought; never remove watermarks or fetch pirated copies.
---

# Piano score library

## Where the library is

Ask the user for the library folder the first time, unless the environment variable `SCORE_LIBRARY` is set. A cloud-synced folder (iCloud Drive, Dropbox, OneDrive) works well, because the scores are usually read in a tablet's file app.

## Layout

Keep a few top-level folders by kind of music, and keep PDFs flat inside them. Agree on the folders with the user; a typical set:

```
<library>/
├── Classical/
├── Jazz/
├── Pop and soundtracks/
├── Technique/        Hanon, Czerny, Brahms 51 Exercises and other exercises
└── Books and theory/ books, not scores
```

- Only PDFs that the tablet opens directly go into the library. No subfolders inside a category.
- Source files (`.mscz` and the like) and screenshots go elsewhere, never next to the scores.
- Append every move or rename to a log file outside the library, one line per change: `old path -> new path`. Move files; never delete them. The log makes every change reversible.

## Naming

```
Composer - Title [Opus] (Edition or source, arr. Arranger).pdf
```

- Composer and title as printed on the score (original language or its usual romanization).
- Songs whose score prints no composer: use the original performer. Do not guess a composer.
- Classical scores: the parentheses hold the edition (Peters, Schirmer, Paderewski, ...). Arrangements: the source and `arr. Arranger`. A piano part of an orchestral work gets `piano part`.
- Leave out what the score does not show. Open the first page before naming (`pdftoppm -f 1 -l 1 -r 40 file.pdf p` and look at the image).

## Downloading from IMSLP

Before downloading, tell the user the file name, source and size, unless they already asked you to download and file it.

1. **Find the work.** List a composer's work pages with `https://imslp.org/api.php?action=query&list=categorymembers&cmtitle=Category:<Last,_First>&cmlimit=500&format=json`. The opensearch endpoint often misses them.
2. **Pick an edition.** Fetch the work page and read each file's `#number - size, pages` and download count. Prefer complete editions with many downloads, scanned from established publishers (Peters, Schirmer, older Henle, Breitkopf).
3. **Get the file link with a real browser tool**, following the normal flow. Do not forge the `imslpdisclaimeraccepted` cookie with curl; that is getting around the site's bot check.
   - Open `https://imslp.org/wiki/Special:ImagefromIndex/<file number>`.
   - On the first disclaimer page, click "I understand". It does not come back in the same session.
   - Non-members wait through a 15-second countdown; wait about 18 seconds.
   - Read the link in the page: `[...document.querySelectorAll('a')].map(a=>a.href).filter(h=>/\.pdf/i.test(h))`.
4. **Download** to a scratch directory: `curl -L -A 'Mozilla/5.0' -e 'https://imslp.org/' -o <number>.pdf <link>`. Check with `file` and `pdfinfo` that it is a PDF with the page count IMSLP lists.
5. **File it.** Render the first page to confirm the edition, name it by the rule above, `mv -n` it into its category, log the move, and clean the scratch directory.

Stop at any CAPTCHA or human-verification page and hand it to the user. Do not try to get past it.

## What not to do

- Do not remove watermarks, turn paid preview pages into usable scores, or re-engrave a score from previews, even when asked. Point to where it can be bought instead.
- Copyrighted scores (jazz standards, pop, film, anime and game music, living arrangers) come only from official sources: Musicnotes, the arranger's own store, or printed collections. The user pays; once they have the file, file it by the rules above.
