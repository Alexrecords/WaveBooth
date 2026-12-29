<p align="center"><img src="art/banner.svg" alt="Wavebooth, a free music studio for Windows" width="100%"></p>

<p align="center"><b>🎧 Your whole studio. Zero dollars. 🔥</b></p>

<p align="center"><a href="https://github.com/Alexrecords/WaveBooth/raw/main/Wavebooth-Setup.exe"><img src="art/download.svg" alt="Download Wavebooth for Windows" width="340"></a></p>

Wavebooth is a free music studio for Windows. Drag in a beat, record vocals, program drums, then mix, master and export in one app.

## 🎶 What you can do

| | |
|---|---|
| 🎤 **Record vocals** | Pitch Tune, reverb, delay and more |
| 📥 **Bring in a song** | Every track from BandLab or another app, lined up |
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

### 🐛 0.8.4
🐛 **A big bug fix update, and thinner splits.** We checked the whole app and fixed what we found.

- ✂️ Split a clip into any size, also a really thin piece. Right-click and **Split here** cuts exactly where you click. It used to jump to the nearest quarter note

**Recording**
- 🎤 Changing the mic or its channels while you record no longer makes the rest of the take silent. The new choice is used from the next recording
- 🛑 The idea generator and the Splitter wait until you stop recording. They used to cut the take off
- 🚪 Closing the window while you record keeps the take and asks if you want to save. Right after a save, it used to close without asking
- 🛟 Closing the "Unsaved recording found" or "Recover your work?" question without an answer no longer deletes anything, and the buttons say what they do
- 🔴 Picking a track to record in the mixer lets go of the other one, so your recording lands on the right track
- 🎧 Monitoring works the same way: the track you pick last is the one you hear

**Undo and playing**
- ↩️ Ctrl+Z skips steps where nothing changed, like touching a fader or opening Mastering. It used to look like undo did nothing
- ⌨️ Space plays right after you change the tempo or key
- 🕐 The clock no longer shows 60 seconds
- 🎹 With the sustain pedal down, a key you press again keeps sounding when you let go of the pedal
- ✋ Escape closes menus
- 🎚️ A knob no longer sticks to the mouse when a drag is interrupted

**Tracks and notes**
- 🔇 Bouncing or splitting a soloed track no longer makes the whole song silent
- 🎼 Humanize, Quantize and Split no longer bring back notes you trimmed off
- 🧼 Noise removal keeps your voice at full level when a recording has few pauses. It could turn it down to about half

**Files**
- 🎵 MIDI files with every instrument in one track come in as separate tracks
- 🥁 Drum swing is kept in MIDI exports
- 📦 Batch mastering keeps both songs when two files have the same name
- 💾 A failed export no longer leaves a half file on your disk
- 💬 A file that can't be opened gives a message instead of nothing
- 📥 Files you drop while the app asks about lost work wait for your answer
- 🪟 Shortcuts from the Alt menu no longer work behind an open window
- 📶 The mic level bar starts with one click after you open another song

<details>
<summary><b>🕰️ Older updates</b></summary>

### 0.8.3
↩️ **Undo no longer loses your recording.** If you deleted something while recording, Ctrl+Z could throw the recording away.

- ↩️ Delete a track or clip while you are recording, then press Ctrl+Z: it comes back and your recording stays
- ⏺️ Ctrl+Z and Ctrl+Shift+Z now work while you record, for anything you changed since you pressed Record. Before, they did nothing
- 💬 If there is nothing to undo yet, the app tells you to stop the recording first
- 🎹 The same goes for notes you record on an instrument

### 0.8.2
🔊 **The opening animation plays its sounds now.** In 0.8.1 it could stay silent.

- 🔊 The swooshes, clicks and chord also play when your speakers need a moment to start, or when you picked an output in Settings
- 🎯 Picture and sound stay together. The animation waits for your speakers, 3 seconds at most

### 0.8.1
🎬 **Wavebooth has an opening animation.** The pieces click together and turn into the logo, with sound.

- 🎬 About 3 seconds: two halves of a wave lock together, squeeze into the logo, and the Wavebooth name clicks on
- 🔊 Swooshes, clicks and a warm chord that follow the picture. We made every sound ourselves
- ⏭️ Click or press any key to skip it. That press does nothing else in the app
- ♿ It stays off if you turned animation effects off in Windows
- 🚀 Your song and the start screen are already loading behind it

### 0.8.0
📥 **Bring your songs over from BandLab and other apps.** Drop all the files of a song at once and keep working on it here.

