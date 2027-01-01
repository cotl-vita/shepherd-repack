# Shepherd Repack: play your own Cult of the Lamb on a PS Vita

You own Cult of the Lamb on Steam. This app turns your copy into a version for your PS Vita. It runs on your own computer, works from files that you own, and has no game files in it.

| Your computer | Download version 1.1 | |
|---|---|---|
| **Mac** with an Apple chip, macOS 14 or newer | [Shepherd-Repack-Mac.zip](https://github.com/cotl-vita/shepherd-repack/releases/download/v1.1/Shepherd-Repack-Mac.zip), 106 MB | Tried on one Mac |
| **Windows** 10 or 11, 64 bit | [Shepherd-Repack-Windows.zip](https://github.com/cotl-vita/shepherd-repack/releases/download/v1.1/Shepherd-Repack-Windows.zip), 111 MB | New: it hasn't run on a real Windows computer yet |
| **Linux**, 64 bit, Intel or AMD | [Shepherd-Repack-Linux.tar.gz](https://github.com/cotl-vita/shepherd-repack/releases/download/v1.1/Shepherd-Repack-Linux.tar.gz), 107 MB | New: it hasn't run on a real Linux computer yet |

Checksums (SHA-256): Mac `bc487f75cd7417550b610331d2ccca54775861e05ebfc59d6dd2104604368ee7`, Windows `5fc4d1498126815a7427ccadd49b9cf21ed03ada66ada73758625efe5aaac791`, Linux `47ba9550460aff91d73e7b1fb7f4affd375162855fd328cbe4722a4e1393577d`

**Version 1.1 works with the game update that Steam sent out on 28 December 2026. Version 1.0 doesn't, so get 1.1.** Let Steam update your game first. If you have converted with 1.0, use the same folder again: your saves on the Vita stay as they are. [What is new](release-notes.md)

This is an early version, out so that people can test it. On Windows and Linux you are one of the first. Please [tell us what goes wrong](https://github.com/cotl-vita/shepherd-repack/issues/new?template=problem.yml), or that all went well.

## FPS by area
Real Vita numbers only. Measured with a test version made from the same code as 1.1, in one automatic run at 444 MHz. Areas marked ⚪ only ran on a Mac and in an emulator so far, so that is where your numbers help most. [Report your FPS](https://github.com/cotl-vita/shepherd-repack/issues/new?template=fps.yml), also when everything runs fine. [All FPS reports](https://github.com/cotl-vita/shepherd-repack/issues?q=is%3Aissue+label%3Afps)

| Area | Our Vita | Player reports | Status |
|---|---|---|---|
| Title and main menu | **about 59 fps** at 444 MHz | none yet | ✅ Works |
| Opening fights | not tested yet | none yet | ⚪ Needs testing |
| Base, early save | **almost 20 fps** (19.6) at 444 MHz | none yet | ✅ Works |
| Base, far-along save | about 10 fps with 27 followers | none yet | ⚪ Needs testing |
| Darkwood | **18 to 19 fps** at 444 MHz between the doors, pauses at some doors | none yet | ✅ Works |
| Darkwood, one boss fight | **about 17 fps** at 444 MHz | none yet | ✅ Works |
| Anura | not tested yet | none yet | ⚪ Needs testing |
| Anchordeep | not tested yet | none yet | ⚪ Needs testing |
| Silk Cradle | not tested yet | none yet | ⚪ Needs testing |
| Final fight | not tested yet | none yet | ⚪ Needs testing |
| Smaller places: Pilgrim's Passage, Spore Grotto, Smuggler's Sanctuary, Lonely Shack, Midas's Cave | not tested yet | none yet | ⚪ Needs testing |

✅ Works · 🟡 Plays, with problems · 🔴 Crashes or gets stuck · ⚪ Needs testing

Our Vita is a PS Vita 2000 with 3.65, with the five plugins listed below and a few others. We haven't tried the game on a real Vita without them; it may be slower. The game sets 444 MHz by itself. The table is updated by hand, so a new report takes a while to show up here.

## What you need
- **A computer** from the table at the top, with 8 GB of memory and 5.5 GB free (Windows and Linux: 10 GB). You don't have to install anything else on it. With only 8 GB of memory it hasn't been tried yet, so close other big programs. Linux means an ordinary one with glibc, such as Debian, Ubuntu, Fedora, Arch or SteamOS, not Alpine.
- **Cult of the Lamb from Steam**, installed, with the update of 28 December 2026 (build 27132732), on the account that bought it.
- **A PS Vita** with custom firmware (HENkaku or Ensō), VitaShell, and 2 GB free on its card. Tried on a PS Vita 2000 with 3.65.
- **The file `libshacccg.suprx`** on the Vita, in `ur0:data`. It is Sony's shader compiler, so we can't give it to you. If you have played other homebrew ports, it is probably there already. The usual way to get it is the free homebrew app ShaRKBR33D: install it with VitaShell and start it once.
- **A USB cable and some time.** The conversion took about 25 minutes on a Mac with an M4 Pro. Most computers will need longer. You can keep using yours meanwhile.

## How it works
1. **Start the app.**
   - **Windows:** right-click the ZIP file, choose **Extract All**, and start `Shepherd Repack.exe` in the new folder. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**: the app has no paid signature. The first page shows Microsoft's terms for .NET, a part of the app, and asks once whether you agree.
   - **Mac:** unpack the ZIP file and open the app. The first time, macOS says it can't check it, because it isn't registered with Apple. Open System Settings, Privacy & Security, scroll down and click **Open Anyway**.
   - **Linux:** unpack it and start `./shepherd-repack`. Everything also works in the terminal: `./shepherd-repack help`.

   On Windows and Linux the app opens as a page in your browser. That page isn't on the internet: only your own computer can open it.
2. **Open Steam** and sign in with the account that owns the game. Leave it open while the conversion starts: the app asks Steam whether the game is yours. It never asks you for a password.
3. **Only on Windows and Linux: get the game's Mac files** (3.7 GB). The Vita version is made from them, and they belong to your copy on Steam. The app opens Steam's console and gives you one line to paste there. Wait until Steam writes "Depot download complete". Your installed game stays as it is; leave it installed. After an update of the game you do this once more.
4. **Click Convert.** You can stop at any time and go on later.
5. **Copy it to the Vita.** Open VitaShell on the Vita, press START, choose USB, and plug in the cable. Click **Copy to Vita**: the app copies everything and checks every file. Then click **Eject Vita**.
6. **Install it.** In VitaShell open `ux0:data/shepherd-repack/` and install `CultOfTheLamb.vpk`.

You would rather copy it yourself? That works **the first time only**: **Copy it myself…** in the app shows you how. If your computer asks whether to replace something, stop: "Replace" would delete your saves on the Vita. Use **Copy to Vita** then.

The first start on the Vita takes longer and restarts once: it prepares its graphics.

## Good to know
- This version has the base game, without the paid expansions.
- It is slower than on a computer (see the table), and each big load takes about 40 seconds to a bit over 1 minute.
- **Start a new game or use an early save for now.** A big base is slower, and the Vita's memory gets a lot tighter. With 27 followers in the base, our Vita ran at about 10 fps. A real far-along save hasn't been tried there yet.
- Keep the folder with the converted game: after an update of the app, only what changed is converted and copied. When Steam updates the game itself, that takes longer.
- On Windows and Linux, the logo and the moving loading screens are recorded with your graphics card (OpenGL 3.2). If yours can't do that, the app says so at the start and makes everything else.
- **Saves between Steam and the Vita: not confirmed yet.** The app has buttons to copy a save either way and backs up both sides first, but we haven't tried it with the real game. Make your own copy of your saves before you use them. Nothing syncs by itself.
- Something went wrong? **Report a problem** writes one text file, without your name, account and addresses. If the game crashed on the Vita, save the report before you start the game again. Read it, then put it on our problem page yourself. **Everything on that page is visible to everyone.**

## Optional plugins
Recommended, but not required. They are other people's work, and we don't include or host them. We haven't measured what each one does for the frame rate.

- **CapUnlocker** opens the Vita's fourth processor core. The game uses it for loading in the background.
- **DMR** (by GrapheneCt) gives the game up to 16 MB more memory. **Only for firmware 3.65**: don't use it on 3.60, its change would hit the wrong place there.
- **NoPowerLimits** lets a game use the Vita's high-power graphics mode with Wi-Fi on and the screen at full brightness. This game doesn't ask for that mode, so it probably makes no difference here.
- **Turbo Storage** makes reading from the card faster: about 11 % in an earlier test on our Vita.
- **PSVshellPlus** lets you set the clocks by hand. You don't need it for this game, which sets 444 MHz by itself.

## What the app does not do
The conversion needs no internet connection. When the app starts, it asks one page for the newest version number of itself; you can switch that off under "Show details". It sends nothing about you or your game, and it changes nothing in your game's folder.

## The work of others in it
Shepherd Repack is built with the work of others. Thank you to everyone in this table. The license texts are in the app under "Open-source licenses", and in its folder.

| What | Version | Made by | License | In the app for |
|---|---|---|---|---|
| [GNU binutils](https://www.gnu.org/software/binutils/) | 2.43 | the GNU Project (Free Software Foundation) | GPL 3 or later | all three |
| [x264, inside our ClipMaker](https://www.videolan.org/developers/x264.html) | r3222 | the x264 project, VideoLAN | GPL 2 or later | all three |
| [vitaGL, changed](https://github.com/Rinnegatamante/vitaGL) | 49addd5 | Rinnegatamante and contributors | LGPL 3 | all three |
| [vitaShaRK](https://github.com/Rinnegatamante/vitaShaRK) | 5d99fe8 | Rinnegatamante and contributors | LGPL 3 | all three |
| [pthread-embedded](https://github.com/vitasdk/pthread-embedded) | 63e1cd9 | Ross P. Johnson and contributors; its Vita part: Davee | LGPL 2.1, its Vita part MIT | all three |
| [libelf, inside vita-elf-create](https://github.com/vitasdk/buildscripts) | 0.8.13 | Michael Riepe | LGPL 2 or later | all three |
| [vita-toolchain](https://github.com/vitasdk/vita-toolchain) | 71f3789 | Sergi Granell, Danielle Church and the vitasdk project | MIT | all three |
| [libyaml, inside vita-elf-create](https://github.com/yaml/libyaml) | 0.2.2 | Kirill Simonov, Ingy döt Net | MIT | Mac |
| [.NET](https://dotnet.microsoft.com) | 8.0.29 | Microsoft, the .NET Foundation and contributors | MIT | Mac, Linux |
| [Mono and .NET's libraries for the Vita, changed](https://github.com/dotnet/runtime) | 8.0.31 | the .NET Foundation and contributors | MIT | all three |
| [Mono.Cecil](https://github.com/jbevain/cecil) | 0.11.6 | Jb Evain, Novell | MIT | all three |
| [zstd](https://github.com/facebook/zstd) | 1.5.7 | Meta Platforms (Yann Collet) and contributors | BSD | all three |
| [lz4](https://github.com/lz4/lz4) | 1.10.0 | Yann Collet | BSD | all three |
| [newlib](https://github.com/vitasdk/newlib) | fbb8375 | Red Hat and contributors; its Vita part: the vitasdk project | several, BSD-like | all three |
| [GCC's libraries](https://gcc.gnu.org) | 15.2.0 | the GNU Project (Free Software Foundation) | GPL 3 with the GCC Runtime Library Exception | all three |
| [zlib](https://zlib.net) | 1.3.2 | Jean-loup Gailly and Mark Adler | zlib | all three |
| [math-neon](https://github.com/Rinnegatamante/math-neon) | - | Lachlan Tychsen-Smith; the copy we use: Rinnegatamante's | MIT | all three |
| [taiHEN and vita-headers (names only)](https://github.com/vitasdk/vita-headers) | e37621b | Yifan Lu; the vitasdk project | MIT | all three |
| [debugScreen, from vitasdk's samples](https://github.com/vitasdk/samples) | - | the vitasdk project | CC0 | all three |
| [Box2D, changed](https://box2d.org) | 2.3.1 | Erin Catto | zlib | all three |
| [crunch, changed](https://github.com/Unity-Technologies/crunch) | 8708900 | Richard Geldreich, Jr., Binomial LLC and Unity Technologies | zlib | all three |
| [FFmpeg, inside our ClipMaker](https://ffmpeg.org) | 8.1.1 | the FFmpeg project | LGPL 2.1 or later | Windows, Linux |
| [mingw-w64's C library, inside the Windows programs](https://www.mingw-w64.org) | 14.0.0 | the mingw-w64 project | Zope Public License 2.1, public domain and others | Windows |
| [Microsoft .NET for Windows](https://dotnet.microsoft.com/download/dotnet/8.0) | 8.0.29 | Microsoft | Microsoft Software License Terms, .NET Library | Windows |
| [musl, inside the Linux programs](https://musl.libc.org) | 1.2.5 | Rich Felker and contributors | MIT | Linux |

The sources of all GPL and LGPL parts, with our changes, are in the file `shepherd-repack-sources.tar.gz` next to the downloads. You may exchange the LGPL parts: they are in the folder `kit/parts`, and the app links the Vita program on your own computer.

Microsoft's .NET in the Windows download is exactly as Microsoft ships it and stays under Microsoft's own terms. Shepherd Repack is not made or endorsed by Microsoft. Microsoft and .NET are trademarks of the Microsoft group of companies.
