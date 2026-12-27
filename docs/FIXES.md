# How Crysis 3 Remastered was brought to the iPhone

What each problem looks like, why it happens, what fixes it, and how that was checked. The fixes are in [patches/](../patches), made against [NX 18](https://github.com/kencalx/NX18) commit `2be7b615` (its `x3-preview` branch).

| | |
| --- | --- |
| Game | Crysis 3 Remastered, `0100CD3010AE2000`, update 1.2.0 (`v131072`), main build `9E1A51ECC69BB047` |
| Engine | Saber Interactive's Switch version of CryEngine, with NVN graphics |
| Starting point | NX 18 has a profile for the game, made by [NXNative](https://github.com/seedds/nxnative) on update 1.3.0. The shader reader and the in-app network come from [CrysisRemasterediOS](https://github.com/ibuhs/CrysisRemasterediOS) |

**Contents:** [1 60 FPS](#1-from-30-to-60-fps) · [2 Cheats](#2-cheats-in-signed-code) · [3 The menu freeze](#3-a-freeze-in-the-menus) · [4 Pointers](#4-pointers-with-a-counter-in-them) · [5 Shaders and the network](#5-shaders-and-the-network) · [6 Shared fixes](#6-fixes-shared-with-other-games) · [7 Locks given back too early](#7-locks-given-back-too-early) · [Known issues](#known-issues)

## 1. From 30 to 60 FPS

Two limits sit on top of each other, and lifting only one is not enough:

- **Frame limiter:** it reads `sys_maxfps`, which the game's settings put at 30. The limiter now uses 60 wherever that setting asks for a limit (`main+0x13b24b8`).
- **Render thread:** it waits until 22 ms have passed since the previous frame. That is now 16.5 ms (NXNative's change, `main+0x13c6764` in 1.2.0).
- **Result:** Basic Training at 60.0 FPS on a Mac, with 99% of frames within 16.72 ms. 59.8 FPS on an iPhone Duo before it got hot.
- **Patch:** [0004](../patches/0004-crysis-3-profile.patch)

## 2. Cheats in signed code

- **Problem:** the cheats for this game replace instructions. iOS doesn't let a signed app change its own code while it runs.
- **Fix:** the change is made before signing. Each of 6 places jumps to a small piece of code that looks at a switch: off, it does exactly what the game did; on, what the cheat wants. The in-game menu sets the switches.
- **The first Infinite Health was wrong.** It changed the function that sets a character's *maximum* health. It passed in the emulator, because the test had the two values swapped as well. In the game, a long fall still brought up **Health critical**. The function for the *current* health is at `main+0x167d6c0`: the current value is at `+0x40` of the character and the maximum at `+0x44`.
- **Checked by:** three copies of the game taking the same fall, with health read from memory. No cheat: 100, 12, 0. Only the game's own god mode: down to 6, alive. The corrected cheat: 100 throughout. The other cheats are in [CHEATS.md](CHEATS.md).
- **Patches:** [0001](../patches/0001-built-in-cheats.patch) for the engine, [0004](../patches/0004-crysis-3-profile.patch) for the 6 places

## 3. A freeze in the menus

- **Symptom:** the picture stops for good after a choice in a menu. NXNative met it once in three fresh starts of 1.3.0, and [Crysis 2 Remastered](https://github.com/ibuhs/Crysis2RemasterediOS) did it in 3 of 4 runs on a Mac. **It was never seen with this port**: the fix was in from the first played build.
- **Cause:** the menu is a Flash movie with a lock. The main thread holds the lock and waits for the render thread, which is waiting for the same lock.
- **Fix:** the render thread tries the lock for 100 ms. If it can't have it, it leaves out that one drawing of the menu and goes on (`main+0x12673b8`).
- **Checked by:** running the new code in an emulator, with the lock free at once, after 1, 37 and 99 tries, and never; registers and stack came out as they should. Every run on the Mac and the session on the iPhone got through the menus.
- **Patch:** [0004](../patches/0004-crysis-3-profile.patch)

## 4. Pointers with a counter in them

CryEngine keeps a counter in the upper bits of some pointers, which only works if every address is below 2³⁹. NX 18 puts the game's memory above that, and Crysis 2 Remastered crashed because of it. The profile settings `mem_39bit` and `local_sockets` are read again (taken from CrysisRemasterediOS) and are on for this game from the first build. The log confirms where the memory lies, and `test_game_profile` covers the settings. Patch: [0004](../patches/0004-crysis-3-profile.patch).

## 5. Shaders and the network

Both come unchanged from [CrysisRemasterediOS](https://github.com/ibuhs/CrysisRemasterediOS/blob/main/docs/FIXES.md):

- **Shaders:** CryEngine packs its shaders in archives of its own kind. The reader finds all **3,149** shaders of Crysis 3 Remastered. Two files declare a compression with zero bytes; they are placeholders without shaders, and the build skips them. `test_split_cpck` covers the reader.
- **Network:** CryEngine runs a single-player game as a server and a client in one program, talking over UDP at 127.0.0.1. NX 18 refuses every network call, so the profile asks for UDP sockets that exist only inside the app. `t_net_local` and `t_net_eventfd` cover it.
- **Patch:** [0003](../patches/0003-crysis-shader-caches-and-local-sockets.patch)

## 6. Fixes shared with other games

Patches 0001 and 0002 are the same in every NX 18 port made this way: the built-in cheats, and the engine fixes from [HogwartsiOS](https://github.com/ibuhs/HogwartsiOS). Crysis 3 did not need the second set, but the app was built and played with it.

## 7. Locks given back too early

- **Symptom:** a crash in the middle of play. It happened in [Crysis Remastered](https://github.com/ibuhs/CrysisRemasterediOS) and was **not seen in this game**; its allocator was checked because of it and has the same fault.
- **Cause:** CryEngine takes a lock properly but gives it back with an ordinary write. On the iPhone's processor another core may see that write *before* the data the lock protects; the Switch's processor did not show it. The engine's memory allocator could then hand the same block to two threads, and one overwrote the other.
- **Fix:** every such write now waits behind a memory barrier: 341 places in 132 functions, found by [`lock_release.py`](../patches/0005-locks.patch). The build stops if it finds a different number.
- **Checked by:** running the game's own allocator on a Mac from 2 to 6 threads. Without the barriers a block still in use was handed out again in 10 of 11 runs, with them in none of 5. The game was then played on a Mac through two level changes and four clean quits.
- **Patch:** [0005](../patches/0005-locks.patch)

This fix was made for the game [inside Xenith](https://github.com/ibuhs/Xenith/blob/main/switch/nx18/README.md) on an iPhone Duo. The patch here gives the same game code, byte for byte; the separate app has not been played with it yet.

## Known issues

- **Slower on a hot phone.** The iPhone Duo reached iOS's second heat level after almost nine minutes. NX 18 then turned effects off, and the game went to a steady 40 FPS. In the next level, still hot, it ran at 29 to 30.
- **30 FPS at first on a cool phone.** In the second minute of the session the game stayed at 30 FPS with the graphics chip only about a quarter busy. NX 18 noticed and reset its frame pacing, and it ran at 60 from then on. Why the pacing settles on 30 is not known.
