# Learn Japanese — Database & Release Files

Public repository for auto updates of the Learn Japanese app (Windows
portable ZIP and Android APK): release files and the vocabulary
database, without login.
The program code and APK signing key stay in the private repository.

- `update.json` — program + database version manifest + SHA-256 of each
  file, read by the app when checking for updates. It lives in this
  repository root, not as a release asset.
- Each release contains exactly four versioned assets:
  - `Learn-Japanese-Windows-v<version>.zip` — full Windows portable
    folder (small `BelajarJepang.exe` + separate `app/` program files;
    extract and run, no installer). Always the newest version.
  - `Learn-Japanese-Update-v<version>.zip` — update package for an
    already installed copy, without the vocabulary database.
  - `Learn-Japanese-Android-v<version>.apk` — Android app.
  - `kosakata-v<database-version>.json` — vocabulary database,
    13,770 words.

On Windows, progress and the app log stay inside the program folder,
in the `data/` subfolder next to the EXE (`data/kemajuan.json` and
`data/log.txt`), so updates never overwrite them and the whole folder
stays portable.

## Private use

This repository and its releases are for the repository owner's
private use. That note does not change the licences below: the
program stays MIT and the database keeps its CC BY-SA licence and
attribution.

## AI Disclosure

This app was built with the help of AI. The program code, vocabulary
database preparation, and release files in this repository were created
with AI assistance, so please review the app and its data with that in mind.

## Licenses
Program: MIT — see `LICENSE`.
Database: JMdict/KANJIDIC by EDRDG, CC BY-SA 4.0 — see `LICENSE-DATA.md`.
Stroke order: KanjiVG by Ulrich Apel, CC BY-SA 3.0.
