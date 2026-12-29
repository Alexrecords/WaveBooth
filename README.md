<p align="center"><img src="art/banner.svg" alt="Wavebooth, a free music studio for Windows" width="100%"></p>

<p align="center"><b>🎧 Your whole studio. Zero dollars. 🔥</b></p>

<p align="center"><a href="https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Setup.exe"><img src="art/download.svg" alt="Download Wavebooth for Windows" width="340"></a></p>

Wavebooth is a free music studio for Windows. Drag in a beat, record vocals, program drums, then mix, master and export in one app.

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

1. ⬇️ [Download `Wavebooth-Setup.exe`](https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Setup.exe) and run it (about 100 MB, for 64-bit Windows 10 or 11).
2. ⚠️ Windows may warn you because the app is not code-signed. Click **More info**, then **Run anyway**.
3. 🔄 When there is a new version, the app shows an **Update** button. Already have it? Close it before you run the installer.

## 🆕 What's new

### 🔥 0.6.2
🐛 **A bug fix update.** We checked the whole app and fixed what we found.

- 💾 Moving only a fader or pan now counts as a change, so closing asks you to save
- 💾 A nearly full disk no longer skips the save question, calls a good save failed, or blocks recording without a message
- 🗑️ A song you chose not to save is no longer offered as "Recover your work?"
- 📁 Opening a .bak backup no longer saves over it
- 🎙️ The mic is let go when you turn monitoring off, undo it, or delete the track
- ⏺️ Deleting the track or opening another song while recording no longer loses the take, and loop can't be switched on mid-recording
- 🥁 Recording drums over a drum clip no longer doubles the hits
- 🎹 Held notes no longer hang when you click another track, and Octave moves in whole octaves
- 🎼 The piano roll draws in very long songs and at high zoom, and its Delete never removes the whole clip
- ⌨️ Changing keyboard shortcuts works
- 👆 Tap tempo has its own window with a Tap button
- ⏱️ Metronome and count-in are right in 6/8 and 7/8
- 🎚️ Distortion, and Compressor with Mix below 100%, no longer hollow out the sound. Same for the Tape, Fire and Punch masters
- 🔊 Bounce no longer applies the master effects and volume twice, and Auto balance ignores the master volume
- 🔉 Vocal Finalizer: Body or Brightness below zero no longer booms
- ✂️ Restore original works on split and trimmed clips, and changing takes keeps a trimmed clip in time
- 📥 32-bit float AIFF files no longer import as noise, and AIFF types we can't read show a message
- 🎛️ Saved effect presets remember which effects are off
- 🔁 Autosave of a big song waits until playback stops
- ⚠️ Failed exports show a message
- 👂 Songs that use Distortion, a Compressor with Mix below 100%, or the Tape, Fire or Punch masters can sound a bit fuller after this update

<details>
<summary><b>🕰️ Older updates</b></summary>

### 0.6.1
- 🎛️ **Import FL preset now reads three more plugins:** Panagement 2, Fruity Fast Dist and Finisher NEO
- 🌌 **New effect: Far & Room (Panagement style).** Move a sound near or far, pan it, and pick from five rooms: Dark, Concrete, Wood, Heaven and Cave
- 🔥 **New effect: FL Fast Dist.** Distortion with types A and B, tuned against real FL Studio renders
- 🎸 **New effect: Dual Amp Finisher.** Our own two-amp effect with drive and room sound
- 🔄 If a preset uses Finisher NEO, Dual Amp Finisher takes its place, turned on or off as the preset had it, with the preset's knob settings. It is our own effect, so it does not sound the same as NEO
- ✨ **Soundgoodizer modes A, B and C now each have their own sound,** tuned against FL Studio. Before, they all sounded like mode D
- 💬 The import message tells you when a plugin was swapped for one of ours
- 📋 It also lists any Panagement settings that could not be copied, like tilt, LFO and delay
- 🔁 Import your presets again to get the new effects
- 👂 Songs that already use Soundgoodizer A, B or C will sound different after this update
- ⚠️ Known issue: Soundgoodizer mode D can be about 1 dB too loud around half amount

### 0.6.0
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
📦 The Wavebooth update file, `latest.json` and the `models` folder are for the app itself. You do not need to download them. Earlier updates are in [old-versions](old-versions).

---
<sub>**Wavebooth terms and privacy** · Last updated December 29, 2026</sub>

<sub>Wavebooth is a free music studio app for Windows. By installing or using it, you agree to these terms. If you don’t agree, please don’t use the app.</sub>

<sub>**Using the app.** Wavebooth is free for personal and commercial music. You own the music you make with it. We claim no rights to your songs, recordings or projects. You may share the official download link. Please don’t sell the app, or share a changed copy under the Wavebooth name. Parts of the app made by others have their own licenses. Those licenses come first for those parts, including any right to change or study them.</sub>

<sub>**Your songs and other people’s songs.** Only import, split, sample or share music that you own or have permission to use. Splitting a song does not give you rights to its vocals, beat or any other part. You are responsible for what you make and release with Wavebooth. Only import presets that you are allowed to use.</sub>

<sub>**No guarantee.** Wavebooth is provided as it is, without any warranty. It may have bugs, and it may not suit every use. Save often and keep backups of anything important. As far as the law allows, the makers of Wavebooth are not responsible for lost work, lost money or other damage that comes from using the app or not being able to use it. Some places don’t allow these limits, so parts of this section may not apply to you.</sub>

<sub>**Privacy.** There is no account, and Wavebooth does not collect your name, email, songs or usage. Your songs, recordings and projects stay on your computer. The Splitter also runs on your computer. The microphone is used when you record, monitor your voice or use the tuner, and for a moment when Settings lists your devices. The app goes online for two things: checking for updates each time it starts and installing them if you say yes, and downloading the Splitter the first time you use it. Those downloads come from GitHub. Like any website, GitHub can see your internet address. [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers that. If you uninstall Wavebooth, your songs, settings and unsaved recordings stay on your computer until you delete them.</sub>

<sub>**Other companies’ names.** FL Studio is a trademark of Image-Line, and Auto-Tune is a trademark of Antares. Panagement is by Auburn Sounds and Finisher NEO is by UJAM. Other product names belong to their owners. Wavebooth is independent and is not made, approved or supported by any of these companies or by NoiseAsh. Effects loaded from FL Studio presets are our own versions and may sound different from the originals.</sub>

<sub>**Credits.** Wavebooth is built on Electron and Chromium. It includes lamejs (LGPL-3.0) for MP3 export, based on [LAME](https://lame.sourceforge.io), with [source code here](https://github.com/shijinyu/lamejs). It also includes fflate (MIT), ONNX Runtime (MIT) and [SCNet](https://github.com/starrytong/SCNet) by starrytong (MIT). Their licenses come with the app.</sub>

<sub>**Changes.** These terms can change when the app changes. The newest version is always on this page, with its date at the top.</sub>

<sub>**Contact.** Questions, or think something in the app belongs to you? [Open an issue](https://github.com/Alexrecords/WaveBooth/issues). We’ll look into it and fix or remove it if needed.</sub>
