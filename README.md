# Proberaum23

*Formerly BandSession.*

**Practice. Rehearse. Play together.** Proberaum23 keeps every tablet in your band in sync at
rehearsal: same song, same bar, same tempo. Everyone sees their own part: lyrics with chords for
the singer, tabs or notation for the players. At home, each musician loops the tricky bits, slows
them down and mutes their own instrument out of the original recording.

Free and open source (AGPL-3.0). Runs locally on your own devices.

**[⬇ Download](https://github.com/lepusagri/Proberaum23/releases)** ·
[Website](https://lepusagri.github.io/Proberaum23/) ·
[Manual (German)](MANUAL.md) ·
[Deutsch](README.de.md)

![Practice view with video, notation and A/B loop](docs/manual/img/11-uebungsansicht.jpg)

> Screenshots show the German interface. The app is in English by default, with German as an
> option.

## New

- **Connect**: rehearsal, jam, your PC and browsers now have an area of their own (sidebar on the
  PC, ⋯ menu and bottom bar on the phone), no longer hidden in the global settings. Start the
  master and the join code is right on the card.
- **Solo inside the lyrics**: with "chords and lyrics", the tab of your solo appears right between
  the lines of the lyrics when it comes and follows along.
- **Practise | Prepare**: a dark stage for playing, a bright workbench with a tool rail for
  preparing; on the PC a slim symbol bar while a song is open. A new wizard sets up a song in five
  steps.
- **Your PC does the heavy work**: tablets and phones have tracks separated and notes detected on
  your PC and keep projects and presets in sync with it.
- **Solo sections**: Proberaum23 finds the solos in a Guitar Pro track by itself. The guitarist who
  takes over a solo gets the solo line in their full-screen notes, without the empty bars before
  and after, with a notice shortly before it starts.
- **Tuner** in front of the effect chain, with adjustable reference pitch.
- **Pitch block (virtual capo)**: up to ±12 semitones, with modes for single notes and chords.
- **Presets 1–99 with scenes**, switched via MIDI, and automatic alignment of Guitar Pro files to
  the original recording.

## Why Proberaum23

### At rehearsal: everyone in the same bar

This is what Proberaum23 was built for. One device is the **master**; every other tablet, laptop
and phone on the Wi-Fi follows it, **in sync to within a few milliseconds**.

- The master picks the song, position, tempo and loop, and every device follows.
- Everyone sees what **they** need:
  - Vocals: **full-screen lyrics with chords**, the current line highlighted and scrolling; or
    word-by-word karaoke with a countdown before each entry.
  - Instruments: **your own notation or tab track** full-screen, page by page.
  - The chords bar by bar, with the lyrics small above them.
- **Solo sections**: only two guitarists for three guitar parts? Whoever takes over a solo sees the
  solo track in their full-screen view, either instead of their own line, below it, or as its tab
  right inside the lyrics with chords. Solos are detected from the Guitar Pro file; each
  musician chooses on their own tablet.
- **Setlists** for the evening: songs are sent to every device ahead of time, and "next song"
  switches everywhere at once.
- No app installed? Join from the **browser**: scan the QR code, done.
- Loop the hard passage together, start slower and work the tempo up.

![Full-screen lyrics with chords, the current line follows the song](docs/manual/img/18-songtext-vollbild.jpg)

### At home: work on your part

For every musician in the band: guitar, bass, vocals, keys or drums.

- Open a song or video, mark the passage that still trips you up as an **A/B loop** and repeat it
  until it sits.
- **Slow down** without changing pitch, **transpose**, speed trainer and count-in, all saved per
  loop.
- **Take your instrument out**: AI splits the song into vocals, guitar, bass, drums, piano and
  the rest. Mute your part and play it yourself.
- **Notation and tabs** in sync with the recording: Guitar Pro and MIDI, detected notes,
  fretboard, piano waterfall, chords bar by bar; tabs from PDF, video or a photo. Automatic
  alignment when a Guitar Pro file doesn't quite match the original.
- **Lyrics** as karaoke, from LRCLIB or aligned automatically.
- **Guitar and vocal effects**: NAM amp models and impulse responses (IR), plus gate, compressor,
  EQ and reverb, and a separate chain for vocals. Hear yourself live over ASIO, switch sounds per
  loop or with presets 1–99 and scenes via MIDI.
- **Tuner** in front of the effect chain: listens to the dry input, adjustable reference A4,
  output muted while tuning if you like.
- **Pitch block as a virtual capo**: shift your guitar by up to ±12 semitones, with one mode for
  single notes (low latency) and one for chords.
- **Record and compare**: every pass of a loop becomes its own take, even at reduced tempo.
- Whatever the master prepared for the band (loops, notation, lyrics), everyone has at home too.

### Online: play together over distance

- **Jam over the internet** for rehearsals when not everyone is in the same room, and for
  **remote lessons**.
- JackTrip-compatible: the other side doesn't even need Proberaum23.
- The jam plugin only runs during a session and uses no memory otherwise.

### For everyone

- Runs **locally**: recordings, analyses and projects stay on your devices.
- **Windows, Linux, Android tablets and the browser**; interface in English and German.
- Hands-free with a **MIDI foot switch**: loops and sounds by foot.
- Songs and videos straight from your own **Jellyfin** server.
- A **Raspberry Pi 5** can act as the band's master, with everyone else joining via browser.

| | |
| --- | --- |
| **Version** | 0.9.13 (developed as LoopStudio until 0.8.1) |
| **Platforms** | Windows x64, macOS (Apple Silicon and Intel), Linux x64 (DEB, AppImage), Linux ARM64 / Raspberry Pi 5 (DEB), Android (tablet preview), iPhone (unsigned test version), browser (via a master) |
| **Built with** | Tauri 2 with a Rust core, React/TypeScript, alphaTab |
| **Manual** | [MANUAL.md](MANUAL.md) · [PDF](docs/manual/Proberaum23-Handbuch.pdf) (German) |

## Install

Ready-made packages are on the **[Releases](https://github.com/lepusagri/Proberaum23/releases)**
page:

| Platform | Package |
| --- | --- |
| Windows x64 | `Setup.exe`, **Light** or **Offline** |
| Mac | DMG for Apple Silicon or Intel, with the models (see [MACOS.md](MACOS.md)) |
| Linux x64 | DEB (Ubuntu 24.04) or AppImage, Light or Offline |
| Raspberry Pi 5 | ARM64 DEB for Raspberry Pi OS 64-bit |
| Android tablet | APK (preview) |
| iPhone | unsigned IPA for sideloading (test version) |

**Light** downloads the large analysis models when you first need them (Global settings → Models
and detection → Set up standard models, about 450 MB). **Offline** already includes them. The
installers are not code-signed; checksums are in `SHA256SUMS.txt` next to the packages. Details:
[INSTALLERS.md](INSTALLERS.md), Android: [ANDROID.md](ANDROID.md).

You can also build the packages yourself:

| Package | Build |
| --- | --- |
| Windows setup (Light / Offline) | `.\build-windows-installer.ps1` → `installers\light`, `installers\offline` |
| Android APK | `.\build-android-apk.ps1` → `installers\android` |
| Linux DEB / AppImage / ARM64 | GitHub Actions workflow **Build installers**, see [INSTALLERS.md](INSTALLERS.md) |

## Run from source (Windows)

Requirements: Node.js 22, Rust 1.92 or later, Windows C++ build tools with the Windows SDK,
WebView2, and for ASIO a one-time `winget install LLVM.LLVM`.

```powershell
npm ci
./setup-analysis.ps1           # analysis runtime: ONNX Runtime, OpenVINO, Demucs model
./setup-tab-tools.ps1 -SkipOmr # optional: native tab tools
./setup-notes-ocr.ps1          # optional: notation from photos (homr in Rust)
./build-local.ps1              # builds app, analysis, tab and jam programs, with ASIO
```

For development: `.\scripts\dev.ps1` (sets the runtime paths, sets up ASIO and starts
`tauri dev` with fully optimised Rust code; `-Fast` builds quicker without full optimisation,
`-NoAsio` without ASIO, `-Install` runs `npm ci` first).

Runtime folders next to the EXE, or set via environment variables:

| Folder | Contents | Variable |
| --- | --- | --- |
| `LoopStudio-runtime` | stem separation, note detection, FFmpeg | `LOOPSTUDIO_RUNTIME` |
| `LoopStudio-tools-runtime` | tab tools (PDF, OCR, OMR) | `LOOPSTUDIO_TOOLS_RUNTIME` |
| `LoopStudio-omr-runtime` | notation from photos | `LOOPSTUDIO_OMR_RUNTIME` |
| `LoopStudio-jam` | jam plugin `loopstudio-jam` | – |

Proberaum23 was called LoopStudio up to version 0.8.1 and BandSession up to 0.9.10. The app name
and installers (setup, DMG, DEB, AppImage, APK, IPA) carry the new name. Internal identifiers – the app ID
(`local.loopstudio.*`), runtime folders, environment variables (`LOOPSTUDIO_…`) and the
`.loopstudio` project extension – stay the same, so existing projects, settings and tablets keep
working without migration; the previous project folder stays in use too. On iPhone the new
version replaces the old app. On Android, Proberaum23 cannot be installed over BandSession (different
signing key), and BandSession has no project export there: sync your projects with the PC first (see
"Abgleich mit dem PC" in the manual), then uninstall the old app, which deletes everything that is not
synced. From 0.9.11 on, all APKs carry the same key and updates keep your data. On Windows and macOS, Proberaum23 installs next to BandSession,
which you can remove afterwards (on Windows without "Delete the application data": both use the
same data). The DEB replaces the old package.

Model weights and runtime libraries are not in the repository; the setup scripts download them at
pinned revisions with SHA-256 checksums.

## Project layout

```text
src/               UI (React/TypeScript), English strings, German in src/i18n.de.ts
src-tauri/         Rust core: projects, audio engine (native_audio/), rehearsal, web access, Jellyfin
native-analysis/   stem separation (Demucs ONNX), Basic Pitch, MuScriptor, fingering search
native-tab-tools/  tab detection from PDF, image and video
native-omr/        notation from photos (Rust port of homr)
native-jam/        jam plugin, JackTrip-compatible
vendor/fretwork/   embedded notation editor
```

A practice project is a folder:

```text
My Song/
  project.loopstudio   name, loops, tempo and last working state
  media/               copy of the recording
  materials/           notation and loop data (content-addressed)
  assets/audio/        separated stems (Ogg Vorbis)
  assets/notation/     GP7 scores, original MIDI files
```

Paths are relative; to back up or move a project, copy the whole folder.

## Tests

```powershell
npm test                     # Vitest, including the translation test
npm run check                # Prettier, ESLint, TypeScript, tests
cargo test --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path native-analysis/Cargo.toml --locked
cargo test --manifest-path native-tab-tools/Cargo.toml --locked
```

Integration tests with real models are marked `--ignored` and need the runtimes set up
(`LOOPSTUDIO_TEST_RUNTIME`, `LOOPSTUDIO_TOOLS_RUNTIME`).

## Feedback and contributing

Bug reports, ideas and pull requests are welcome via
[Issues](https://github.com/lepusagri/Proberaum23/issues). New features are developed on their
own `feature/…` branches. Notes for working with Claude are in [CLAUDE.md](CLAUDE.md).

## License

Proberaum23 is licensed under the **GNU Affero General Public License v3.0 or later**
(AGPL-3.0-or-later), see [LICENSE](LICENSE). If you distribute a modified version or offer it
over a network, you must publish its source code as well.

## Third-party components

| Component | License | Used for |
| --- | --- | --- |
| [Demucs](https://github.com/facebookresearch/demucs), [htdemucs_6s ONNX](https://huggingface.co/StemSplitio/htdemucs-6s-onnx) | MIT | stem separation |
| [basic-pitch-rs](https://github.com/AThevon/basic-pitch-rs) | Apache-2.0 | note detection |
| [MuScriptor](https://github.com/muscriptor/muscriptor) | code MIT, weights **CC BY-NC 4.0** | note detection (optional) |
| [tab-labeler v3](https://huggingface.co/cstr/tab-labeler-onnx) | CC BY 4.0 | fingering assignment |
| [homr](https://github.com/liebharc/homr) | **AGPL-3.0** | notation from photos (`native-omr`) |
| [Guitar Tab OMR](https://huggingface.co/kk9293/guitar-tab-omr) | model license "other" | tab line (experimental) |
| [PDF-to-GP5](https://github.com/F100Pilot/PDF-to-GP5), [RapidOCR / PP-OCRv4](https://github.com/RapidAI/RapidOCR) | MIT, Apache-2.0 | tabs from PDF/image |
| MMS Forced Aligner (int8 ONNX) | **CC BY-NC** | automatic lyrics alignment |
| [alphaTab](https://github.com/CoderLine/alphaTab) | MPL-2.0 | notation rendering |
| [Fretwork](vendor/fretwork/UPSTREAM.md) | MIT | notation editor |
| [Signalsmith Stretch](https://signalsmith-audio.co.uk/code/stretch/) | MIT | time stretch and pitch shift |
| [spessasynth_lib](https://github.com/spessasus/spessasynth_lib), MuseScore "MS Basic" | Apache-2.0, MIT | instrument sounds |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime), [OpenVINO](https://github.com/openvinotoolkit/openvino) | MIT, Apache-2.0 | model runtime |
| [PDFium builds](https://github.com/bblanchon/pdfium-binaries) | BSD-3/Apache-2.0 | reading PDFs |
| [FFmpeg build](https://www.gyan.dev/ffmpeg/builds/) | contains GPL components | audio/video decoding |

Pinned revisions and checksums are in the setup scripts, in `scripts/prepare-installer.py` and in
`native-analysis/src/muscriptor/mod.rs`. Non-commercial models (CC BY-NC) are named in the app
before they are downloaded.
