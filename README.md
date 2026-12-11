# piano-score-library

An agent skill (Claude Code and other [skills](https://skills.sh)-compatible agents) for keeping a folder of piano sheet music tidy: one naming rule, a few flat category folders, a reversible move log, and a careful IMSLP download flow.

The agent finds a work through the IMSLP API, picks an edition by completeness, publisher and download count, gets the PDF link through a real browser (accepting the disclaimer and waiting out the countdown the normal way), checks the PDF against IMSLP's page count, and files it under a name like:

```
Composer - Title [Opus] (Edition or source, arr. Arranger).pdf
```

It only handles public-domain scores and scores the user has bought. It stops at any CAPTCHA and never removes watermarks.

## Install

```bash
npx skills add enkerewpo/piano-score-library -g
```

Or copy `skills/piano-score-library/` into `~/.claude/skills/`.

## Use

Set `SCORE_LIBRARY` to your score folder, or tell the agent where it is the first time. Then ask, for example, "download Czerny Op. 299 from IMSLP" or "sort the new scores in my library".

Requirements: `curl`, `poppler` (`pdfinfo`, `pdftoppm`), and a browser tool the agent can drive for the IMSLP download page.

## License

MIT
