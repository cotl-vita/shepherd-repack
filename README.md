# Shepherd Repack: play your own Cult of the Lamb on a PS Vita

You own Cult of the Lamb on Steam. This app turns your copy into a version for your PS Vita. It runs on your Mac, works from the files you already have, and has no game files in it.

**[Download for Mac](https://github.com/cotl-vita/shepherd-repack/releases/download/v1.0/Shepherd-Repack-Mac.zip)**, version 1.0, 101 MB  
Checksum (SHA-256): `33427959548e73b1c7a56398d0ebf752a1e51803660eb14afb943123c559972c`

This first version is out so that people can test it. Please [tell us what goes wrong](https://github.com/cotl-vita/shepherd-repack/issues/new?template=problem.yml).

## FPS by area
Real Vita numbers only, with version 1.0. **Areas marked ⚪ haven't been tried on a real Vita with this version yet, so that is where your numbers help most.** [Report your FPS](https://github.com/cotl-vita/shepherd-repack/issues/new?template=fps.yml), also when everything runs fine. [All FPS reports](https://github.com/cotl-vita/shepherd-repack/issues?q=is%3Aissue+label%3Afps)

| Area | Our Vita | Player reports | Status |
|---|---|---|---|
| Title and main menu | **about 16 fps** at 500 MHz, an update will speed it up | none yet | ✅ Works |
| Opening fights | not tested yet | none yet | ⚪ Needs testing |
| Base, early save | **11 to 12 fps** at 444 MHz, **about 14** at 500 MHz | none yet | ✅ Works |
| Base, far-along save | not tested yet | none yet | ⚪ Needs testing |
| Darkwood | **12 to 13 fps** at 444 MHz, pauses at some doors | none yet | ✅ Works |
| Darkwood, one boss fight | **just under 10 fps** at 444 MHz | none yet | ✅ Works |
| Anura | not tested yet | none yet | ⚪ Needs testing |
| Anchordeep | not tested yet | none yet | ⚪ Needs testing |
| Silk Cradle | not tested yet | none yet | ⚪ Needs testing |
| Final fight | not tested yet | none yet | ⚪ Needs testing |
| Smaller places: Pilgrim's Passage, Spore Grotto, Smuggler's Sanctuary, Lonely Shack, Midas's Cave | not tested yet | none yet | ⚪ Needs testing |

✅ Works · 🟡 Plays, with problems · 🔴 Crashes or gets stuck · ⚪ Needs testing

Our Vita is a PS Vita 2000 with 3.65, with all five plugins from the list below and a few others. The game sets 444 MHz by itself. For the 500 MHz numbers, the clock was set higher with a plugin. The table is updated by hand, so a new report takes a while to show up here.

## What you need
- A Mac with Apple silicon (M1 or newer) and macOS 14 or newer. So far it was only tried on one Mac, with macOS 27.
- Cult of the Lamb from Steam, up to date, on the Steam account that bought it
- A PS Vita with custom firmware (HENkaku or Ensō) and VitaShell. Tried on a PS Vita 2000 with 3.65.
- The file `libshacccg.suprx` on the Vita, in `ur0:data`. It is Sony's shader compiler, so we can't give it to you. If you have played other homebrew ports, it is probably there already. The usual way to get it is the free homebrew app ShaRKBR33D: install it with VitaShell, start it once, and it puts the file in the right place.
- 5.5 GB free on the Mac and 2 GB on the Vita's card
- 8 GB of memory in the Mac. It wasn't tried on a Mac with so little yet; the biggest step takes about 4 GB, so close other big programs.
- A USB cable and some time: the conversion took about 25 minutes on a Mac with an M4 Pro, and takes longer on a smaller one. You can keep using your Mac.

## How it works
1. Unpack the download and open the app. It isn't registered with Apple, so the first time macOS says it can't check it. Open System Settings, Privacy & Security, scroll down and click **Open Anyway**. You do this once. The app then finds your game by itself.
2. Open the Steam app and sign in with the account that owns the game. Leave it open while the conversion starts. You never sign in inside Shepherd Repack, and it never asks for a password.
3. Click **Convert**. You can stop at any time and go on later. Your Vita can stay unplugged until step 4.
4. Connect the Vita with VitaShell (START, USB). Then choose one way:
   - Click **Copy to Vita**. The app copies everything and checks every file. This is the way we recommend, and the only one for updates.
   - Or copy it yourself, **the first time only**: click **Copy it myself…** and drag the folders `shepherd` and `shepherd-repack` into the `data` folder on the Vita's card. When the Finder is done, click **Check my copy** in the app. If the Finder asks to replace something, click **Stop** and use **Copy to Vita** instead: "Replace" would delete your saves on the Vita.
5. Eject the Vita. In VitaShell open `ux0:data/shepherd-repack/` and install `CultOfTheLamb.vpk`.

The first start on the Vita takes longer and restarts once: it prepares its graphics.

## Good to know
- This version has the base game, without the paid expansions. On a real Vita we have tried the base, Darkwood and one boss fight so far; the other areas only on a Mac and in an emulator.
- It is slow, and loading takes long. Measured on one Vita with a small, early save: at 444 MHz, 11 to 12 frames a second in the base, about 12 to 13 in most of Darkwood with pauses at some doors, and just under 10 in a boss fight; at 500 MHz, about 14 in the base and about 16 on the title screen. Each big load takes 1 and a half to 2 and a half minutes. That Vita had all five plugins from the list below and a few others. Without them it may be slower: we haven't run the game on a real Vita without them, and we haven't measured what any single one does for the frame rate.
- **Start a new game or use an early save for now.** We don't recommend a save that is far along yet: a big base will probably be much slower, and the Vita's memory gets a lot tighter. This hasn't been measured on a real Vita.
- Updates are small. Keep the app's folder, and it converts and copies only what changed.
- **Saves between Steam and the Vita: not confirmed yet.** Nothing syncs by itself, and Steam Cloud doesn't reach the Vita: you copy each save by hand, with a click each time. The app has buttons for it and backs up both sides first, but we haven't tried it with the real game. Keep your own copy of your saves before you use it.
- Something went wrong? **Report a problem** writes one text file; your name, account and addresses are taken out. If the game crashed on the Vita, save the report before you start the game again. You read it first and put it on our problem page yourself. **Everything on that page is visible to everyone**: your words, the report and your pictures.

## Optional plugins
Recommended, but not required. We don't include or host these plugins; they are other people's work. In an emulator, the game ran the same route without DMR.

- **CapUnlocker** opens the Vita's fourth processor core. The game uses it for loading in the background.
- **DMR** (by GrapheneCt) gives the game up to 16 MB more memory. **Only for firmware 3.65**: don't use it on 3.60, its change would hit the wrong place there.
- **NoPowerLimits** lets a game use the Vita's high-power graphics mode with Wi-Fi on and the screen at full brightness. This game doesn't ask for that mode, so the plugin probably makes no difference here. We haven't measured it.
- **Turbo Storage** makes reading from the card faster: about 11 % in an earlier test on our Vita.
- **PSVshellPlus** lets you set the clocks by hand. You don't need it for this game, which sets 444 MHz by itself.

## What the app does not do
The conversion needs no internet connection. When the app starts, it asks one page for the newest version number of itself; you can switch that off under "Show details". It sends nothing about you or your game, and it changes nothing in your game's folder.

## Open-source parts
Shepherd Repack uses other people's work: GNU binutils (GPL 3), x264 (GPL 2 or later), vitaGL and vitaShaRK (LGPL 3), pthread-embedded (LGPL 2.1), libelf (LGPL), .NET and Mono (MIT), Mono.Cecil (MIT), zstd and lz4 (BSD), Box2D, crunch and zlib (zlib licence), and tools and headers of vitasdk (MIT). The licence texts are inside the app. The sources of all GPL and LGPL parts, with our changes, are in the file `shepherd-repack-sources.tar.gz` next to the download. You may exchange the LGPL parts: they are in the app's folder `kit/parts`, and the app links the Vita program on your own computer.
