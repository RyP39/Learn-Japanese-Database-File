# Learn Japanese — Database & Release Files

<img src="icon.svg" width="96" alt="Learn Japanese logo: an open book with a purple あ">

Public repository for auto updates of the Learn Japanese app (Windows
portable ZIP and Android APK): release files and the vocabulary
database, without login. The program code and APK signing key stay in
the private repository.

## Install / update

Each release contains exactly four versioned assets:

- `Learn-Japanese-Windows-v<version>.zip` — full Windows portable
  folder `Learn Japanese` (small `Learn Japanese.exe` + separate
  `app/` program files; extract and run, no installer). Always
  the newest version.
- `Learn-Japanese-Update-v<version>.zip` — update package for an
  already installed copy, without the vocabulary database.
  Updating from an older `BelajarJepang` folder/EXE renames the
  folder and EXE to `Learn Japanese` automatically after you
  click Restart; progress in `data/` moves with the folder
  unchanged. Updating from v0.11.3 renames the old Indonesian
  file names to English (`logic.js`, `material-data.js`,
  `course-data.js`, `data/vocabulary.json`, `data/strokes.json`,
  `data/progress.json`) automatically; progress and the
  vocabulary database on disk are migrated, never overwritten.
- `Learn-Japanese-Android-v<version>.apk` — Android app.
- `vocabulary-v<database-version>.json` — database file (vocabulary, grammar, listening, reading),
  20,000 words, 422 grammar patterns, 50 listening dialogues,
  50 reading texts. Content updates after this need the
  database file only, no program update or EXE restart.

In the app, Settings → **Check for Updates** downloads only after you
approve; downloads are verified by size + SHA-256 before use.
On Windows, progress and the app log stay inside the program folder,
in the `data/` subfolder next to the EXE (`data/progress.json` and
`data/log.txt`), so updates never overwrite them.
Every fix release goes up exactly one step; new features bump the
minor number. Every update must pass a bug check before release:
sweep navigation/sidebar, Lesson, Practice, Notebook,
Settings/update/log, voice, Writing, saved state, PC/phone CSS,
the Windows launcher, Android, and the build workflow; add a
fixture per finding, fix blockers in the same version, and record
any backlog by name.

## Private use

This repository and its releases are for the repository owner's
private use. That note does not change the licences below.

## AI Disclosure

This app was built with the help of AI. The program code, vocabulary
database preparation, and release files in this repository were created
with AI assistance, so please review the app and its data with that in mind.

## License

Program: MIT — see `LICENSE`.
Database: JMdict/KANJIDIC by EDRDG, CC BY-SA 4.0 — see `LICENSE-DATA.md`.
Stroke order: KanjiVG by Ulrich Apel, CC BY-SA 3.0.

