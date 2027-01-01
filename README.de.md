# Proberaum23

*Früher BandSession.*

**Üben. Proben. Zusammenspielen.** Proberaum23 ist das Studio für die ganze Band: für jeden
Musiker, der zu Hause an seinem Part arbeitet, für die Bandprobe, in der alle Geräte im selben
Takt laufen, und für das Zusammenspielen übers Internet.

Kostenlos und Open Source (AGPL-3.0). Läuft lokal auf deinen eigenen Geräten.

**[⬇ Download](https://github.com/lepusagri/Proberaum23/releases)** ·
[Website](https://lepusagri.github.io/Proberaum23/) ·
[Handbuch](MANUAL.md) ·
[English](README.md)

![Übungsansicht mit Video, Noten und A/B-Loop](docs/manual/img/11-uebungsansicht.jpg)

## Neu

- **Verbinden**: Probe, Jam, PC und Browser haben einen eigenen Bereich (am PC in der Seitenleiste,
  am Handy im ⋯-Menü und in der Leiste unten), nicht mehr versteckt in den Globalen
  Einstellungen. Master starten, und der Beitrittscode steht sofort auf der Karte.
- **Solo im Songtext**: Mit „Akkorde + Text“ erscheint die Tabulatur deines Solos genau zwischen
  den Textzeilen, wenn es kommt, und läuft mit.
- **Üben | Vorbereiten**: dunkle Bühne zum Spielen, helle Werkbank mit Werkzeugleiste zum
  Vorbereiten; am PC eine schmale Symbolleiste, solange ein Song offen ist. Ein neuer Assistent
  richtet einen Song in fünf Schritten ein.
- **Dein PC macht die schwere Arbeit**: Tablets und Handys lassen am PC Spuren trennen und Noten
  erkennen und gleichen Projekte und Presets mit ihm ab.
- **Soloabschnitte**: Proberaum23 findet die Solos in einer Guitar-Pro-Spur selbst. Wer ein Solo
  übernimmt, bekommt die Solozeile in seine Vollbild-Noten, ohne die leeren Takte davor und
  danach, mit einem Hinweis kurz vor dem Einsatz.
- **Stimmgerät** vor der Effektkette, mit einstellbarem Kammerton.
- **Pitch-Block (virtueller Kapo)**: bis ±12 Halbtöne, mit Modi für Einzeltöne und Akkorde.
- **Presets 1–99 mit Szenen**, per MIDI umschaltbar, und automatische Synchronisation von
  Guitar-Pro-Dateien mit der Originalaufnahme.

## Wofür

### In der Bandprobe: alle im selben Takt

Der Höhepunkt von Proberaum23. Ein Gerät ist der **Master**, alle anderen Tablets, Laptops und
Handys im WLAN folgen ihm, **synchron auf wenige Millisekunden**.

- Der Master wählt Song, Stelle, Tempo und Loop, und alle Geräte springen mit.
- Jeder sieht, was **er** braucht:
  - Gesang: **Songtext im Vollbild mit Akkorden**, die aktuelle Zeile ist markiert und läuft mit;
    oder Karaoke Wort für Wort, mit Countdown vor jedem Einsatz.
  - Instrumente: die **eigene Noten- oder Tab-Spur** im Vollbild, Seite für Seite.
  - Die Akkorde Takt für Takt, mit dem Text klein darüber.
- **Soloabschnitte**: Nur zwei Gitarristen für drei Gitarrenstimmen? Wer ein Solo übernimmt, sieht
  die Solospur in seinem Vollbild, statt der eigenen Zeile, darunter oder als Tab mitten im
  Songtext mit Akkorden. Die Solos werden aus der Guitar-Pro-Datei erkannt; jeder Musiker wählt an
  seinem Tablet.
- **Setlist** für den Probenabend: Die Songs werden vorab auf alle Geräte verteilt, „Nächster Song“
  wechselt überall gleichzeitig.
- Wer die App nicht installiert hat, macht im **Browser** mit: QR-Code scannen, fertig.
- Die schwierige Stelle gemeinsam im Loop proben, langsamer anfangen und das Tempo steigern.

![Songtext im Vollbild mit Akkorden, die aktuelle Zeile läuft mit](docs/manual/img/18-songtext-vollbild.jpg)

### Zu Hause: an seinem Part arbeiten

Für jeden Musiker der Band, ob Gitarre, Bass, Gesang, Keys oder Drums.

- Song oder Video öffnen, die Stelle, die noch hakt, als **A/B-Loop** markieren und wiederholen,
  bis sie sitzt.
- **Langsamer** ohne Tonhöhenänderung, **transponieren**, Speed-Trainer und Einzähler, alles pro
  Loop gespeichert.
- **Das eigene Instrument rausnehmen**: Die KI trennt den Song in Gesang, Gitarre, Bass, Drums,
  Piano und Rest; das eigene Instrument wird stumm geschaltet, und du spielst den Part selbst.
- **Noten und Tabs** synchron zum Song: Guitar Pro und MIDI, erkannte Noten, Griffbrett,
  Piano-Waterfall, Taktansicht mit Akkorden; Tabs aus PDF, Video oder Foto.
- **Songtexte** als Karaoke, aus LRCLIB oder automatisch synchronisiert.
- **Gitarren- und Gesangseffekte**: für Gitarristen NAM-Amps und Impulsantworten (IR), dazu Gate,
  Kompressor, EQ und Hall; eine eigene Kette für den Gesang. Live über ASIO gehört, pro Loop
  umschaltbar oder über Presets 1–99 mit Szenen per MIDI.
- **Stimmgerät** vor der Effektkette: hört das trockene Eingangssignal, Kammerton einstellbar,
  Ausgang beim Stimmen auf Wunsch stumm.
- **Pitch-Block als virtueller Kapo**: die Gitarre um bis zu ±12 Halbtöne verschieben, mit einem
  Modus für Einzeltöne (wenig Latenz) und einem für Akkorde.
- **Aufnehmen und vergleichen**: Jeder Loop-Durchgang wird ein Take, auch bei langsamerem Tempo.
- Was der Master für die Band vorbereitet hat (Loops, Noten, Songtexte), haben alle auch zu Hause.

### Online: zusammen spielen über Entfernung

- **Jam übers Netz** für Proben, wenn nicht alle im selben Raum sind, und für **Fernunterricht**.
- JackTrip-kompatibel: Die Gegenseite braucht nicht einmal Proberaum23.
- Das Jam-Plugin läuft nur während einer Session und belegt sonst keinen Speicher.

### Für alle gilt

- Läuft **lokal**: Aufnahmen, Analysen und Projekte bleiben auf deinen Geräten.
- **Windows, Linux, Android-Tablets und Browser**, Oberfläche auf Deutsch und Englisch.
- Steuerbar per **MIDI-Fußschalter**: Hände an der Gitarre, Loops per Fuß.
- Songs und Videos direkt vom eigenen **Jellyfin**-Server.

| | |
| --- | --- |
| **Version** | 0.9.15 (bisher als LoopStudio entwickelt) |
| **Plattformen** | Windows x64, macOS (Apple Silicon und Intel), Linux x64 (DEB, AppImage), Linux ARM64 / Raspberry Pi 5 (DEB), Android (Tablet-Vorschau), iPhone (unsignierte Testversion), Browser (über einen Master) |
| **Technik** | Tauri 2 mit Rust-Kern, React/TypeScript, alphaTab |
| **Handbuch** | [MANUAL.md](MANUAL.md) · [PDF](docs/manual/Proberaum23-Handbuch.pdf) |

## Installation

Fertige Pakete (Windows-Setup, Linux DEB/AppImage, Raspberry-Pi-DEB, Android-APK, iPhone-IPA) gibt es unter
**[Releases](https://github.com/lepusagri/Proberaum23/releases)**. Sie entstehen über GitHub
Actions (Workflow **Build installers**) oder lokal:

| Paket | Bauen |
| --- | --- |
| Windows-Setup (Light / Offline) | `.\build-windows-installer.ps1` → `installers\light`, `installers\offline` |
| Android-APK | `.\build-android-apk.ps1` → `installers\android` |
| Linux DEB / AppImage | GitHub Actions, siehe [INSTALLERS.md](INSTALLERS.md) |

**Light** lädt die großen Analysemodelle bei Bedarf nach (Globale Einstellungen → Modelle und
Erkennung → Standardmodelle einrichten, etwa 450 MB). **Offline** enthält sie bereits. Details:
[INSTALLERS.md](INSTALLERS.md), Android: [ANDROID.md](ANDROID.md).

## Aus dem Quellcode starten (Windows)

Voraussetzungen: Node.js 22, Rust ab 1.92, Windows-C++-Buildtools mit Windows SDK, WebView2 und
für ASIO einmalig `winget install LLVM.LLVM`.

```powershell
npm ci
./setup-analysis.ps1          # Analyse-Laufzeit: ONNX Runtime, OpenVINO, Demucs-Modell
./setup-tab-tools.ps1 -SkipOmr # optional: native Tab-Werkzeuge
./setup-notes-ocr.ps1          # optional: Noten aus Foto (homr in Rust)
./build-local.ps1              # baut App, Analyse-, Tab- und Jam-Programm, mit ASIO
```

Zum Entwickeln: `.\scripts\dev.ps1` (setzt die Laufzeitpfade, richtet ASIO ein und startet
`tauri dev`, der Rust-Code voll optimiert; `-Fast` baut schneller, aber ohne volle Optimierung,
`-NoAsio` ohne ASIO, `-Install` führt vorher `npm ci` aus).

Laufzeitordner neben der EXE, alternativ über Umgebungsvariablen:

| Ordner | Inhalt | Variable |
| --- | --- | --- |
| `LoopStudio-runtime` | Spurtrennung, Notenerkennung, FFmpeg | `LOOPSTUDIO_RUNTIME` |
| `LoopStudio-tools-runtime` | Tab-Werkzeuge (PDF, OCR, OMR) | `LOOPSTUDIO_TOOLS_RUNTIME` |
| `LoopStudio-omr-runtime` | Noten aus Foto | `LOOPSTUDIO_OMR_RUNTIME` |
| `LoopStudio-jam` | Jam-Plugin `loopstudio-jam` | – |

Proberaum23 hieß bis Version 0.8.1 LoopStudio und danach bis 0.9.10 BandSession. App-Name und
Installer (Setup, DMG, DEB, AppImage, APK, IPA) tragen den neuen Namen. Interne Bezeichner – App-Kennung
(`local.loopstudio.*`), Laufzeitordner, Umgebungsvariablen (`LOOPSTUDIO_…`) und die Projektendung
`.loopstudio` – bleiben, damit vorhandene Projekte, Einstellungen und Tablets ohne Umzug
weiterlaufen; auch der bisherige Projektordner bleibt. Auf dem iPhone ersetzt die neue
Version die alte App. Auf Android lässt sich Proberaum23 nicht über BandSession installieren (anderer
Signaturschlüssel), und BandSession kann dort keine Projekte exportieren: zuerst die Projekte mit dem PC
abgleichen (Handbuch, „Abgleich mit dem PC“), dann die alte App deinstallieren; dabei gehen alle Daten
verloren, die nicht abgeglichen sind. Ab 0.9.11 tragen alle APKs denselben Schlüssel, Updates behalten
die Daten. Unter Windows und auf dem Mac wird Proberaum23 neben BandSession
eingerichtet; die alte App lässt sich danach entfernen (unter Windows ohne „App-Daten löschen“,
beide nutzen dieselben Daten). Das DEB ersetzt das alte Paket.

Modellgewichte und Laufzeitbibliotheken liegen nicht im Repository; die Setup-Skripte laden sie
mit festen Revisionen und SHA-256-Prüfsummen.

## Projektaufbau

```text
src/               Oberfläche (React/TypeScript), Texte englisch, Deutsch in src/i18n.de.ts
src-tauri/         Rust-Kern: Projekte, Audio-Engine (native_audio/), Probe, Web-Zugang, Jellyfin
native-analysis/   Spurtrennung (Demucs ONNX), Basic Pitch, MuScriptor, Griffsuche
native-tab-tools/  Tab-Erkennung aus PDF, Bild und Video
native-omr/        Notenerkennung aus Fotos (Rust-Portierung von homr)
native-jam/        Jam-Plugin, JackTrip-kompatibel
vendor/fretwork/   eingebetteter Noteneditor
```

Ein Übungsprojekt ist ein Ordner:

```text
Mein Song/
  project.loopstudio   Name, Loops, Tempo und letzter Arbeitsstand
  media/               Kopie der Aufnahme
  materials/           Noten und Loop-Daten (inhaltsadressiert)
  assets/audio/        getrennte Spuren (Ogg Vorbis)
  assets/notation/     GP7-Partituren, MIDI-Originale
```

Pfade sind relativ; zum Sichern oder Umziehen den ganzen Ordner kopieren.

## Prüfen

```powershell
npm test                     # Vitest, inkl. Übersetzungstest
npm run check                # Prettier, ESLint, TypeScript, Tests
cargo test --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path native-analysis/Cargo.toml --locked
cargo test --manifest-path native-tab-tools/Cargo.toml --locked
```

Integrationstests mit echten Modellen sind mit `--ignored` markiert und brauchen die
eingerichteten Laufzeiten (`LOOPSTUDIO_TEST_RUNTIME`, `LOOPSTUDIO_TOOLS_RUNTIME`).

## Branches

`main` ist die Desktop-Linie, `feature/android` die Android-Linie; `main` wird regelmäßig nach
`feature/android` gemergt. Neue Funktionen entstehen auf eigenen `feature/…`-Branches. Hinweise
für die Arbeit mit Claude stehen in [CLAUDE.md](CLAUDE.md).

## Lizenz

Proberaum23 steht unter der **GNU Affero General Public License v3.0 oder später**
(AGPL-3.0-or-later), siehe [LICENSE](LICENSE). Wer eine veränderte Fassung weitergibt oder über
das Netz anbietet, muss ihren Quellcode ebenfalls offenlegen.

## Quellen und Lizenzen der Abhängigkeiten

| Komponente | Lizenz | Verwendung |
| --- | --- | --- |
| [Demucs](https://github.com/facebookresearch/demucs), [htdemucs_6s ONNX](https://huggingface.co/StemSplitio/htdemucs-6s-onnx) | MIT | Spurtrennung |
| [basic-pitch-rs](https://github.com/AThevon/basic-pitch-rs) | Apache-2.0 | Notenerkennung |
| [MuScriptor](https://github.com/muscriptor/muscriptor) | Code MIT, Gewichte **CC BY-NC 4.0** | Notenerkennung (optional) |
| [tab-labeler v3](https://huggingface.co/cstr/tab-labeler-onnx) | CC BY 4.0 | Griffzuordnung |
| [homr](https://github.com/liebharc/homr) | **AGPL-3.0** | Noten aus Foto (`native-omr`) |
| [Guitar Tab OMR](https://huggingface.co/kk9293/guitar-tab-omr) | Modelllizenz „other“ | Tab-Zeile (experimentell) |
| [PDF-to-GP5](https://github.com/F100Pilot/PDF-to-GP5), [RapidOCR / PP-OCRv4](https://github.com/RapidAI/RapidOCR) | MIT, Apache-2.0 | Tabs aus PDF/Bild |
| MMS Forced Aligner (int8-ONNX) | **CC BY-NC** | automatische Songtext-Synchronisation |
| [alphaTab](https://github.com/CoderLine/alphaTab) | MPL-2.0 | Notendarstellung |
| [Fretwork](vendor/fretwork/UPSTREAM.md) | MIT | Noteneditor |
| [Signalsmith Stretch](https://signalsmith-audio.co.uk/code/stretch/) | MIT | Time-Stretch und Pitch-Shift |
| [spessasynth_lib](https://github.com/spessasus/spessasynth_lib), MuseScore „MS Basic“ | Apache-2.0, MIT | Instrumentenklänge |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime), [OpenVINO](https://github.com/openvinotoolkit/openvino) | MIT, Apache-2.0 | Modell-Laufzeit |
| [PDFium-Builds](https://github.com/bblanchon/pdfium-binaries) | BSD-3/Apache-2.0 | PDF lesen |
| [FFmpeg-Build](https://www.gyan.dev/ffmpeg/builds/) | enthält GPL-Komponenten | Audio/Video dekodieren |

Gepinnte Revisionen und Prüfsummen stehen in den Setup-Skripten, in `scripts/prepare-installer.py`
und in `native-analysis/src/muscriptor/mod.rs`. Nicht-kommerzielle Modelle (CC BY-NC) werden in
der App vor dem Download genannt.