**Bring in a song**
- 📥 Drop every track of a song at once, as files, a folder or a .zip. Each one lands on its own track, lined up from the start
- 🧭 New **Bring in a song** button on the start screen and in the menu, with the steps for BandLab
- 🏷️ Tracks get clean names and come in the right order
- 🎼 In an empty project, the app listens for the tempo and key and lets you fix them right there
- 🙋 It tells you what it left out: files it can't read, silent tracks, doubles, and tracks that are already in your song
- 🔇 If the finished song is in there too, it comes in muted, so you don't hear everything twice
- ↩️ One undo takes the whole import back
- 🌗 Silent parts of a clip are dimmed, so you can see where each track plays
- 🔎 You can zoom out further, and a song you bring in shows from start to end

**Better guesses**
- 🥁 Detect tempo was right on 419 of our 473 test songs. It was 200 before. The misses were half or double the real tempo
- 🎹 Detect key was right on 436 of our 522 test songs. It was 360 before

**Saving**
- 💾 Saving a long song no longer freezes the app, and it uses far less memory
- 🛟 Autosave runs while a song plays, and only writes what is new
- 📦 Songs with a lot of silence make smaller files. Older versions can still open them
- 🧹 Opening another song frees the memory of the one before
- 💬 If saving fails, the message says why in plain words, and the song file you already had stays whole

### 0.7.0
🌊 **The app is now called Wavebooth.** New look, a much faster Splitter and a mic level bar.

**New name and look**
- 🌊 New name everywhere: the app, the installer, the updates and the files it makes
- 🎨 New logo, and blue colors in the whole app
- 🖼️ The desktop, Start Menu, taskbar and song file icons switch to the new logo when you update
- 💾 New songs are saved as `.wavebooth` files. Your old songs, settings and recordings keep working
- 🔄 From now on every update file is called `Wavebooth-Update`

**Recording**
- 📶 Input level bar in the voice panel. Click it to see if your mic is too quiet, good or too loud before you record

**Faster Splitter**
- ⚡ Splitting is much faster. On a PC with a 4 GB graphics card, a whole song on Best took about a minute and a half. 11 seconds of music take 2.3 seconds there, and it was about 25
- 🎮 It uses your graphics card now. The first split checks once that the card gives the same answer as the processor and is quicker
- 🧠 No usable card? The processor does it, about 2 to 3 times faster than before
- 🛟 If the card crashes, gives a wrong answer or slows down, the processor finishes the job
- 📦 The first split downloads the new engine once (21 MB). It is checked before every use
- 🔍 On a graphics card, Best rounds its numbers so it fits in 4 GB. In our test the difference was 45 dB or more below each part
- 🔒 The engine's usage reports to Microsoft are switched off, and your song never leaves your computer
- 🎚️ Split tracks keep the volume line you drew on the original
- ⏳ The time left is closer to the truth

**Clearer names** (the sound is the same, and old songs open as before)
- 🏷️ Effects: 7-Band EQ, 3-Band Compressor, Plain Compressor, Studio Reverb, Filtered Delay, Soft Clipper, One-Knob Enhancer, Threshold Distortion, Far & Room and Vocal Polish
- 💿 Mastering presets: Balanced, Loud, Bright, Warm, Gentle, Wide, Open and Bassy
- 🎯 The key button in the voice panel is called **Pitch Tune to key**
- 🔤 The effect list is sorted from A to Z

**Fine print**
- 📜 Terms, privacy and licenses are in the app now. Open the menu and click **About**. The installer shows the terms too
- 🙏 Added credits for LAME, ONNX Runtime and DirectML

### 0.6.2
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
- 🎚️ Distortion, and Compressor with Mix below 100%, no longer hollow out the sound. Same for the Warm, Loud and Bassy masters
- 🔊 Bounce no longer applies the master effects and volume twice, and Auto balance ignores the master volume
- 🔉 Vocal Polish: Body or Brightness below zero no longer booms
- ✂️ Restore original works on split and trimmed clips, and changing takes keeps a trimmed clip in time
- 📥 32-bit float AIFF files no longer import as noise, and AIFF types we can't read show a message
- 🎛️ Saved effect presets remember which effects are off
- 🔁 Autosave of a big song waits until playback stops
- ⚠️ Failed exports show a message
- 👂 Songs that use Distortion, a Compressor with Mix below 100%, or the Warm, Loud or Bassy masters can sound a bit fuller after this update

