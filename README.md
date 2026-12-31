# Esmera

### [Download Esmera](https://github.com/keterbeats/Esmera/raw/HEAD/Esmera.zip)

Unpack the ZIP where you like and start `Esmera.exe`. Windows may warn you, because the program has no paid signature: **More info**, then **Run anyway**.

A portable, single-window DAW for Windows made for one job: recording, mixing and mastering vocals over a beat.

Esmera is one `.exe`. No installer, no registry entries, nothing to download later. The first start puts a shortcut on the desktop, once (`Esmera.ini` next to the program remembers it). The structure of a session is fixed, so there is no routing to build: you drop in a beat, record, mix and render. A session is gone when you close the window, unless you save it.

## Highlights

- **Fixed structure.** A Beat track, artists and a Master. **+ Artist** adds everything an artist needs, already wired.
- **Sub-tracks.** Every extra take or stem gets its own row under the track, with its own plugins, fader, mute and solo. The track itself is their bus.
- **Your own skin.** Brightness, contrast, gamma, gloss, gradients and more, for the whole program and every plugin.
- **16 built-in plugins, and your own VST3s.** Every VST3 runs in its own process: if one crashes, the program keeps playing, the slot turns red, and a click starts the plugin again with its settings.
- **Favourites.** Star the plugins you use and they sit on top of the list, on the number keys.
- **Automation.** Draw a smooth curve or set points: volume and every knob, VST3s too, on tracks, buses and the master.
- **Fades, crossfades and Export**, faster than playing.
- **Projects in one file**, with all the audio inside, lossless.
- **Shared audio.** Uses Windows Audio (WASAPI shared mode), so your browser and player keep working.
- **Automatic latency compensation**, also for the sidechain and for recordings.
- **Clean.** The mixer and the dynamics add no saturation. Faders, mutes and solos glide, so nothing clicks.
- **Light.** Rows that are silent rest, plugins included, and nothing is scanned at the start.

## Quick start

1. Run `Esmera.exe`. It opens maximised with **Beat**, one artist and **Master**.
2. Drop your beat on the **Beat** row, or press **Import**.
3. Press **●** on **V1**, then **Rec**. Press **Rec** again to finish. Record again over the same spot and the new take gets its own sub-track.
4. Record the doubles on **D1**.
5. Click an insert slot to add a plugin, click it again to open it.
6. Save with **Ctrl+S** if you want to come back to it.
7. To export: put **Recorder** last on **Master**, press **Record** in it, then **Play**. Press **Stop** in it and choose where to save the WAV.

## Session structure

```
V1, D1  ->  Artist 1  \
V2, D2  ->  Artist 2   ->  Vox bus  ->  Master
...     ->  ...       /
Beat  ------------------------------->  Master
```

