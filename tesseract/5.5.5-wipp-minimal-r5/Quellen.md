# Tesseract 5.5.5 – WIPP-Minimal-Build r5 (win64) – Quellen

Fünfte Revision des Minimal-Builds, ab WIPP 1.12.1. Sie entspricht r4 ([`../5.5.4-wipp-minimal-r4/`](../5.5.4-wipp-minimal-r4/): TIFF und JPEG, `tessdata/pdf.ttf`, `-DTESSERACT_DISABLE_DEBUG_FONTS`), mit zwei Sicherheitsupdates:

- **Tesseract 5.5.5** (26.11.2026) statt 5.5.4: 9 Advisories, davon 7 „High“ (u. a. GHSA-fhxm-qh9p-wc39, GHSA-2h39-p3c8-3vp6) – Endlosschleifen, Überläufe und Lesefehler bei präparierten Bildern, darunter eine zyklische Seitenkette in mehrseitigen TIFFs.
- **zlib 1.4** (04.11.2026) statt 1.3.2: u. a. CVE-2026-85091 (gzwrite) und weitere Fehler in inflate/deflate.

Leptonica 1.87.0, libpng 1.6.59, libtiff 4.7.2 und libjpeg-turbo 3.2.1 sind unverändert (zum 01.12.2026 aktuell).

## Dateien

| Datei | Größe | SHA-256 | Inhalt |
|---|---|---|---|
| `tesseract-5.5.5-wipp-minimal-r5-win64.zip` | 10 826 475 Byte | `1ff021b8ac29f16f012d8b3f95df81560735f49ee64ef20ef442ac391dcd2875` | `tesseract.exe` (statisch), `tessdata/` (deu, eng, osd, pdf.ttf), `LICENSES/`, `bauoptionen.txt` |
| `tesseract-5.5.5.tar.xz` | 1 512 280 Byte | `54946254f1b0d3cb5320e269380c0b6f8f59ee1b7387ba59d1c10eb0960ba229` | Tesseract-Quelltext: `git archive` des Commits `4292f6890aa86ef64eba32090358f40f69dd6d28` (Tag 5.5.5, Tag-Objekt `9a4ea512`, signiert von Stefan Weil) aus github.com/tesseract-ocr/tesseract |
| `zlib-1.4.tar.xz` und `.asc` | 1 320 316 Byte | `4f11c512053d7bab8d9e9b89bde3575add3e4c50a383b42ef6cb837035fc5a7c` | unverändert von zlib.net, Signatur von Mark Adler (`5ED4 6A67 21D3 6558 7791 E2AA 783F CD8E 58BC AFBA`) |
| `build.sh` (`BUILD_REV=r5`) | | siehe `SHA256SUMS` | Bauskript (auch in WIPP unter `tools/tesseract-minimal/`) |
| `LICENSES/`, `bauoptionen.txt`, `SHA256SUMS` | | | wie im ZIP; Prüfsummen zum Nachrechnen |

Die übrigen **Quell-Tarballs** liegen byte-gleich in älteren Ordnern: Leptonica und libpng in [`../5.5.4-wipp-minimal/`](../5.5.4-wipp-minimal/), libtiff und libjpeg-turbo (mit Signaturen) in [`../5.5.4-wipp-minimal-r4/`](../5.5.4-wipp-minimal-r4/). `build.sh` prüft alle Tarballs gegen feste SHA-256 und, wo veröffentlicht, die Signatur (zlib, libtiff, libjpeg-turbo).

## Lizenzen

Wie r4, alle Lizenztexte in `LICENSES/` sind unverändert (Apache-2.0 für Tesseract, tessdata_fast und `pdf.ttf`; Leptonica-Lizenz; PNG Reference Library License v2; zlib-Lizenz; libtiff-Lizenz; IJG-Lizenz und BSD-3-Clause für libjpeg-turbo). Der Pflichthinweis der IJG-Lizenz:

> This software is based in part on the work of the Independent JPEG Group.

steht im ZIP in `LICENSES/HINWEIS.txt`. Kein LGPL- oder GPL-Teil.

## Bauhinweise

- zlib 1.4 nennt die statische Bibliothek unter Windows `libzs.a`; `build.sh` vereinheitlicht sie wie schon bei 1.3.2 zu `libz.a` für FindZLIB. Der neue Standard für `z_off_t` (wieder `long`) betrifft nur Datei-Offsets der gz-Funktionen, die hier nicht genutzt werden.
- Tesseract 5.5.5 bringt in CMake nur eine neue AVX2-Quelldatei (`functionsavx2.cpp`); die Bauoptionen sind dieselben wie in r4. `pdf.ttf` und der Schalter `TESSERACT_DISABLE_DEBUG_FONTS` sind unverändert.

## Nachbauen und geprüft

- **Nachbauen:** `./build.sh` (Ubuntu 24.04, `gcc/g++-mingw-w64-x86-64-win32 13.2.0-6ubuntu1+26.1`, `binutils-mingw-w64-x86-64 2.41.90.20240122-1ubuntu1+11.4`, `mingw-w64-x86-64-dev 11.0.1-3build1`, `cmake 3.28.3`). Ein zweiter Bau in einem anderen Ordner ergab bitgleich dieselbe SHA-256.
- **`tesseract --version`:** `tesseract 5.5.5`, `libjpeg 6b (libjpeg-turbo 3.2.1) : libpng 1.6.59 : libtiff 4.7.2 : zlib 1.4`. `tesseract.exe` braucht nur `KERNEL32.dll` und `msvcrt.dll`.
- **Geprüft** (Windows-EXE unter Wine 9.0):
  - je ein dreiseitiges TIFF mit CCITT G4, LZW und JPEG-Kompression, `tesseract scan.tif out -l deu+eng -c tessedit_create_pdf=1`: Exitcode 0, PDF mit 3 Seiten, je Seite Bild und Textebene, `pdftotext` liest alle Seiten (mit Umlauten und ß); stderr nur `Page 1` bis `Page 3` (so vorgesehen).
  - dasselbe mit `-c textonly_pdf=1 -c debug_file=nul`: 3 Seiten ohne Bild, stderr leer.
  - PNG wie die WIPP-Probe (`--psm 1 -c tessedit_create_txt=1 -c tessedit_create_pdf=1 -c textonly_pdf=1`): Text fehlerfrei, PDF mit der Schrift `/Length 572`. Bei einem PNG ohne Auflösungsangabe meldet Tesseract „Estimating resolution as …“ auf stderr – genau wie r4; mit Auflösung im PNG bleibt stderr leer.