### 0.6.1
- 🎛️ **Import FL preset now reads three more plugins:** Panagement 2, Fruity Fast Dist and Finisher NEO
- 🌌 **New effect: Far & Room.** Move a sound near or far, pan it, and pick from five rooms: Dark, Concrete, Wood, Heaven and Cave
- 🔥 **New effect: Threshold Distortion.** Distortion with types A and B
- 🎸 **New effect: Dual Amp Finisher.** Our own two-amp effect with drive and room sound
- 🔄 If a preset uses Finisher NEO, Dual Amp Finisher takes its place, turned on or off as the preset had it, with the preset's knob settings. It is our own effect, so it does not sound the same as NEO
- ✨ **One-Knob Enhancer modes A, B and C now each have their own sound.** Before, they all sounded like mode D
- 💬 The import message tells you when a plugin was swapped for one of ours
- 📋 It also lists any Panagement settings that could not be copied, like tilt, LFO and delay
- 🔁 Import your presets again to get the new effects
- 👂 Songs that already use One-Knob Enhancer A, B or C will sound different after this update
- ⚠️ Known issue: One-Knob Enhancer mode D can be about 1 dB too loud around half amount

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
- 🎤 Presets that use Vocal Finalizer have a new, closer tone and volume
- ↔️ Fixed: Width no longer adds an echo to vocals
- 🔁 Import your presets again to get the new sound

### 0.3.0
- 🎛️ Imported FL Studio presets sound much closer: EQ, multiband compressor, reverb, delay, soft clipper and enhancer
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
📦 The update files, `update.json`, `latest.json` and the `models` folder are for the app itself. You do not need to download them. One update file keeps an old name, because older copies of the app only look for that one. Earlier updates are in [old-versions](old-versions).

---
<sub>**Wavebooth terms and privacy** · Last updated December 29, 2026</sub>

<sub>Wavebooth is a free music studio app for Windows. By installing or using it, you agree to these terms. If you don’t agree, please don’t use the app.</sub>

<sub>**Using the app.** Wavebooth is free for personal and commercial music. You own the music you make with it. We claim no rights to your songs, recordings or projects. You may share the official download link. Please don’t sell the app, or share a changed copy under the Wavebooth name. Parts of the app made by others have their own licenses. Those licenses come first for those parts, including any right to change or study them.</sub>

<sub>**Your songs and other people’s songs.** Only import, split, sample or share music that you own or have permission to use. Splitting a song does not give you rights to its vocals, beat or any other part. You are responsible for what you make and release with Wavebooth. Only import presets that you are allowed to use.</sub>

<sub>**No guarantee.** Wavebooth is provided as it is, without any warranty. It may have bugs, and it may not suit every use. Save often and keep backups of anything important. As far as the law allows, the makers of Wavebooth are not responsible for lost work, lost money or other damage that comes from using the app or not being able to use it. Some places don’t allow these limits, so parts of this section may not apply to you.</sub>

<sub>**Privacy.** There is no account, and Wavebooth does not collect your name, email, songs or usage. Your songs, recordings and projects stay on your computer. The Splitter also runs on your computer. On a graphics card it uses Microsoft’s DirectML, which may send diagnostic data to Microsoft depending on your Windows settings. The microphone is used when you record, monitor your voice, test your input level or use the tuner, and for a moment when Settings lists your devices. The app goes online for two things: checking for updates each time it starts and installing them if you say yes, and downloading the Splitter the first time you use it. Those downloads come from GitHub. Like any website, GitHub can see your internet address. [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers that. If you uninstall Wavebooth, your songs, settings and unsaved recordings stay on your computer until you delete them.</sub>

<sub>**Other companies’ names.** FL Studio is a trademark of Image-Line, and Auto-Tune is a trademark of Antares. Panagement is by Auburn Sounds and Finisher NEO is by UJAM. Other product names belong to their owners. Wavebooth is independent and is not made, approved or supported by any of these companies or by NoiseAsh. Effects loaded from FL Studio presets are our own versions and may sound different from the originals.</sub>

<sub>**Credits.** Wavebooth is built on Electron and Chromium. It includes lamejs (LGPL-3.0) for MP3 export, based on [LAME](https://lame.sourceforge.io), with [source code here](https://github.com/shijinyu/lamejs). It also includes fflate (MIT) and [SCNet](https://github.com/starrytong/SCNet) by starrytong (MIT). The Splitter runs on ONNX Runtime (MIT) and, on graphics cards, Microsoft DirectML. Their licenses come with the app.</sub>

<sub>**Changes.** These terms can change when the app changes. The newest version is always on this page, with its date at the top.</sub>

<sub>**Contact.** Questions, or think something in the app belongs to you? [Open an issue](https://github.com/Alexrecords/WaveBooth/issues). We’ll look into it and fix or remove it if needed.</sub>
