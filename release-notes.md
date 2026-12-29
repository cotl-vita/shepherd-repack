# Shepherd Repack 1.0
The first version. For Cult of the Lamb on Steam, build 26790492. The app checks for you whether your copy fits.

This version is out so that people can test it. Crash reports, logs, screenshots and photos are welcome: click "Report a problem" at the bottom of the app. Fixes come as updates; the app tells you when there is one.

It runs on Macs with Apple chips. Windows and Linux are next.

**It can**
- convert your own copy for the PS Vita, on a Mac with Apple silicon
- go on where it stopped, and later convert only what changed
- copy to the Vita by cable and check every file; for the first copy you can also drag the folders in the Finder yourself, and the app checks them afterwards
- copy saves between Steam and the Vita: **not confirmed yet**. Nothing syncs by itself, and Steam Cloud doesn't reach the Vita: you copy each save by hand, with a click each time. It backs up both sides first, but we haven't tried it with the real game. Keep your own copy of your saves

**In the game**
- A choice for the camera, in the settings and the pause menu: Original, Zoom In (in the settings: "Zoom in when entering"), Closer or Closest. Original is what the game does by itself, and what you get if you change nothing.
- Many small steps to make it faster.

**What was tried**
- With our test version of 26 December on a Mac: a base on day 60, the world map, doors, a new follower, the upgrade tree, twelve rituals and a game for two, all without a hang.
- On a real Vita (PCH-2000, 3.65): one automatic test run of 18 minutes on 27 December with a small, early save: the base, Darkwood with its rooms, a boss fight and back to the base. No crash and no freeze. The game made by this app was then played by hand on the same Vita, from the title to the base and about 7 minutes there: no crash. The other areas were only tried on a Mac and in an emulator, so that is where we need your reports most.

**Optional plugins: recommended, but not required**

- **CapUnlocker** opens the Vita's fourth processor core. The game uses it for loading in the background.
- **DMR** (by GrapheneCt) gives the game up to 16 MB more memory. **Only for firmware 3.65**: don't use it on 3.60, its change would hit the wrong place there.
- **NoPowerLimits** lets a game use the Vita's high-power graphics mode with Wi-Fi on and the screen at full brightness. This game doesn't ask for that mode, so the plugin probably makes no difference here. We haven't measured it.
- **Turbo Storage** makes reading from the card faster: about 11 % in an earlier test on our Vita.
- **PSVshellPlus** lets you set the clocks by hand. You don't need it for this game, which sets 444 MHz by itself.

We don't include or host these plugins; they are other people's work.

**Known limits**
- **Start a new game or use an early save for now.** We don't recommend a save that is far along yet: a big base will probably be much slower, and the Vita's memory gets a lot tighter. This hasn't been measured on a real Vita.
- The base game only.
- Speed, measured in that run at 444 MHz. That Vita had all five plugins listed above and a few others. Without them it may be slower: we haven't tried that on a real Vita, and we haven't measured what any single one does for the frame rate.
  - Base: between 11 and 12 frames a second.
  - Darkwood: about 12 to 13 in most frames, with pauses of several seconds at some doors (the longest was almost 10 seconds).
  - Boss fight: just under 10.
  - The run played by hand was at 500 MHz, set higher with a plugin: about 14 in the base, and about 16 on the title screen, which an update will speed up.
- Loading takes long: about 1 and three quarter minutes from the start to the main menu (1 and a half at 500 MHz), 2 and a half minutes from there to the base, about 1 and a half minutes to Darkwood, and more than 2 minutes back to the base.
- The very first start prepares the graphics and then restarts the game once by itself. That is normal.
- Followers look soft when the camera is close.
- The ring on the ground can be drawn in front of the Lamb.
- The teleporter's disc doesn't look quite like the original.
- Woolhaven shows "Not Yet Available".
- Purgatory, which opens after the final fight, isn't in this version yet.
- Copies borrowed through Steam Families don't work yet.
- When Steam updates the game, wait for the next version of this app. It tells you.
