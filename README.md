<!--
SPDX-FileCopyrightText: 2026 griggsbd
SPDX-License-Identifier: GPL-2.0-or-later
-->

# shadPS4 for NHL 19

> [!NOTE]
> This is the **`nhl19-kravickas`** branch, a test build: the NHL 19 fixes moved onto
> [Kravickas's NHL19-Build](https://github.com/Kravickas/shadPS4/tree/NHL19-Build) from November 26, 2026. The
> setup is the same as for the `nhl19` build described below, plus one setting. See
> [This branch](#this-branch) for what differs.

A fork of the [shadPS4](https://github.com/shadps4-emu/shadPS4) PlayStation 4 emulator with fixes and tuning
for **NHL 19**, plus a ready-made game config and resolution patch that run it in PS4 Pro mode at 4K and 90 fps.

With this build, config and patch, NHL 19:

- renders gameplay, instead of a black screen
- draws the rink at 4K, instead of the game's own 1920 × 1080
- draws the goal nets as nets, not solid sheets
- doesn't crash with "Out of order flip IRQ"
- has steady frame pacing, without judder or shaking jerseys
- runs at 90 fps in gameplay, menus, stoppages and replays

> [!IMPORTANT]
> You need your own copy of NHL 19 dumped from your PS4: **CUSA11126** (North America) with **update 1.60**.
> This project doesn't include or link to game files.

**[⬇ Download the latest build](https://github.com/griggsbd/shadPS4-NHL19/releases/latest)**

## Contents

- [Performance](#performance)
- [What you need](#what-you-need)
- [Setup](#setup)
- [The config, setting by setting](#the-config-setting-by-setting)
- [Adjusting for your PC and screen](#adjusting-for-your-pc-and-screen)
- [Puck Peak Overtime](#puck-peak-overtime)
- [Troubleshooting](#troubleshooting)
- [What was changed and why](#what-was-changed-and-why)
- [Building from source](#building-from-source)
- [Credits and license](#credits-and-license)

## Performance

Tested on Windows 11 with a Ryzen 7 7700X, a Radeon RX 9070 XT, 32 GB of RAM and a 2560×1440 180 Hz monitor,
using the config in this repository.

| Scene | Frame rate |
|---|---|
| Gameplay | 90 fps most of the time, 86 fps on average over a full period. The busiest moments dip into the 70s and 80s. |
| Menus, stoppages and replays | 90 fps |
| Crowd close-ups and the pregame intro | 30 to 47 fps |

The crowd shots and the intro make about 3,800 draw calls per frame, compared with about 1,500 in gameplay. Those
scenes are limited by how fast the emulator processes each draw, which none of these changes touch.

These numbers were measured before the 4K patch was added. It gives the graphics card about four times as many
pixels to draw.

## What you need

- **Windows 10 or 11, 64-bit.** The code also builds for Linux and macOS, but only Windows was tested.
- **A fast CPU and GPU.** The emulator leans hard on one CPU core, and 4K Pro mode needs a strong graphics card.
  The 4K patch also takes about 3.5 GB more RAM.
- **A screen that suits the frame rate.** The config aims for 90 fps, which looks even on 90 Hz and 180 Hz screens
  and on any screen with variable refresh (FreeSync or G-Sync). For other screens or a slower PC, pick a different
  rate as described in [Frame rate](#frame-rate). With variable refresh you can also unlock the frame rate.
- **Your NHL 19 dump**, CUSA11126, update 1.60. The update can be merged into the game folder or sit next to
  it as `CUSA11126-UPDATE`. The game folder is the one that contains `eboot.bin` and `sce_sys`.

No PS4 firmware modules or system fonts were needed in testing.

## Setup

### 1. Get the build

Download the [latest release](https://github.com/griggsbd/shadPS4-NHL19/releases/latest) and unzip
`shadPS4.exe` into a folder of its own, for example `C:\Games\shadPS4-NHL19\`.

This is the emulator itself, without a game list or settings window. You start the game with a command or a
desktop shortcut (step 6). If you use the shadPS4 QtLauncher, you can run this build from it instead: open its
**Version Manager**, add this `shadPS4.exe` as a local version and select it.

### 2. Put the game somewhere

For example `C:\Games\PS4\CUSA11126\`.

### 3. Run it once

Open PowerShell in the build's folder (in File Explorer, type `powershell` in that folder's address bar and press
Enter) and start the game, using your own game path:

```powershell
.\shadPS4.exe --game "C:\Games\PS4\CUSA11126\eboot.bin"
```

Close it once the game is running. The first run creates shadPS4's settings folder, `%APPDATA%\shadPS4`, with
`config.json` inside. To open it, paste `%APPDATA%\shadPS4` into File Explorer's address bar.

### 4. Add the NHL 19 config

Download [`nhl19/CUSA11126.json`](nhl19/CUSA11126.json) from this repository (open it and use **Download raw
file**) and put it in `%APPDATA%\shadPS4\custom_configs\`. Create the `custom_configs` folder if it isn't there.

Then set the resolution the game renders at. This setting only exists in the global `config.json`, so it applies
to every game you run from that settings folder. Open `%APPDATA%\shadPS4\config.json` in Notepad, find the
`"GPU"` section and set:

```json
"internal_screen_height": 2160,
"internal_screen_width": 3840,
```

The two lines may not sit next to each other in the file. Make sure the width gets 3840. Edit the file while
shadPS4 is closed.

`CUSA11126.json` holds the settings that make the game run well. Each one is explained
[below](#the-config-setting-by-setting). If your screen or PC differs from the test PC, also change
`vblank_frequency` in it as described in [Frame rate](#frame-rate).

### 5. Add the 4K patch

The resolution in `config.json` sets the size of the picture the game sends to the screen. The game still draws
the rink at its own 1920 × 1080 and scales it up to fill that picture. A resolution patch by Kravickas, from
shadPS4's patch repository, makes it draw the rink at 3840 × 2160.

1. Create the folder `%APPDATA%\shadPS4\patches\shadPS4-NHL19\`.
2. Download [`NHL19.xml`](nhl19/patches/shadPS4-NHL19/NHL19.xml) and
   [`files.json`](nhl19/patches/shadPS4-NHL19/files.json) from this repository into it.

`files.json` tells shadPS4 which game the patch is for. The patch needs the extra memory that
`CUSA11126.json` from step 4 already sets (`extra_dmem_in_mbytes`). shadPS4 loads the patch when you start it
directly, with the command from step 3 or the shortcut from step 6. QtLauncher applies patches its own way and may
not load this one. For other resolutions, see [Resolution](#resolution).

### 6. Play

Start the game the same way as in step 3. For a desktop shortcut with the NHL 19 icon instead:

1. Download [`nhl19/make-nhl19-shortcut.ps1`](nhl19/make-nhl19-shortcut.ps1).
2. Open it in Notepad and set the two paths at the top: where `shadPS4.exe` is and where your game folder is.
3. Open PowerShell in the folder where you saved it and run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\make-nhl19-shortcut.ps1
   ```

The first launch stutters for a while as shaders compile. Later launches load them from the cache.

Press **F10** in game to show shadPS4's frame-rate counter.

### 7. Check that the config and patch are used

Open `%APPDATA%\shadPS4\log\shad_log.txt` after a launch. Near the top you should see:

```
Game-specific config used: true
GPU readbacksMode: 2
GPU vblankFrequency: 90
GPU frameOverlap: true
GPU ignoreFlipRate: true
GPU flipQueueDepth: 2
```

If `frameOverlap`, `ignoreFlipRate` and `flipQueueDepth` are missing, you're running a different shadPS4 build.

A little further down, the patch shows up as seven lines that start with
`Applied patch: Resolution 3840x2160 (16:9)`, and the extra memory as `extraDmemInMbytes is 3500 MB!`.

## The config, setting by setting

Settings marked **this build** only exist in this fork. Other shadPS4 builds ignore them.

| Setting | Value | What it does |
|---|---|---|
| `extra_dmem_in_mbytes` | `3500` | Gives the emulated PS4 3.5 GB more memory. The 4K patch needs it, because it doubles one of the game's video memory allocations. It takes about 3.5 GB more of your PC's RAM, so without the patch, set it to 0. |
| `neo_mode` | `true` | PS4 Pro mode. The game uses its Pro renderer and sends a picture at the resolution set in `config.json` (4K above). |
| `readbacks_mode` | `2` | Precise GPU readbacks. NHL 19 reads data back from the GPU about a dozen times every frame. Without this, gameplay renders black. |
| `readback_linear_images_enabled` | `true` | Also reads back images the GPU wrote in a linear layout. On in all testing; the game wasn't tested without it. |
| `vblank_frequency` | `90` | The refresh rate of the emulated PS4 display, which sets the game's frame rate. 90 suits the test PC. See [Frame rate](#frame-rate) for other values. |
| `flip_queue_depth` | `2` | **This build.** Lets two finished frames wait for the screen instead of one, so a late frame doesn't cost a whole refresh. Adds about one frame (11 ms at 90 fps) of input delay. [Details](#4-dips-from-90-and-45-fps-stoppages-flip-queue-frame-overlap-and-flip-rate). |
| `frame_overlap` | `true` | **This build.** Lets the game start its next frame while the emulator is still processing the current one. Works together with `flip_queue_depth`. |
| `ignore_flip_rate` | `true` | **This build.** NHL 19 asks for half-rate output (30 fps on a PS4, 45 here) in menus, stoppages and replays. This ignores the request so those run at 90 too. Replays still play at normal speed. |
| `submit_draw_interval` | `-1` | **On this branch,** Kravickas's automatic submits: recorded work goes to the graphics card early when it writes memory the game reads back every frame, so it can be downloaded before the game needs it, and otherwise when the card has run out of work, at the latest every 2000 draws. The other branches use `200`, which sends the work every 200 draws, and read -1 as no submits inside a frame. |
| `full_screen`, `full_screen_mode` | `true`, `"Fullscreen"` | Exclusive fullscreen. A matter of taste. |
| `pipeline_cache_enabled` | `true` | Saves compiled shaders to disk, so later launches don't stutter while compiling them. |
| `sync` (under `Log`) | `false` | Writes the log from a background thread instead of making the emulator wait for each line. If you report a crash, set it to `true` first so the last lines reach the log. |

The test PC also had these global settings in `config.json`: `"present_mode": "Immediate"` and
`"fsr_enabled": true`. The default present mode wasn't tested with this setup.

> [!NOTE]
> Changing NHL 19's per-game settings in QtLauncher can rewrite `CUSA11126.json` without the three settings this
> build adds. If you change them there, check the file afterwards.

## Adjusting for your PC and screen

### Frame rate

`vblank_frequency` sets the refresh rate of the emulated PS4 display, and the game draws at most one frame per
refresh, so it's the frame rate the game aims for. 90 isn't a limit: the setting takes any whole number from 30
up, and 90 is simply what the test PC holds. Pick your value by two rules:

- **Your PC has to hold it almost all the time.** A frame that isn't ready for the next refresh waits for the one
  after, so a rate your PC can't keep up with gives uneven frames, which looks worse than a steady lower rate. The
  limit is mostly single-core CPU speed. On the test PC, typical gameplay takes the emulator about 10 ms per
  frame, so it tops out at roughly 100 fps, and the busiest moments already dip below 90.
- **Your screen has to show it evenly.** With variable refresh (FreeSync or G-Sync) turned on in your graphics
  driver, any value in your screen's range works. Without it, use a value that divides evenly into your refresh
  rate, the highest one your PC holds:

| Screen | Values that work |
|---|---|
| Variable refresh | Anything in its range, such as 75, 90 or 100 |
| 60 Hz | 60 |
| 75 Hz | 75 |
| 120 Hz | 60 or 120 |
| 144 Hz | 72 or 144 |
| 180 Hz | 60, 90 or 180 |
| 240 Hz | 60, 80 or 120 |

NHL 19 played at normal speed at 60 and 90 fps, and it shows menus and replays at 90 instead of its usual 30
without speeding them up, so its game speed doesn't depend on the frame rate. Only 60 and 90 have been tested.
Other rates should behave the same, but if the game ever looks sped up or slowed down, go back to one of those.

#### Unlocked frame rate

With a fixed rate, a frame that misses a refresh waits for the next one. At 90, a scene whose frames take 13 ms
shows at 45 fps, and a scene that misses only some refreshes lands at 60 or 70. On a screen with variable
refresh you can take the frame rate off that grid. Set these in `CUSA11126.json`:

```json
"vblank_frequency": 9999,
"frame_rate_limit": 175,
```

At 9999 the emulated display refreshes so often that each frame is shown as soon as it's done, so that 13 ms scene
shows at about 77 fps. `frame_rate_limit` (**this build**) caps the frames shown per second. Set it a few below
your screen's maximum refresh rate, 175 for a 180 Hz screen, so light scenes like menus stay inside the variable
refresh range instead of tearing above it. This is how Puck Peak Overtime's "Unlocked" frame rate works too (it
sets 9999). Keep `flip_queue_depth` at 2 and `frame_overlap` on.

Unlocked is new in this build and hasn't been through a full game on the test PC yet. Some screens, VA and
mini-LED panels in particular, flicker with variable refresh when the frame rate swings. If yours does, go back
to a fixed rate.

### Resolution

`NHL19.xml` holds three of Kravickas's resolution patches, with 3840 × 2160 turned on. To switch, open it in
Notepad and set `isEnabled="true"` on the one you want and `isEnabled="false"` on the others. Leave the resolution
in `config.json` at 3840 × 2160 with any of them.

| Patch | Pixels drawn, against the game's own | `extra_dmem_in_mbytes` |
|---|---|---|
| `Resolution 2560x1440 (16:9)` | 1.8 times | 3500 |
| `Resolution 3840x2160 (16:9)` (on) | 4 times | 3500 |
| `Resolution 5120x2880 (16:9)` | 7.1 times | 6000 |

Each step up is more work for the graphics card. When the picture is bigger than your screen, shadPS4 scales it
down, which smooths jagged edges: on a 2560 × 1440 screen, 3840 × 2160 draws 2.25 pixels for every pixel shown. To
go back to the game's own 1920 × 1080, set all three to `"false"` and `extra_dmem_in_mbytes` to 0.

### Other settings

| If | Change |
|---|---|
| Your GPU struggles at 4K | Switch the patch to 2560x1440, or turn it off ([Resolution](#resolution)). |
| It's still too slow | Lower the resolution in `config.json` to 1920 × 1080, or set `"neo_mode": false` to use the base PS4 renderer. |
| You notice judder or shaking jerseys | First check that your frame rate suits your PC and screen. If it does, set `"flip_queue_depth": 1`. This brings back the dips from 90, but keeps the pacing fix. |
| You'd rather have menus and replays at the game's own half rate | Set `"ignore_flip_rate": false`. |

## Puck Peak Overtime

This build doesn't need [Puck Peak Overtime](https://github.com/MatusRiedl/nhl19-pc-online-overtime), a PC app
for current rosters and online play. If you use it as well:

- Its **Play NHL 19** button starts its own shadPS4 builds, not this one. Start this one with the shortcut from
  [step 6](#6-play).
- Its **Patch** changes the game for every shadPS4 build, this one included: it adds a game patch in
  `%APPDATA%\shadPS4\patches\Overtime` and its rosters, art and menus in a `CUSA11126-mods` folder next to your
  game folder. **Unpatch**, on its Game patch tab, takes both out.
- It writes its own settings to the same `CUSA11126.json`, for example `vblank_frequency` 9999, so check the file
  after using it.

## Troubleshooting

| Problem | Fix |
|---|---|
| Gameplay is black, menus are fine | The NHL 19 config isn't being used. Check that the file is named exactly `CUSA11126.json` and is in `%APPDATA%\shadPS4\custom_configs\`, then check the log as in [step 7](#7-check-that-the-config-and-patch-are-used). |
| The game closes or crashes while loading, after adding the 4K patch | `extra_dmem_in_mbytes` is missing or too low. It must be at least 3500 (6000 for 5120x2880). |
| The rink doesn't look sharper with the patch | The patch isn't loaded. Check the log for `Applied patch` lines as in [step 7](#7-check-that-the-config-and-patch-are-used), and that both files are in `%APPDATA%\shadPS4\patches\shadPS4-NHL19\`. |
| Goal nets are solid sheets | You're on a shadPS4 build without the alpha to coverage fix. Use this build. |
| Everything renders small or blurry | The resolution in `config.json` is still at its default of 1280 × 720. See [step 4](#4-add-the-nhl-19-config). |
| Judder or shaking jerseys | Make sure your frame rate suits your PC and screen ([Frame rate](#frame-rate)). If it does, set `"flip_queue_depth": 1`. |
| The settings don't change anything | If the folder shadPS4 starts in (normally the one with `shadPS4.exe`) has a `user` folder, shadPS4 keeps its settings there instead of in `%APPDATA%\shadPS4`. Put the files there instead, or rename that folder to switch back. |
| Something else | Look at the end of `%APPDATA%\shadPS4\log\shad_log.txt` and open an issue with the log attached. |

## What was changed and why

### This branch

`nhl19-kravickas` starts from Kravickas's NHL19-Build ("Big D Performance update", November 26, 2026) instead of
shadPS4 from November 3. Kravickas's build spreads the GPU thread's work over helper threads: a lookahead thread
works through the game's command buffers ahead of it and prepares the next draws, a recorder thread records the
Vulkan commands, and a readback thread downloads what the GPU wrote to memory the game reads back every frame as
soon as the GPU has run the write, so the game's threads find it ready instead of faulting on it. Accesses that
fault without touching GPU data are carried out in place instead of triggering a readback. It includes upstream
shadPS4 up to November 23.

This branch's `CUSA11126.json` sets `"submit_draw_interval": -1`, which turns on Kravickas's automatic submits:
work that writes memory the game reads back goes to the graphics card early, so the readback thread can download
it before the game needs it. A fixed number such as 200 turns that off. The other branches read -1 as no submits
inside a frame, so if they share the settings folder with this one, set it back to 200 for them.

On top of it, this branch adds fixes 3, 4 and 5. The rest is already there in another form:

- **Nets (fix 1):** upstream shadPS4's own `DB_ALPHA_TO_MASK` support, by Kravickas (PR #5655), which works out
  the coverage in the shader with the hardware's dither pattern. Fix 1 isn't needed on top of it.
- **"Out of order flip IRQ" (fix 2):** Kravickas's build counts the flips of each buffer still waiting for the
  screen, and clears a buffer's lock only when none are left, which covers the same race. If a flip still arrives
  out of order, it's logged as a warning and shown, as in Overtime Native.
- **Thread priorities (fix 5):** besides the GPU command thread, the present thread and the game's threads, the
  GPU thread's helpers (recorder, lookahead, readback) run above normal priority, so they keep up with the game's
  threads.

Kravickas's build also has his fix for black textures in close-ups.

Five sets of changes to the emulator are in the `nhl19` branch, and the rest comes from the config. Fixes 1 to 4
link to their commits.

### 1. Solid goal nets: alpha to coverage

Commits [`be392d4`](https://github.com/griggsbd/shadPS4-NHL19/commit/be392d48) and
[`e7d6c27`](https://github.com/griggsbd/shadPS4-NHL19/commit/e7d6c276).

NHL 19 draws the netting with *alpha to coverage*: the GPU turns each pixel's transparency into a multisampling
coverage mask, so only the strands of the net are drawn and the gaps are left out. shadPS4 didn't implement the
PS4 register that turns this on (`DB_ALPHA_TO_MASK`), so every pixel of the net came out solid.

The fix reads that register and turns on Vulkan's alpha to coverage when the pixel shader writes an alpha value to
its first render target and that target keeps the alpha channel.

A follow-up fixed the nets turning solid again once the pipeline cache was on. Shaders loaded from the cache didn't
carry the information that decision uses, so it's now saved with them. The cache version was bumped, so old caches
are rebuilt once.

### 2. Crashes: display buffers released too late

Commit [`8a5d34a`](https://github.com/griggsbd/shadPS4-NHL19/commit/8a5d34ad).

When a new frame reached the screen, shadPS4 first told the game (flip status and flip event) and only then
released the display buffer the new frame had replaced. NHL 19 reacts to the flip event right away and claims that
buffer for its next frame, so the late release wiped out the game's claim. When that frame's flip came in, the
emulator stopped on an assertion ("Out of order flip IRQ").

The old buffer is now released before the game can see the flip. If a flip still arrives out of order, it's logged
as a warning and the frame is shown instead of stopping the emulator.

### 3. Judder and shaking jerseys: frame pacing

Commit [`9f3c408`](https://github.com/griggsbd/shadPS4-NHL19/commit/9f3c4085).

NHL 19 watches how many of its frames are still waiting to be shown, and when it sees two, it waits until both are
on screen before going on. shadPS4 let the game queue frames faster than the emulated display showed them, so the
game kept running ahead and then stalling. The uneven frame times showed up as judder, and the jersey cloth shook.

Now the game is held after each frame it submits until the frame before it is on screen, so it never builds up the
backlog that makes it stall. Each frame gets a sequence number, so a late or dropped frame can't throw the pacing
off.

### 4. Dips from 90, and 45 fps stoppages: flip queue, frame overlap and flip rate

Commit [`4ced645`](https://github.com/griggsbd/shadPS4-NHL19/commit/4ced6456). It adds three per-game settings,
all off by default, which the config turns on.

With the pacing fix and `vblank_frequency` at 90, busy moments still slid from 90 toward 60. A profiling build
(the `gpu-prof` branch) broke down where the emulator's GPU command thread spends each frame, and a later one
(`pacing-lab`) recorded every frame: when the game submitted it, what it waited on, and when it reached the screen.
That showed:

- The emulator spends about 5 µs per draw, about 7.5 ms for a typical 1,500-draw gameplay frame, plus up to 2 ms
  waiting on the graphics card when the game reads data back from it.
- In busy scenes, the game and the emulator each spent several milliseconds per frame waiting on each other, and in
  the end on the display. Only one finished frame could wait for the screen, so one late frame cost a whole refresh
  and left the emulator idle.
- NHL 19 itself asks for half-rate output (`sceVideoOutSetFlipRate`) in menus, stoppages and replays.

The three settings:

- **`flip_queue_depth`** sets how many finished frames can wait for the screen. At 2, a late frame is absorbed
  instead of stalling everything. So that NHL 19's own pacing (from fix 3) doesn't kick in early, the game is told
  about one fewer waiting frame than there really is.
- **`frame_overlap`**: by default, after each frame shadPS4 makes the game wait until the emulator has completely
  processed it before accepting any of the next frame. With this on, the emulator's end-of-frame work is queued in
  order behind that frame, and the game can start the next frame right away. The game is still kept no more than
  one frame ahead.
- **`ignore_flip_rate`** ignores the game's half-rate requests, so menus, stoppages and replays run at 90.

Two things were tried first and didn't help on their own. `submit_draw_interval` cut the emulator's waits on the
graphics card from about 2.0 to 1.3 ms per frame, and frame overlap removed the game's wait on the emulator, but in
both cases the time just moved into the pacing wait. Raising `flip_queue_depth` is what fixed it:

| Gameplay on the test PC | Before | After |
|---|---|---|
| Moments with 1,650–1,850 draws per frame | 70–78 fps | 87–88 fps |
| Moments with 1,900–2,200 draws per frame | 61–65 fps | 72–80 fps |
| Average over a period | 80–83 fps | 86 fps |
| Time at a full 90 fps | 42–57% | 67% |
| Time below 75 fps | 21–26% | 10% |

### 5. Unlocked frame rate, and fixes from Overtime Native

Puck Peak Overtime's builds (Overtime Native by Matus Riedl, and Kravickas's NHL 19 build) worked on the same
emulator for the same game. These changes come from them, written for this branch:

- **Unlocked frame rate.** With `vblank_frequency` at 9999, the emulated display refreshes every 0.1 ms. Without a
  new frame, shadPS4 redraws the last one for the FPS counter, a paused game or a closed display on every refresh;
  now it does that at most 60 times a second (from Kravickas's build). New in this build, `frame_rate_limit` caps
  how many frames are shown per second. See [Unlocked frame rate](#unlocked-frame-rate).
- **Textures stay in video memory.** Once shadPS4 used more than a few GB of video memory (3 GB on the test PC's
  16 GB card), which a 4K Pro game always does, its texture collector freed every image unused for 16 frames, a
  fifth of a second at 90 fps. Every texture that left the screen for a moment was freed and uploaded again when
  the camera turned back; a full game's log on the test PC showed hundreds of textures created per minute of
  play. Images now have to be unused for 20 seconds (5 when video memory runs short, 1 when it's nearly full). On
  graphics cards under 8 GB, the collector's marks also move from about 40% of the budget to 70, 85 and 95% of
  the driver's current budget. From Overtime Native, which follows thegh0sts' native NHL 19 port.
- **Thread priorities** (Windows). The emulator's GPU command thread runs at the highest priority, and the
  present thread and the game's Main, Sim, Render and Audio threads above normal. From Overtime Native.
- **Controller polling.** Controllers are read every 4 ms from a thread that sleeps between reads. SDL's timer
  thread, which did it before, spins through the last millisecond before each tick, which cost about an eighth of
  a CPU core. From Overtime Native.
- **A shorter log.** The audio decoder logged three lines each time the game started and stopped a decoder, about
  a dozen times a second and nearly three quarters of a game's log. Those lines are now at Debug level. From
  Overtime Native.

### Fixes in the config and game patch

- **Black gameplay:** `readbacks_mode` 2 (Precise). Every frame, NHL 19's CPU code reads results the GPU wrote,
  and without readbacks it never sees them.
- **4K:** `neo_mode` plus a 3840 × 2160 resolution in `config.json` makes the game send a 4K picture. In Pro mode
  it sizes that picture to the resolution shadPS4 reports for the display, but it still draws the rink at
  1920 × 1080 and scales it up. Kravickas's resolution patch replaces the size the game draws at, and doubles a
  video memory allocation to make room, which is why the config adds 3500 MB of memory.
- **90 fps:** `vblank_frequency` 90 instead of the default 60. NHL 19 keeps normal game speed at 90 fps.

### Branches

`nhl19` is the build to play. `nhl19-native` is a test build of the same fixes on Overtime Native v3, and
`nhl19-kravickas` one on Kravickas's NHL19-Build (see [This branch](#this-branch)). `gpu-prof`, `frame-overlap` and
`pacing-lab` are the diagnostic builds used for the measurements above. They add profiling overhead and `pacing-lab`
writes a large timeline file every session, so don't use them to play. `nets-fix` and `flip-fix` are earlier steps
that `nhl19` already includes. `pacing-diag` logs frame timings, and `flip-pacing` is the pacing fix on top of that
logging; `nhl19` has the same fix without it.

## Building from source

Check out the `nhl19-kravickas` branch and follow shadPS4's [Windows build guide](documents/building-windows.md).
Every push is also built by GitHub Actions. The Windows build is the run's artifact whose name starts with
`shadps4-win64-sdl`.

## Credits and license

- [shadPS4](https://github.com/shadps4-emu/shadPS4), the emulator this fork is based on, by the shadPS4 Emulator
  Project. Its own README and documentation are in the upstream repository.
- The resolution patch (`NHL19.xml`) is by Kravickas, from shadPS4's
  [patch repository](https://github.com/shadps4-emu/ps4_cheats), and is MIT-licensed as part of
  [Puck Peak Overtime](https://github.com/MatusRiedl/nhl19-pc-online-overtime).
- The changes in fix 5 come from [Overtime Native](https://github.com/MatusRiedl/shadPS4) by Matus Riedl and
  [Kravickas's NHL 19 build](https://github.com/Kravickas/shadPS4), both GPL-2.0-or-later.
- NHL 19 fixes and tuning by griggsbd, developed with Claude (Anthropic).

Like shadPS4, this fork is licensed under the GPL-2.0-or-later, except `NHL19.xml`, which is MIT. NHL 19 is
published by Electronic Arts. This project isn't affiliated with EA, the NHL or Sony.
