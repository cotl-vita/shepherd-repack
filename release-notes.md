# Shepherd Repack 1.1
**Version 1.1 works with the game update that Steam sent out on 28 December 2026 (build 27132732). Version 1.0 doesn't, so get 1.1.** Let Steam update your game first. If your game is still the older version, the app says so.

**New: Shepherd Repack for Windows and Linux.** Both make the same game for your Vita as the Mac app. They open as a page in your browser, and on Linux everything also works in the terminal. Everything they need is in the download, Microsoft's .NET too. They are new and haven't run on a real Windows or Linux computer yet (see "What was tried"): if you are one of the first, please send us a report, also when all goes well.

**If you have converted with 1.0**
- Use the same folder as before and convert again. Because the game changed, most of the work is done again; the sound and the videos stay.
- Then copy to the Vita. Only what changed is sent, and your saves on the Vita stay as they are.

**New in this app**
- It finds a finished conversion again after you close and reopen it. Before, you had to run Convert once more.
- When a new run stops early, for example because Steam updated the game, your finished game can still be copied.
- When an old file from an earlier version (`shepherd.pack`) lies on your Vita and would keep the game from starting, the app says so and offers to rename it. It deletes nothing.
- If you play with Woolhaven on your computer: the game keeps a copy of each save from just before Woolhaven started in it. The app now shows these copies as "before Woolhaven" and can copy them to the Vita, which has no Woolhaven yet. **Not confirmed yet**, like all copying of saves: keep your own copy.

**In the game**
**Faster, measured on our Vita at 444 MHz**

| | 1.0 | 1.1 |
|---|---|---|
| Title and main menu | about 16 fps (at 500 MHz) | **about 59 fps** at 444 MHz |
| Base, early save | 11 to 12 fps | **almost 20 fps** (19.6) at 444 MHz |
| First room of Darkwood | not measured | 18 to 19 fps |
| Darkwood, the other rooms | 12 to 13 fps | **18 to 19 fps** at 444 MHz between the doors, pauses at some doors |
| Boss fight in Darkwood | just under 10 fps | **about 17 fps** at 444 MHz |
| From the start to the main menu | 1 min 47 s | 1 min 5 s |
| Main menu to the base | 2 min 29 s | 1 min 5 s |
| Base to Darkwood | 1 min 23 s | 45 s |
| Back to the base | 2 min 19 s | 1 min 1 s |
| Longest pause at a door | 9.6 s | 4.3 s |

**Where the speed comes from**
- Drawing: the game works out again only what has changed. Trees, weeds, ground and decorations that stand still keep their finished pieces from the frame before.
- The title screen's crowd is drawn in one row, with fewer and shorter steps on the graphics chip.
- The shade of the trees is redrawn from small copies, a part in each frame, and only where something moved.
- Lamps and lights that a brighter light hides are left out. The picture stays the same.
- Floor lights no longer make the graphics chip wait for a copy of the picture.
- The drawing core makes more of the pictures itself, and the helper cores get the lights and the characters ready, so the main core has more time for the game.
- Characters, ribbons, particles, dropped items and badges that rest are no longer worked out in every frame.
- Physics looks only at what has moved.
- The game's own code: the busiest methods are now compiled for speed, and many small calls between the game and the engine take a shorter way.
- Menus: pieces that stand still are kept, and the panels on the title screen open faster.

**Shorter loading and shorter pauses**
- The first files of the base and of the next area are read ahead while something else is still loading.
- Levels are read in fewer steps, and waiting parts are found from a list instead of a search.
- A scene that you leave is taken apart faster.
- Memory clean-ups: fewer of them, shorter, and at better moments, for example not each time you open the pause menu.
- Fixed: the game stood still for about 9 seconds when the first cultist in Darkwood appeared.

**Memory**
- Fixed: the base you had just left could stay in memory while you were away.
- The game keeps more memory free for the system, so it is less likely to close when memory gets tight.
- Finished copies, code and lists are given back sooner when you change areas.

**Looks and settings**
- Followers look sharper when the camera is close to them, for example in a talk or while you choose how a new follower looks.
- New setting under Settings > Game: "Move Closer Under 10 fps". It is off until you turn it on. While the game stays under 10 frames a second, the camera moves a little closer, so there is less to draw. It goes back out when the game runs well again.
- The weeds at the base are drawn in a simpler way, so the Vita has less to do. They look almost the same as before.

**Fixed**
- The game could go black or close on a second crusade without a restart.
- Two parts of the loading could wait for each other and stop the game.

In all, more than 700 saved changes to the code since 1.0.

This version is out so that people can test it, like 1.0. Crash reports, logs, screenshots and photos are welcome: click "Report a problem" at the bottom of the app.

**What was tried**

| | Tried | Not tried yet |
|---|---|---|
| **Mac app** | The whole conversion on our own Mac (M4 Pro, macOS 27.3), checked file by file against our own set: nothing missing, nothing wrong. Converting again in the folder that 1.0 had made: only what changed was made again, and the result was right too. | Other Macs than ours. |
| **Windows app** | All steps of the conversion but one, in Wine, a stand-in for Windows, on a Mac. All files that have to be the same as the Mac app's are the same. | A real Windows computer. The step that converts the sound. Getting the Mac files through Steam's console. Asking Steam whether the game is yours. Copying to a real Vita. |
| **Linux app** | All steps but one, in a small Debian 13 on a Mac, the sound too: all 2,396 sounds were converted. | A real Linux computer. Recording the logo and the loading screens. Getting the Mac files through Steam's console. Finding out from Steam's files whether the game is yours. Copying to a real Vita. |
| **The game on a Vita** | One automatic run in two halves on a real PS Vita (PCH-2000), about 17 minutes each, with no crash: title menu, base, first room of Darkwood, more Darkwood rooms with a boss fight, back to the base, a second time to Darkwood and back, and a base with 27 followers. It was a test version made from the same code. The version you download was started in an emulator. | Playing 1.1 by hand. Other Vitas than ours. The opening fights, Anura, Anchordeep, Silk Cradle, the final fight and the smaller places. |

Before the first step, the Windows and Linux apps try the game's sound library and the graphics driver. If the sound can't work on your computer, they stop there and say so. If only the loading screens can't be recorded, they say that and go on.

**Known limits**
- **Start a new game or use an early save for now.** We don't recommend a save that is far along yet: a big base is slower, and the Vita's memory gets a lot tighter. With 27 followers in the base, our Vita ran at about 10 fps. A real far-along save hasn't been tried there yet.
- The base game only.
- Speed and loading: see the table above. Measured with a test version made from the same code as 1.1, in one automatic run at 444 MHz. That Vita had all five plugins from the list on the project page and a few others. The loading times are from a start after the very first one, with CapUnlocker on: part of the faster loading needs both. Without the plugins it may be slower: we haven't tried that on a real Vita, and we haven't measured what any single one does for the frame rate.
- Pauses: up to a few seconds at some doors in Darkwood, the longest was 4.3 seconds. With these pauses counted in, the rooms ran at about 12 fps on average (1.0: about 5).
- The very first start prepares the graphics and then restarts the game once by itself. That is normal.
- In a very full base, a follower can still look soft for the first seconds of a talk.
- The ring on the ground can be drawn in front of the Lamb.
- The teleporter's disc doesn't look quite like the original.
- Woolhaven shows "Not Yet Available".
- Purgatory, which opens after the final fight, isn't in this version yet.
- Copies borrowed through Steam Families don't work yet.
- When Steam updates the game, wait for the next version of this app. It tells you.
