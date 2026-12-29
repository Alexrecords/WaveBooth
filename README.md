# StudioLabs

StudioLabs is a free music studio for Windows. Drag in a beat, record vocals with pitch correction and effects, program drums and play built-in instruments, then mix, master, and export in one app. No account, no subscription and nothing locked. Your songs stay on your computer. Import supported FL Studio presets to get close to the sound you love.

## [Download StudioLabs for Windows](https://github.com/Alexrecords/studiolabs-updates/raw/main/StudioLabs-Setup.exe)

1. Download and run `StudioLabs-Setup.exe` (about 105 MB, for 64-bit Windows 10 or 11).
2. Windows may warn you because the app is not code-signed. Click **More info**, then **Run anyway**.
3. StudioLabs checks this page when it opens and shows an **Update** button when there is a new version.

## What's new

### 0.6.0
- New **Splitter**: right-click a song to split it into vocals and beat, or vocals, drums, bass and everything else
- It runs on your own computer. The first use downloads 13 MB (Fast) or 45 MB (Best)
- FL presets: Auto-Tune settings now load into Pitch Tune
- Splitter model: [SCNet](https://github.com/starrytong/SCNet) by starrytong, MIT License

### 0.5.1
- Fixed: copied clips now paste onto the track you clicked

### 0.5.0
- New **Add Track** menu with Voice, Instruments, Drum Machine, Sampler, Guitar and Bass
- Click a voice clip to open the new voice panel: mic, Pitch Tune, volume, pan and reverb
- Cleaner right-click menu for clips
- AutoPitch is now called Pitch Tune

### 0.4.1
- You can update without saving when your project has no clips in it

### 0.4.0
- Presets that use Vocal Finalizer now closely match the real plugin's tone and volume
- Fixed: Width no longer adds an echo to vocals
- Import your presets again to get the new sound

### 0.3.0
- FL Studio presets sound much closer to the real thing: EQ, multiband compressor, reverb, delay, soft clipper and Soundgoodizer
- Fixed: effects could be missing their settings at the start of an export

### 0.2.2
- New **Free move** button to drag clips anywhere. Clips snap into place when it is off

### 0.2.1
- Updates work without typing in a GitHub name

### 0.2.0
- Updates from inside the app
- FL Studio preset import reads your real knob settings
- Voice-only recordings are no longer quieter than stereo ones

---
The `StudioLabs-Update` file and `latest.json` are for the in-app updater. You do not need to download them. Earlier updates are in [old-versions](old-versions).

---
FL Studio is a trademark of Image-Line. StudioLabs is not affiliated with Image-Line or NoiseAsh.
StudioLabs is built on Electron and includes lamejs (LGPL-3.0) and fflate (MIT). Their licenses are installed with the app.
