# FFmpeg 9.0.3 – WIPP-Minimal-Build (win64) – Quellen

[WIPP](https://github.com/Herbertholzkopf/WIPP) ab Version 1.12.1 liefert diesen Build mit (Version 1.9 bis 1.12: 9.0.2, [`../9.0.2-wipp-minimal/`](../9.0.2-wipp-minimal/)), eingebettet in die EXE bzw. von hier geladen. Er ist für die Audio-Transkription der projektvorlage (Baustein D5) gebaut und enthält nur, was deren Fassade `src/Support/Ffmpeg.php` nutzt.

**Lizenz:** GNU Lesser General Public License **2.1 oder später** (`LICENSE.txt`). Gebaut ohne `--enable-gpl`, `--enable-nonfree` und `--enable-version3`, ohne jede Fremdbibliothek: Der vollständige Quellcode ist allein der FFmpeg-Tarball in diesem Ordner.

## Dateien

| Datei | Größe | SHA-256 | Inhalt |
|---|---|---|---|
| `ffmpeg-9.0.3-wipp-minimal-win64.zip` | 3 130 034 Byte | `a75baf5035f020a24719ba3984b28d2d237313d63e5d023de04e3518269b0528` | `bin/ffmpeg.exe` (3,4 MB), `bin/ffprobe.exe` (3,2 MB), `LICENSE.txt`, `configure-optionen.txt` |
| `ffmpeg-9.0.3.tar.xz` | 12 088 292 Byte | `ca9648b3add91f598ae8fecdddc18d8e58adc210efff22fd14a3ed39664aa7da` | Offizieller Quell-Tarball (28.11.2026), unverändert von https://ffmpeg.org/releases/ffmpeg-9.0.3.tar.xz |
| `ffmpeg-9.0.3.tar.xz.asc` | | | Signatur dazu, FFmpeg release signing key `FCF9 86EA 15E6 E293 A564 4F10 B432 2F04 D676 58D8` |
| `build.sh` | | `34b31554c30adc5b8510f71a98147224dc0754e30fab6fa2a41506f664e60054` | Bauskript (auch in WIPP unter `tools/ffmpeg-minimal/`) |
| `LICENSE.txt` | | `246041b6ecf9bc32d718a62c57877c78b5eb397b6467e74ed7ae2626ab189c30` | `COPYING.LGPLv2.1` aus dem Tarball |
| `configure-optionen.txt` | | | `configure`-Zeile, wie `ffmpeg -version` sie zeigt |
| `SHA256SUMS` | | | Prüfsummen zum Nachrechnen |

## Inhalt des Builds

| Art | Enthalten |
|---|---|
| Demuxer | mov (mp4/m4a/3gp), matroska (webm), ogg, wav, mp3, aac, flac, amr |
| Decoder (nur Audio) | aac, aac_fixed, alac, mp3, mp3float, opus, vorbis, flac, amrnb, amrwb, pcm_s16le/be, pcm_s24le/be, pcm_s32le, pcm_f32le, pcm_f64le, pcm_u8, pcm_alaw, pcm_mulaw |
| Parser | aac, aac_latm, mpegaudio, flac, opus, vorbis, amr |
| Encoder | flac, pcm_s16le (Standard von `-f null`) |
| Muxer | flac, wav, null |
| Filter | aresample, aformat, anull, atrim, silencedetect, ametadata, abuffer/abuffersink; dazu die Filter, die die Programme selbst verlangen (buffer, format, trim, null, crop, hflip, vflip, transpose, rotate) – ohne Video-Decoder ungenutzt |
| Protokolle | file, pipe |
| Bewusst nicht | lavfi und alle Geräte (avdevice), hls, concat, image2, http/https/tcp/udp, Video-Decoder, swscale, jede Fremdbibliothek |

`ffmpeg.exe` und `ffprobe.exe` sind statisch gelinkt und brauchen nur System-DLLs (`KERNEL32`, `msvcrt`, `bcrypt`, `SHELL32`).

## Nachbauen

Unter Ubuntu 24.04:

```
apt-get install gcc-mingw-w64-x86-64-win32 binutils-mingw-w64-x86-64 make nasm curl gpg xz-utils zip
./build.sh            # -> out/win64/ffmpeg-9.0.3-wipp-minimal-win64.zip
```

Mit `gcc-mingw-w64-x86-64-win32 13.2.0-6ubuntu1+26.1`, `binutils-mingw-w64-x86-64 2.41.90.20240122-1ubuntu1+11.4` und `mingw-w64-x86-64-dev 11.0.1-3build1` entsteht bitgleich dieselbe Datei (SHA-256 wie oben, unabhängig vom Bauordner; die PE-Dateien tragen keinen Zeitstempel). `./build.sh linux64` baut dieselben Komponenten nativ für Tests.

## Geprüft

9.0.3 bringt laut Release viele Robustheitsfixes in den Demuxern und Decodern mov, aac, flac, wav, ogg, opus und mpegaudio. Die `configure`-Zeile ist **unverändert** gegenüber 9.0.2 (`configure-optionen.txt` gleich). Ein zweiter Bau in einem anderen Ordner ergab bitgleich dieselbe SHA-256.

Windows-Build unter Wine (9.0, Ubuntu 24.04), mit den Schutzoptionen der Fassade (`-protocol_whitelist file`, erzwungenes `-f`, `-map 0:a:0 -vn -sn -dn`):

- m4a/AAC, ADTS-AAC, mp3, ogg/Vorbis, flac, ALAC, WAV 24 Bit und webm/Opus werden jeweils nach FLAC 16 kHz mono umgewandelt. (AMR wurde nicht erneut geprüft: auf dem Testsystem gab es keinen AMR-Encoder für eine Testdatei; Demuxer und Decoder sind unverändert enthalten.)
- MP4 mit Video und AAC: Nur die Tonspur wird umgewandelt.
- webm/Opus: Die Dauer wird per `-progress pipe:1` gemessen (5,0 s).
- Die Stillesuche (silencedetect + ametadata in eine Datei) findet die Stille von 1–2 s.
- `ffprobe` liefert Codec, Abtastrate und Kanäle.
- Abgelehnt werden: MP4 ohne Tonspur, PNG, HLS-Playlist (als .mp3 getarnt), ffconcat und Text.
