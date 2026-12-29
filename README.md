<p align="center"><img src="art/banner.svg" alt="StudioLabs, a free music studio for Windows" width="100%"></p>

<p align="center"><b>🎧 Your whole studio. Zero dollars. 🔥</b></p>

<p align="center"><a href="https://github.com/Alexrecords/studiolabs-updates/raw/main/StudioLabs-Setup.exe"><img src="art/download.svg" alt="Download StudioLabs for Windows" width="340"></a></p>

StudioLabs is a free music studio for Windows. Drag in a beat, record vocals, program drums, then mix, master and export in one app.

## 🎶 What you can do

| | |
|---|---|
| 🎤 **Record vocals** | Pitch Tune, reverb, delay and more |
| ✂️ **Split songs** | Pull the vocals, drums or bass out |
| 🥁 **Make beats** | Drum machine with 14 kits |
| 🎹 **Play instruments** | 29 built in, with a piano roll |
| 🎸 **Plug in** | Guitar and bass amps |
| 🎛️ **Import FL Studio presets** | Get close to the sound you love |
| 💿 **Master and export** | WAV, MP3, stems and MIDI |
| 🔒 **Keep it yours** | No account, no subscription, songs stay on your computer |

## 🚀 Get it

1. ⬇️ [Download `StudioLabs-Setup.exe`](https://github.com/Alexrecords/studiolabs-updates/raw/main/StudioLabs-Setup.exe) and run it (about 100 MB, for 64-bit Windows 10 or 11).
2. ⚠️ Windows may warn you because the app is not code-signed. Click **More info**, then **Run anyway**.
3. 🔄 When there is a new version, StudioLabs shows an **Update** button. Already have StudioLabs? Close it before you run the installer.

## 🆕 What's new

### 🔥 0.6.0
- ✂️ **New: Splitter.** Pull a song apart into **vocals + beat**, or **vocals, drums, bass and everything else**
- 🖱️ Right-click a song to open it, or use the new Splitter button in the Editor
- 🐇 Two quality settings: **Fast**, and **Best**, which is cleaner but slower
- 🤖 Runs with real AI on your own computer. Your song is never uploaded
- 📥 Downloads itself once, the first time you use it (13 MB for Fast, 45 MB for Best). After that it works offline
- 🎚️ Every part lands on its own track, and together they add back up to your exact original
- 🔇 Your original stays in the project, muted. Other clips on the same track keep playing
- ⏳ Shows about how long is left, and you can cancel any time. One undo puts everything back
- 🚀 Uses more of your processor so songs split faster
- 🛡️ A damaged Splitter download is thrown away and fetched again next time
- 📏 Works on clips up to 15 minutes long
- 🎯 **FL Studio presets now read Auto-Tune.** Retune speed, humanize, key, scale and transpose load into Pitch Tune
- 🎹 If the preset left Auto-Tune on C major, Pitch Tune follows your song's key instead
- 🙏 Credits for the Splitter are in the About screen

<details>
<summary><b>🕰️ Older updates</b></summary>

### 0.5.1
- 📋 Fixed: copied clips now paste onto the track you clicked

### 0.5.0
- ➕ New **Add Track** menu with Voice, Instruments, Drum Machine, Sampler, Guitar and Bass
- 🎙️ Click a voice clip to open the new voice panel: mic, Pitch Tune, volume, pan and reverb
- 🖱️ Cleaner right-click menu for clips
- 🎯 AutoPitch is now called Pitch Tune

### 0.4.1
- ⚡ You can update without saving when your project has no clips in it

### 0.4.0
- 🎤 Presets that use Vocal Finalizer now closely match the real plugin's tone and volume
- ↔️ Fixed: Width no longer adds an echo to vocals
- 🔁 Import your presets again to get the new sound

### 0.3.0
- 🎛️ FL Studio presets sound much closer to the real thing: EQ, multiband compressor, reverb, delay, soft clipper and Soundgoodizer
- 🐛 Fixed: effects could be missing their settings at the start of an export

### 0.2.2
- 🧲 New **Free move** button to drag clips anywhere. Clips snap into place when it is off

### 0.2.1
- 🌐 Updates work without typing in a GitHub name

### 0.2.0
- 🔄 Updates from inside the app
- 🎛️ FL Studio preset import reads your real knob settings
- 🔊 Voice-only recordings are no longer quieter than stereo ones

</details>

---
📦 The `StudioLabs-Update` file, `latest.json` and the `models` folder are for the app itself. You do not need to download them. Earlier updates are in [old-versions](old-versions).

---
FL Studio is a trademark of Image-Line, and Auto-Tune is a trademark of Antares. StudioLabs is not affiliated with Image-Line, Antares or NoiseAsh.
StudioLabs is built on Electron and includes lamejs (LGPL-3.0), fflate (MIT) and ONNX Runtime (MIT). The Splitter uses [SCNet](https://github.com/starrytong/SCNet) by starrytong (MIT). Their licenses are included with the app.
