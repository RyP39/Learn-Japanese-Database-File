# Learn Japanese — Database & Release Files

Public repository for auto updates of the Learn Japanese app (Windows
portable ZIP and Android APK): release files and the vocabulary
database, without login.
The program code and APK signing key stay in the private repository.

- `update.json` — program + database version manifest + SHA-256 of each file,
  read by the app when checking for updates.
- `kosakata.json` — vocabulary database, 13,770 words (version in the manifest).
- Releases `v*` contain `BelajarJepang-Windows-Portable.zip` (small
  `BelajarJepang.exe` + separate `www/` app files; extract and run,
  no installer), `BelajarJepang.apk`, `kosakata.json`,
  `SHA256SUMS.txt`, and per-file update assets (`www__*`).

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


## v0.3.4

Security fixes: Android app data excluded from Android backup
(`allowBackup=false`), update repository locked in the app (cannot be
changed in Settings), program and database downloads verified with
SHA-256 before use. Database v1.2.0 with 13,770 words.

## v0.3.3

English interface (Home, Course, Vocab, Quiz, More, Kana, Kanji, Grammar, Progress, Settings), theme follows the system by default with manual Light/Dark, database v1.2.0 with 13,770 words (staged JMdict expansion +3,000).