- **Beat** goes straight to the Master.
- **V** is the main vocal, **D** the doubles. Both run into their artist's bus.
- **Vox bus** is one bus for all artists together.
- **+ Artist** adds another V, D and artist bus above the Vox bus. Tracks, buses and sends can't be added one by one, and the routing can't be changed.
- **Delete** (on the artist's title bar) removes the whole set. Ctrl+Z brings it back.
- **Master** is the last row of the playlist, with its inserts right there. It has no fader on purpose: the output is exactly what its inserts produce. Use **Listen** to change how loud you hear it.
- The playlist has three sections: **tracks** (the beat, then artist by artist) grow from the top down and scroll; the **buses** and the **master** are fixed to the bottom of the window, with new artist buses added on top, so nothing you add moves them. Every artist has a title bar and a colour of its own on its headers, rows, clips and bus. The beat is silver, the master takes the accent colour.
- Tracks grow with the window, so spare space goes to bigger waveforms.

### Row controls

- Names are fixed.
- **M** mute, **S** solo. Solo works on buses too: solo the artist bus to hear just that artist, or the Vox bus to hear all vocals without the beat.
- **●** input monitor and record arm (V, D and their sub-tracks; the beat has none).
- **Trim** (Beat, V and D), see [Editing](#editing).
- **-n / +n** (on a track with n sub-tracks) hides or shows them. Hidden ones keep playing.
- Volume fader (double-click resets) and a level meter.
- **Copy** copies the whole plugin chain with every setting: press it on one row, then **Paste** on another, sub-tracks and buses included. The chain there is replaced and the keys go back to Copy. The lit key or Esc cancels. **Shift+C** and **Shift+V** do the same for the selected row, and Shift+V can be repeated on as many rows as you like.
- **Reset** removes all plugins of the row and puts its fader, mute and solo back. The audio stays.
- Ctrl+Z takes back a paste or a reset.
- **Insert slots 1-10**: small keys, 1-5 on top and 6-10 under them. A filled slot shows a short code (**EQ** Parametric EQ, **ChEQ** Channel EQ, **Cut** Low / High Cut, **Comp** Compressor, **Lim** Limiter, **Gate** Gate / Expander, **DeEs** De-esser, **Dnsr** Denoiser, **Tune** Live Tuner, **Verb** Reverb, **Dly** Delay, **Spce** Space, **StFX** Stereo FX, **Wide** Stereo Widener, **LUFS** Loudness Meter, **Rec** Recorder); hover for the full name. Click an empty slot to choose a plugin, a filled one to open it. In the chooser, press the number shown next to a plugin (**1** to **0**, then **Shift+1** to **Shift+6**) to insert it at once, or type to search. The plugin opens at once. Press more numbers right after it (less than 0.7 s apart) to build a chain: each plugin goes into the next empty slot and opens too. Esc closes the chooser. Right-click: replace, bypass, wet / dry, move, remove. Mouse wheel: move it along the chain; the mouse goes with it.

### Sub-tracks

A track is the bus of its sub-tracks: they run through its plugins and fader together with whatever lies on its own row.

- A sub-track (**V1.1**, **V1.2** and so on) has everything a track has: ten insert slots, fader, mute, solo, Copy / Paste and Reset, and under V and D also a record arm. **x** deletes it.
- **Several files at once** (dropped or imported) each get a sub-track of their own and the main row stays empty. Drop the stems of a beat on **Beat** and you have them all on one bus.
- A take, a paste or a file that lands on audio that is already there goes to the next free sub-track.
- Arm a sub-track with **●** to record on it, through its own plugins and then those of the track.
- Drag clips between sub-tracks and tracks. An empty sub-track stays until you delete it, because it may hold plugins.
- Right-click a header: **Add empty sub-track**.

## VST3 plugins and favourites

- **Find VST3** in the plugin list looks through `C:\Program Files\Common Files\VST3`, in a process of its own. It is done only when you click it; the list is kept in `Esmera.plugins` next to the program. After installing something, **Rescan VST3** loads only what is new or updated. Shell containers (WaveShell) work too.
- Plugins made with **Patcher** (it comes with Skrap) belong into the folder `Plugins` next to `Esmera.exe`. They are in the list without a scan.
- VST3s come after the built-in plugins in the list. Type to search by name or maker.
- The complete state of a VST3 is saved in the project, copied with **Copy / Paste** and kept for a restart after a crash. Undo covers its knobs, not a whole preset change.
- A plugin with a sidechain input gets it from the right-click menu of its slot.
- A project with a VST3 that is missing on this computer still opens: the slot is red, and its settings stay in the project.
- The star at the end of a row makes a plugin, built-in or VST3, a favourite, at once and for good: it is written to `default.favourites` next to the program. Favourites are on top of the list, so they get the first number keys and the others move down.

## Toolbar

| Control | What it does |
|---|---|
| **Play / Pause** | Also **Space**. Space twice quickly: stop and jump back to where you last put the playhead by hand. |
| **Stop** | Click: back to where you last placed the playhead. Double-click: to the loop start or the start of the song. |
| **Rec** | Records the input. See [Recording](#recording). |
| Time display | Bar.beat and minutes:seconds. **PDC** next to it is the total latency compensation. |
| **Move (V), Cut (C), Select (S)** | Playlist tools. |
| **+ / -** | Zoom (also Ctrl + mouse wheel). |
| **BPM** | Drag for 1 BPM steps, Ctrl / Shift / right-drag for 0.01, mouse wheel for 1 (Ctrl: 0.1), double-click to type. |
| **Metro** + knob | Heard on the speakers only, never recorded. |
| **+ Artist** | Adds an artist. |
| **Import** | Loads audio files, each onto a sub-track of **Beat** of its own; drag them to any other row from there. If Beat is empty they start at the beginning, otherwise at the playhead. To put a file straight on another row, drop it there. |
| **Open / Save** | See [Projects](#projects). |
| **Export** | See [Exporting](#exporting). |
| Arrows | Undo and redo. |
| **Listen** | Your listening volume. Never changes what is recorded or exported. |
| **Audio** | Input and output device, sample rate, buffer size. When the sample rate changes, playback stops and the whole project is converted to it: recordings, positions, loop and undo history. Going back to the old rate brings back the original samples. |
| **Skin** | See [Skins](#skins). |

## Projects

- **Save** (Ctrl+S) writes one `.esmera` file with everything in it: audio, clips, sub-tracks, plugins and their settings, volumes, tempo, loop and the Listen volume. **Ctrl+Shift+S** saves under another name.
- **New** (Ctrl+N) starts an empty project. If the current one has a file, it is saved into it first, without asking. If it was never saved, it is gone. The Listen volume goes back to 0 dB. The new project has no file until you save it.
- **Open** (Ctrl+O), or drop a `.esmera` file on the window. If the project has a loop, the playhead stands at its start.
- Audio is stored as 32-bit float, so nothing is lost. The file is an ordinary zip with WAVs inside: rename it to `.zip` and you can take the recordings out without Esmera.
- A save is written next to the old file first and replaces it only when it is complete, so a failed save never damages the project.
- **New**, opening another project and closing the program never ask anything. A project that has a file is saved into it first. A session you never saved is gone, so press **Save** once if you want to keep it.
- If saving fails (full disk, more than 4 GB of audio, a folder that cannot be written to), a window says so, and nothing is closed until you decide.
- **One file.** A project holds all its audio, so that one file is all you send to a friend.
- **Raw takes.** In a saved project every recording is also written as a WAV to the folder `Vocal Recordings` next to the program (without that folder: to `Downloads\Esmera recordings`), just as it came in. The project does not need these files. If a project is ever lost, drop them on a V or D track: each lands where it was recorded. The program never deletes them, so clear the folder yourself now and then. Until the first save nothing is written there; the first save adds the takes you recorded before it, except those you deleted.
- A project with a damaged recording opens without it, and is then saved under a new name.
- Projects of earlier version 2 builds open; their sub-tracks become full sub-tracks.
- Projects made while the program was called Ephemera (`.eph`) open as before.
- A project opened at another sample rate is converted. A project can hold up to 4 GB of audio (about 170 minutes of stereo or twice that of mono at 48 kHz).

## Editing

| Tool | How it works |
|---|---|
| **Move (V)** | Click a clip to select it, drag to move. All selected clips move together, also to other tracks and sub-tracks. Ctrl-click adds or removes a clip. Dragging on empty space draws a selection box. |
| **Cut (C)** | Click a clip to split it. |
| **Select (S)** | Drag a box to select every clip it touches. Ctrl keeps the clips already selected. |

- **Dropped audio files** (WAV, AIFF, FLAC, MP3, OGG) land on the track under the mouse. On an empty track they start at the beginning, otherwise at the mouse.
- **Clip edges:** drag the left or right edge of a clip (Move tool) to shorten it or to open it up again: what was cut away is still there, up to the full length of the recording or the next clip on the row. Snaps to the grid, Alt: free. Selected clips follow together. Edges that cut into the sound get a 1.3 ms ramp so they do not click.
- **Clip gain:** drag the lower edge of a clip up or down (Move tool; a white grip shows under the mouse). The waveform and a dB tag show the result. Ctrl or Shift: fine. Double-click the edge: back to 0 dB. With several clips selected, all of them follow. Range -36 to +24 dB. A cut between two clips with different gain is bridged over 5 ms, so it does not click.
- **Fades:** drag the small white square in the upper left or right corner of a clip (Move tool). Double-click it: no fade. Selected clips follow together.
- **Crossfades:** pull the edge of a clip over its neighbour, or move a clip up to half a second over it. Or select clips that touch and press **X**; X again takes it back. A bigger overlap still goes to a sub-track.
- **Trim** removes silence (below -50 dBFS) and DC offset and moves the track to the start of the timeline. If there are sub-tracks, for example the stems of a beat, all rows are cut by the same amount: the row that sounds first decides how much goes off the front, the one that sounds last how much off the end. So stems stay in time and keep a common start. Single clicks and hiss far below the loudest stem do not count as sound, and the line at the bottom names the row that sounds first. On a single row every clip loses its own silence, and the timing between the clips stays the same. Use it on files that begin with silence; a vocal recorded to the beat would lose its place.
- The grid follows the BPM and snaps to 1/16 notes. Hold **Alt** to place things freely.
- **Ctrl+C** copies the selected clips, **Ctrl+V** pastes them at the mouse cursor, **Ctrl+B** duplicates the selection right after itself, **Delete** removes it, **Ctrl+A** selects everything.
- **Loop:** right-drag on the ruler sets it, right-click clears it.
- **Undo** (Ctrl+Z) and **redo** (Ctrl+Y or Ctrl+Shift+Z) cover clips, recordings, sub-tracks, artists, mutes, solos, volumes, plugins and every knob.

## Automation

The keys are in the corner left of the ruler. It works on tracks, sub-tracks, buses and the master, for the volume, wet / dry and gains of a slot, and every knob of a built-in plugin or VST3.

- **Learn (L):** press it, then move the knob or fader you want to automate, here or in a plugin window. Its row takes it. The movement itself is not written down.
- **Draw (D):** draw with the mouse. What you draw becomes one smooth curve. Right button: erase.
- **Point (P):** click to set a point, drag it. Snaps to the grid, Alt: free. Right button: remove.
- In Draw and Point the name on the left of a row chooses the control, switches its curve off or removes it. Bold entries have a curve.
- The volume curve of the **master** lies behind its last plugin, so a limiter does not pull a fade out up again. A Recorder or a Loudness Meter at the end gets what you hear.
- Curves are saved in the project, covered by undo, and heard in Export. They stay where they are on the timeline when clips are moved.

## Recording

1. Choose your input in **Audio...** if the default one is not right.
2. Press **●** on the track. You hear the input through its plugins.
3. Press **Rec** or **R**. Playback starts from the playhead.
4. Press **Rec** or **R** again, or **Stop**, to finish.

**Loop recording:** set a loop (right-drag on the ruler) and record. Every pass becomes a take of its own: the first on the row, the next ones on sub-tracks. All of them play afterwards; use **S** or **M** on the sub-tracks to pick. The takes can be pulled open at their edges, also beyond the loop.

If no track is armed, **Rec** uses the selected one. The take is moved back by the latency compensation and your audio device's latency, so it lands on the beat you sang to.

When you stop, the new take and its row are selected and nothing else is: press Delete to throw a bad take away at once.

## Skins

**Skin** opens twelve sliders that change the look of the whole program and all plugin windows at once:

- the finished picture: **Brightness, Contrast, Gamma, Saturation, Warmth**;
- the parts: **Accent colour, Track colours, Gloss, Gradient length, Shadows, Texture, Hairlines**.

Double-click a slider to reset it. **Save as default** writes `default.skin` into the folder of `Esmera.exe`. If that file is there, the program starts with it; without it, it starts with the built-in look, which is also what **Reset** brings back. **Save as...** and **Load...** keep and open other skins. A skin is a small text file.

## Sidechain

The Compressor, Gate / Expander and Parametric EQ have a **Sidechain** box. Pick any track or bus and its signal (after its plugins and fader) drives the detector, while the plugin still processes its own track. In the Parametric EQ it applies to the dynamic bands whose **Ext SC** button is on. The sidechain is latency compensated.

## Latency compensation

Some plugins delay the sound: the Denoiser (about 21 ms), the Live Tuner (about 3.8 ms), the Limiter (its lookahead). Esmera compensates automatically:

- Every plugin reports its delay, and the DAW adds them up.
- Every path to the master (tracks, buses, chains of buses, master inserts) is delayed so all of them line up with the slowest one. Example: three tracks whose plugins add 100 ms, 200 ms and 0 ms get 100 ms, nothing and 200 ms added, so all three arrive together. Wet / Dry inside a slot is aligned too, so blending a delayed plugin never sounds like a flanger.
- A plugin with **Wet / Dry at 0** is bypassed: it is not run at all and adds no latency.
- The toolbar shows the total delay (for example **PDC 100.0 ms**). The playhead and the metronome follow what you actually hear.
- **Recording is compensated too.** Because everything you hear is late by that amount (plus your audio interface's own latency), you perform late against the timeline. When you stop, the take is moved back by exactly that amount, so it lands on the beat you played to.

## The look

Esmera is styled like studio hardware, not like a flat app:

- **Materials.** Brushed and polished metal (the toolbar, track headers, buttons, many plugin panels), bead-blasted satin metal, wrinkle and hammertone paint, smooth plastic, soft-touch rubber, and a little walnut on the Channel EQ. Each stock plugin has its own panel finish.
- **Knobs.** Steel knurled skirts with soft-touch rubber caps, glossy black or coloured plastic caps, and machined aluminium for the big knobs, each with a printed scale and a lit arc that shows the value.
- **Displays.** Recessed glass screens for graphs, segment digits for time, BPM and loudness, LED meters for levels.
- **Light.** Reflections on metal come from a few fixed "lamps", so neighbouring parts share the same highlight. Shadows and gradients are short and quiet; crisp hairlines and square frames give the rounded controls something straight to sit against.
- **Colours.** Cool glossy steel, violet lamps and displays, a violet master, and a strong colour for every artist. All of it can be changed in **Skin**.
- **Performance.** Textures, panels, display backgrounds and knob bodies are rendered once (at your screen's scaling) and then only copied. While playing, only the thin strip around the playhead is redrawn, not the whole playlist. The audio clips in the playlist are kept flat and simple on purpose.
- **Icon.** An amber letter E on graphite. The Esmera logo sits in the bottom right corner of the window.

## Stock plugins

Every window the program opens belongs to the main window: it stays above it, minimizes together with it, and closing it returns the focus to the main window. The processors add no saturation, and the dynamics use a peak-hold detector, so their gain stays steady on low notes. Measured with a sine at 50 Hz and 1 kHz, at the defaults and while working, distortion plus noise of the Compressor and Gate / Expander stays below -140 dB, and so does the Limiter with a release of 100 ms or more. With its default release of 1 ms it is made for loudness and distorts when pushed. Knobs: drag up/down, double-click resets. Wet / Dry of any plugin is in the right-click menu of its slot.

| Plugin | What it does |
|---|---|
| **Parametric EQ** | Graphical parametric EQ with up to 12 bands: Bell, Low/High shelf and Low/High cut (24 dB/oct, can be set to 12 or 48), Notch, Band pass. Per-band Stereo / Mid / Side, **Dynamic** mode (the band moves with the signal and the curve shows it) with per-band **Dyn thresh**, **Dyn range**, **Dyn attack** (0.1 to 200 ms) and **Dyn release** (5 to 2000 ms), both at their fastest by default, **Sidechain** box at the top plus a per-band **Ext SC** button (on by default, shown for dynamic bands): dynamic bands with Ext SC on react to the chosen track instead of their own signal, for example a dip around 2 to 4 kHz in the guitars only while the vocal sings; band **Solo**, **Bypass**, pre/post spectrum analyzer. Double-click the graph to add a band; where you click decides its type: below 50 Hz low cut, 50 to 200 Hz low shelf, 200 Hz to 5 kHz bell, 5 to 16 kHz high shelf, above 16 kHz high cut (change it with **Type**). Then drag to move it, mouse wheel for Q, right-click to delete. Under the graph, the selected band's main controls sit in the first row; the second row holds Dyn attack / release, the band buttons (Dynamic, Ext SC, Solo, Bypass, Delete band) and In / Out gain and Wet / Dry. The analyzer is drawn as a smooth curve. |
| **Channel EQ** | Four-band channel-strip EQ with 24 dB/oct filters and shelves: **HP** (16-350 Hz) and **LP** (1-20 kHz) filters with a **Filters** on/off button (at the ends of their ranges, 16 Hz and 20 kHz, they are off), **LF** shelf (30-450 Hz, **Bell** button turns it into a bell), **LMF** bell (0.2-2.5 kHz) and **HMF** bell (0.6-7 kHz) with Q, **HF** shelf (1.5-16 kHz, **Bell** button), In / Out gain and an **IN** button. While you hold a band's frequency knob, that band is soloed so you hear exactly what you are picking. |
| **Low / High Cut** | Two knobs: **Low cut** (20 Hz to 1 kHz) and **High cut** (1 to 20 kHz), both 24 dB/oct. At the ends of their ranges (20 Hz and 20 kHz) the filters are off. |
| **Compressor** | Two tall faders and two presets. **COMPRESS** sets the threshold, with the input level beside it and a mark at the threshold; pull it down for more compression. **GAIN** sets the output level, with its meter. The **REDUCTION** meter in the middle hangs down as the compressor works, and its display holds the peak. **TRACK** is ratio 4:1, **MASTER** is 2:1. The **gear** opens the full panel: level history, transfer curve, Threshold, Ratio, Attack, Release, Knee, Makeup, gains and Wet / Dry. Press it again to return to the faders: what you set there stays, for this compressor in this project only. The small figures at the bottom right show the attack and release in use. A new compressor always starts with attack 0.1 ms, release 5 ms, soft knee 6 dB. Ctrl or Shift while dragging: fine. Defaults: Track, threshold -18 dB, gain 6.9 dB. **Sidechain** box: let another track drive it. |
| **Loudness Meter** | Measures loudness wherever you put it and passes the audio through unchanged: long-term (integrated) and short-term LUFS, momentary, and dynamic range (LRA), to EBU R128 / ITU-R BS.1770. Keeps measuring with its window closed; **Reset** starts over. Put it last on the master to see what you will export. |
| **Limiter** | Lookahead brickwall limiter. The display shows input and output history, a separate gain reduction strip, a draggable output level line, and In / Out / GR meters with peak hold (double-click the graph to reset them). Gain, Output level (ceiling), Lookahead, Release. **Release** (1 ms by default) also sets how loud it can get: at 100 ms and more it stays clean on low notes; the shorter, the louder and the more distorted, first in the bass. When more Gain no longer raises the loudness, shorten the release. |
| **Gate / Expander** | The same panel as the Compressor. **GATE** sets the threshold: everything below it is turned down; the input level is beside it. **RANGE** sets how far it may be turned down, with the output level beside it. **REDUCTION** shows how much is being taken away. **GATE** is ratio 4:1, **SOFT** is 2:1. The **gear** opens the full panel: level history, transfer curve, Threshold, Ratio, Range, Attack, Release, gains and Wet / Dry. **Sidechain** box: open the gate from another track (for example, a kick-triggered gate on a pad). |
| **De-esser** | Soft split-band de-esser. Everything above the chosen frequency becomes a dynamic band that is turned down only when sibilance hits. Modes: **Split band**, **Wide** (turns the whole signal down), **Listen** (hear the sidechain band). Drag the frequency on the graph, drag the threshold on the level meter. Defaults: Split band, 2 kHz, Threshold -32 dB, Ratio 3:1, Max reduction 24 dB. |
| **Denoiser** | Real-time spectral noise reduction with no AI or neural networks (an OM-LSA estimator: optimally modified log-spectral amplitude with speech presence probability). It learns the noise in every one of 513 frequency bins and decides, bin by bin and moment by moment, how likely it is that the voice is there. That is the difference from a gate: noise is removed also *while* the voice plays, in the bins between its harmonics, while the bins that carry the voice keep their level and tone. In the pauses everything goes down to Range. 6 **Bias** faders (how much the noise estimate is raised per band: more = cleaner but harder on quiet details) and 6 **Range** faders (maximum reduction, down to -48 dB). The diamond handles left of each row move all six bands together. The mouse wheel moves a fader (or, over a diamond handle, all six) in 0.5 dB steps. The green bars show how much noise is being removed right now. **AUTO** keeps learning the noise while playing (off freezes the learned profile), **SLOW** adapts slowly for steady hiss. Knobs: **Ratio** (how strictly uncertain bins are treated as noise: 1-2 gentle, higher harder), **Hysteresis** (once the signal has opened up, pauses are recognised a little later, so word endings are not clipped), **Voice protect** (how much the bins that carry the voice are spared), **Attack** and **Release** (how fast the reduction lets go when the voice starts and comes back after it), **St.link**. The six bands always cover the whole spectrum (20 Hz to 20 kHz). Defaults: Bias +1 dB, Range -48 dB, Ratio 10, Hysteresis 100%, Voice protect 90%, Attack 0.1 ms, Release 2 ms, St.link 0%. Adds about 21 ms of latency. Measured against a carefully tuned gate on a voice in noise: the gate leaves the noise under the voice untouched (and loses 1-2 dB there in loud noise), the Denoiser improves the voice-to-noise ratio under the voice by 3 to 8 dB and takes the pauses down 20 to 35 dB further. |
| **Live Tuner** | Real-time pitch correction (A4 = 440 Hz by default) with about **3.8 ms** of latency, built for live use and tracking. **Key** (C to B) and **Scale** (Chromatic, Major, Minor, Harmonic minor, Melodic minor, Dorian, Phrygian, Lydian, Mixolydian, Major pentatonic, Minor pentatonic, Blues): the voice is pulled only to notes of that scale; a sung note outside it goes to the nearest note that is in it. Chromatic (the default) uses every semitone. **Detune** moves the whole note grid smoothly by up to one semitone up or down, for beats that aren't tuned to A4 = 440 Hz (for example 432 Hz). Under it the tuner shows every conversion at once: A4 in Hz, cents, semitones, the frequency ratio and how many Hz above or below 440. You can also type the value: cents (`-31.8`), semitones (`-0.3 st`) or just the A4 frequency (`432`). Double-click returns to 440 Hz. Two main knobs. **Speed**: how fast the pitch is pulled to the nearest note of the scale, from a slow, gentle glide (about 0.8 s) to an instant, hard snap. **Naturalness**: what gets corrected. At 0% the exact pitch at every moment is corrected, so vibrato and small wobbles are flattened (robotic). At 100% only the centre of the note is corrected, so vibrato and natural inflection pass through while the note still lands in tune. Fast + 0% = hard robotic effect; slow + 100% = transparent tuning. Correction is always active (there is no hidden mode that switches it off by distance to the note). Breaths, noise and consonants are recognised as unpitched and pass through untouched. A display shows the target note, how far off you sing and how much is being corrected. |
| **Reverb** | Algorithmic reverb: Size, Damping, Width, Pre-delay, Mix. |
| **Delay** | Stereo delay with Feedback, Tone, Mix, **Ping-pong** and **Sync to BPM** (1/1 to 1/16, dotted and triplet values; 1/8 by default). Choose **Off** to set the time in milliseconds. |
| **Space** | Reverb and delay in one. **Reverb** and **Delay** amount knobs, **Dry** level, **Time** (reverb decay in seconds, drag the box), **Rate** (delay synced to the BPM, 1/1 to 1/16 including dotted and triplet) with **Ping-pong**, **VRB DUCK** and **DLY DUCK** (turn the reverb or delay down while the dry signal plays, so the vocal stays clear), and a **tone slider** under it (left darker, right brighter) for both effects. **Low cut** (20 Hz to 1 kHz) and **High cut** (1 to 20 kHz) filter only the reverb and delay, never the dry signal; at the ends of their ranges they are off. In / Duck / Out meters for each effect, In / Out gain. The Space knobs turn finer than the others: a longer drag covers the full range, and each mouse wheel notch moves 1%. |
| **Stereo FX** | One-knob stereo effects. Pick a mode with the arrows, then turn the big **SFX** knob: **Pitch Widener** (left a little higher, right a little lower, for width), **Chorus** (three voices across the stereo field), **Mega Mod** (deep stereo flanging with slow auto-pan), **Phaser** (6-stage stereo phaser), **Unison** (four detuned voices). The left and right sides are modulated as mirror images, so the effect is wide but never leans to one side. SFX is at 1.00 by default. In / Out gain and meters. |
| **Stereo Widener** | Mid/side width control. |
| **Recorder** | Records whatever reaches its slot to a WAV file. See below. |

## Exporting

**Export** (Ctrl+E) asks for a name and writes a 24-bit WAV, faster than playing it. With a loop set it is exactly the loop, otherwise the whole song with the last echo. Mute, solo and automation count; Listen and the metronome do not. If the mix is louder than a file can hold, all of it is turned down, nothing is clipped.

### Recorder

The **Recorder** is a plugin that records whatever reaches its slot while you listen:

1. Put **Recorder** in the last used insert slot of the **Master** row.
2. Press **Record** in the Recorder, then **Play** the part of the song you want.
3. Press **Stop** in the Recorder.
4. The Recorder trims the silence at the start and end (below -60 dBFS, keeping 2 ms before the first sound and 50 ms after the last one so reverb tails are not cut), then asks where to save the 24-bit WAV. Cancel discards the take.

The take is written to a temporary file while recording and deleted as soon as you stop. The metronome and the **Listen** knob never affect it.

The Recorder can also sit on a single track or a bus to record just that part of the mix.

## Keyboard and mouse shortcuts

| Key | Action |
|---|---|
| Space | Play / Pause |
| Space twice quickly | Stop and jump back to where you last placed the playhead |
| Home | Go to the start |
| R | Record / stop recording |
| V / C / S | Move / Cut / Select tool |
| L / D / P | Automation: Learn, Draw, Point |
| X | Crossfade the selected clips with the ones they touch, again: undo that |
| Ctrl+E | Export |
| Ctrl+S, Ctrl+Shift+S | Save, save as |
| Ctrl+N | New project |
| Ctrl+O | Open |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+C, Ctrl+V, Ctrl+B | Copy, paste at the mouse, duplicate |
| Ctrl+A | Select all clips |
| Delete, Backspace | Delete the selected clips |
| Alt (while dragging) | No grid snap |
| Right-drag on the ruler | Set a loop (right-click clears it) |
| Up / Down | Listening volume, 1 dB per step |
| Shift + Up / Down | Move the selected clips to the next track or sub-track where they fit |
| Left / Right | Scroll the playlist |
| + / - | Zoom in / out |
| 1 to 9 | Select a track, counted from the top without sub-tracks (1 Beat, 2 V1, 3 D1, 4 V2 ...); the number is shown on the header |
| 0 | Select the master |
| Enter | Open the plugin chooser for the first empty slot of the selected row |
| Shift+1 to Shift+0 | Open the plugin in insert 1 to 10 of the selected row, or close its window if it is open (an empty slot does nothing) |
| Shift + the same digit twice, quickly (within 0.2 s) | Replace the plugin in that insert: let go of Shift, then press the number of the new plugin, which takes the slot. Exactly one plugin is replaced; extra presses in haste are ignored (Ctrl+Z brings the old one back) |
| Enter twice | Put all plugin windows away to see the playlist (the plugins keep working); twice again brings them back to the same places |
| Shift+C, Shift+V | Copy the plugin chain of the selected row, paste it to the selected row |
| Shift+R | Reset the selected row: no plugins, fader at 0 dB, no mute or solo |
| Mouse button 4 / 5 (side buttons) | Threshold of the selected plugin up / down, 1 dB per press (Ctrl or Shift: 0.2 dB); hold to keep going. The selected plugin is the one whose window was in front last. Limiter: moves the gain; Denoiser: the bias of all bands; Parametric EQ: the threshold of all dynamic bands |
| M | Monitoring of the selected V, D or sub-track on / off |
| 1 to 0, Shift+1 to 6 | In the plugin chooser: insert that plugin |
| Ctrl + mouse wheel | Zoom around the mouse |
| Double-click a knob or fader | Reset it |

The keyboard always works as a US English one, whatever layout is chosen in Windows: every key is read by its place, also when you type into the text boxes of the program. Only the file dialogs use your own layout. All keys work while a plugin window is in front, too.

## Requirements

- Windows 10 or 11, 64-bit. Any audio device that works with Windows Audio.

## Known limitations

- Input monitoring goes through the latency compensation, so plugins with latency (Denoiser, Live Tuner) make it late. Bypass them while recording if that bothers you.
- Audio is held in memory, so very long sessions use a lot of RAM.
- Only 64-bit VST3 effects: no VST2, no CLAP, no instruments.

## Building from source

C++17 with [JUCE](https://juce.com) 7.0.12 plus small changes, for the skin colours, for quick key combinations, for the picture on older Wine (`screen-clock.patch`) and for VST3 containers: apply `juce-patches/skin-grading.patch` and `juce-patches/key-modifiers.patch` inside the JUCE folder, and copy `juce_VST3PluginFormat.cpp` and `.h` from there over the ones in `modules/juce_audio_processors/format_types`. Put JUCE in a `JUCE` folder next to `CMakeLists.txt`. Cross-compiling from Linux uses MinGW (`x86_64-w64-mingw32-g++-posix`) and links statically.

```
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

| File | Contents |
|---|---|
| `App.cpp` | Main window, playlist, headers, plugin chooser, toolbar |
| `zs_engine.h` | Audio engine, routing, sub-tracks, latency compensation, undo history |
| `zs_project.h` | Saving and opening projects |
| `zs_stock.h`, `zs_stock2.h` | Plugin DSP |
| `zs_plugui.h`, `zs_plugui2.h` | Plugin windows |
| `zs_loud.h` | Loudness measurement and the Loudness Meter |
| `zs_denoise.h`, `zs_tune.h` | Denoiser and Live Tuner engines |
| `zs_skin.h` | The look: materials, keys, displays, meters, logo, skins |
| `zs_common.h` | Shared types: parameters, filters |
| `zs_auto.h` | Automation curves |
| `math/` | Fast exp, log, pow, sin and cos from musl (MIT): the ones of MinGW are 6 to 18 times slower |
| `zs_trim.h` | Trim |
| `zs_remote.h` | VST3 plugins in processes of their own, and the scan |
| `shm.cpp`, `shm.h` | Shared memory and events between the processes |
| `zs_win.cpp`, `zs_win.h` | Window ownership and focus on Windows |
| `fonts/`, `icon/` | Embedded typeface and program icon |

## License

This project uses JUCE under the GPLv3, so Esmera is distributed under the GNU General Public License v3.

The interface typeface is TeX Gyre Heros (regular, bold and condensed), embedded in the program as a subset under the GUST Font License. The embedded copies are renamed "ZS Heros" as the license asks for modified versions; the original license notice is in `fonts/README-TeX-Gyre-Heros.txt`.
