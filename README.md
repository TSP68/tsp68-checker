# TSP68 Checker v2

Free Windows toolkit for working with stealer logs. Unpack archives, pull
credentials, search for cards / TData / wallets, find seed phrases, and
live-check Telegram sessions. Windows 10/11, 64-bit.

Official site: [source-shade.com](https://source-shade.com)

**Download:** [Releases](https://github.com/TSP68/tsp68-checker/releases/latest) → get `TSP68-v2.zip`, extract, run `TSP68 V2.exe`.

---

## Screenshots

![Home screen](screenshots/home.png)
![Archive to ULP](screenshots/ulp-result.png)
![TData Checker](screenshots/tdata-checker.png)

---

## Modules

- **Archive to ULP** — extract `url:login:password` from archives or folders
- **Archive Extractor** — bulk-unpack zip / rar / 7z (encrypted and multi-part)
- **Cookie Finder** — pull browser cookies out of log archives
- **Keyword Searcher** — search inside archives for your own keywords
- **Mnemonic Finder** — find crypto seed phrases (BIP39, 12–24 words)
- **Credit Card Extractor** — collect and validate card data
- **Wallet & Bruteforce** — pull crypto wallets and bruteforce files
- **TData Extractor + Checker** — extract Telegram sessions and live-check them
- **Split or Join** — split large txt files or merge many into one
- **TXT Manager** — search, extract and de-duplicate lines across txt files
- **ULP to LP** — convert `url:login:password` lists to `login:password`
- **Anti-public** — automatically skip combos already saved from previous runs

---

## What's new in v2

- **Recovers broken archives** — corrupt and multi-part files that used to fail
  are now processed (falls back to 7-Zip instead of dropping the whole archive).
- **No antivirus false alarms** — by default the app never writes a log's nested
  files to disk, so Defender stays quiet. Optional one-click `Enable-FullExtraction`
  for maximum results on encrypted archives.
- **Per-archive anti-public counts** — see how many lines were already in your database.
- **Faster** nested-archive processing and a cleaner single-file build.
- **Safer saves** — settings and passwords survive crashes; Split never overwrites old output.

---

## Is this safe?

This program does **not** contain viruses or malware. If you are unsure, run it
on a clean VM or RDP, watch the traffic, and see what it does.

This software is **free** — now and always. If anyone charged you money for it,
you were scammed. Official builds live here and on
[source-shade.com](https://source-shade.com).

---

## Notes

- 12 languages in the UI.
- Multi-threaded; works on weaker PCs.
- Long jobs open a console window so the GUI never freezes.
- Core archive tools work offline with no setup. Only the live TData check needs
  Python — run `Tools\Install-Requirements.bat` once (see `Tools\README.txt`).

Use only on data you are allowed to process.

Maintained by [source-shade.com](https://source-shade.com)
