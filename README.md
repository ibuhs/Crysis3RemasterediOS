<div align="center">

<img src="assets/banner.svg" alt="Crysis3RemasterediOS: Crysis 3 Remastered, native on iPhone" width="100%">

<br>

[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/Y5zKSrMETU)
![Platform](https://img.shields.io/badge/platform-iOS%2027.2-black?logo=apple)
![CPU](https://img.shields.io/badge/CPU-native%20ARM64-blue)
![Graphics](https://img.shields.io/badge/graphics-Metal%204-orange)
![iPhone Duo](https://img.shields.io/badge/iPhone%20Duo-60%20FPS%20cool%2C%2030--40%20hot-brightgreen)
![Mac](https://img.shields.io/badge/Mac-60%20FPS-brightgreen)
![Version](https://img.shields.io/badge/game-1.2.0-7fb95a)

**The Nintendo Switch version of Crysis 3 Remastered, as a native iPhone app.**<br>
Prophet, a bow and an overgrown New York. 6 built-in cheats, and no emulated CPU.

[Build it](docs/BUILDING.md) · [How every bug was fixed](docs/FIXES.md) · [Cheats](docs/CHEATS.md) · [Discord](https://discord.gg/Y5zKSrMETU) · [Crysis Remastered](https://github.com/ibuhs/CrysisRemasterediOS) · [Crysis 2 Remastered](https://github.com/ibuhs/Crysis2RemasterediOS) · [Crysis 3 (Xbox 360)](https://github.com/ibuhs/CryiOS) · [More native iOS ports](https://github.com/ibuhs/NativeiOSPorts)

</div>

---

The Switch and the iPhone both run ARM64. [NX 18](https://github.com/kencalx/NX18) uses that: it rewrites the few instructions iOS refuses, stands in for the console's system, and draws the game with Metal. This repository adds Crysis 3 Remastered to it. The 30 FPS limits are lifted, a known menu freeze is prevented, and the cheats work in a signed app.

> [!IMPORTANT]
> **Bring your own copy of the game.** There is no game code, art, sound or key in this repository. You build the app on your Mac from the game and update you dumped from your own console. Don't share the app you build: it contains your copy of the game.

## At a glance

| | |
| --- | --- |
| 🏹 **Frame rate** | 60 FPS on an iPhone Duo until it gets hot, then 40 and later 30. 60 on a Mac. The Switch is limited to 30 |
| 🧪 **Cheats** | [6 of them](docs/CHEATS.md), in the in-game menu, all off at first |
| ✨ **Shaders** | All 3,149 are translated on your Mac, not on the phone |
| 🕹️ **Controls** | Game controllers, and NX 18's touch controls |
| 💾 **Memory** | 2.3 GB at most in the session below |
| 📦 **App size** | 9.1 GB |

## Performance

The first session on an iPhone Duo, 15 and a half minutes, no cheats on:

| Stretch | Phone | Average | Dropped frames |
| --- | --- | --- | --- |
| Minutes 3 to 8 | cool, then warm (heat levels 0 and 1) | **59.8 FPS** | 96 of 21,600 |
| Minutes 10 to 13 | hot (heat level 2) | **39.6 FPS** | 61 of 9,600 |
| Minutes 14 and 15, a new level | hot (heat level 2) | **29.5 FPS** | 41 of 3,900 |

The first two minutes are menus, loading and a start at 30 FPS ([why](docs/FIXES.md#known-issues)). At the second heat level NX 18 turns effects off. No crash and no error in the log.

On a Mac with an M5 Max, the menus and the opening film ran at **60.0 FPS** and the first deck of Post Human at **59.2 to 60.0 FPS**.

## What was fixed

Each problem is written up with its symptom, cause and test in **[docs/FIXES.md](docs/FIXES.md)**.

| | Problem | Cause | Patch |
| --- | --- | --- | --- |
| 1 | 30 FPS | Two separate limits inside the game | [0004](patches/0004-crysis-3-profile.patch) |
| 2 | Cheats don't work on iPhone | Signed code can't be changed while it runs | [0001](patches/0001-built-in-cheats.patch), [0004](patches/0004-crysis-3-profile.patch) |
| 3 | The menu could freeze | Two threads waiting for each other | [0004](patches/0004-crysis-3-profile.patch) |
| 4 | Pointers with a counter in them | CryEngine only handles addresses below 2³⁹ | [0004](patches/0004-crysis-3-profile.patch) |
| 5 | Shaders and the in-game network | The same CryEngine as Crysis Remastered | [0003](patches/0003-crysis-shader-caches-and-local-sockets.patch) |
| 6 | The game could close in the middle of play | The engine's locks were given back too early for the iPhone's processor | [0005](patches/0005-locks.patch) |

### A cheat that passed its test and still didn't work

The first version of Infinite Health did exactly what its test asked. In the game, a long fall still ended with **Health critical**. The code it changed sets a character's *maximum* health, and the test had made the same mix-up.

So three copies of the game took the same fall from 13 metres. Without a cheat the player died. With the corrected one, health stayed at 100 from start to finish.

## Inside Xenith

The game can also be built as a part of [Xenith](https://github.com/ibuhs/Xenith), with its library, drawn controllers and backups instead of an app of its own: [how to](https://github.com/ibuhs/Xenith/blob/main/switch/nx18/README.md).

## Getting started

**You need**

- an Apple silicon Mac on macOS 27.2 or later, with Xcode 27.2 or 27.3, [Homebrew](https://brew.sh) and Python 3.12 or later
- an iPhone 18 or later or an iPhone Duo, on iOS 27.2 or later (played on the Duo)
- your own dump of the game, its **1.2.0** update, and your console's `prod.keys`
- about 40 GB free on the Mac besides the game files, and 11 GB on the phone

```sh
brew install xcodegen zstd
git clone https://github.com/ibuhs/Crysis3RemasterediOS.git
cd Crysis3RemasterediOS

# get NX 18 and apply the patches
tools/setup.sh

# build local/Crysis3.ipa
tools/build.sh ~/Games/Crysis3 ~/Games/prod.keys
```

Then sign and install it with your own Apple account. **[The build guide](docs/BUILDING.md)** has every step, the two entitlements the app needs, and what to do when something goes wrong.

## How it works

```mermaid
flowchart LR
  subgraph Mac["On your Mac"]
    A["Your game + 1.2.0 update"] --> B["Rewriter<br/>replaces what iOS refuses"]
    A --> C["Shader translator<br/>3,149 shaders to Metal"]
    B --> D["Signed app"]
    C --> D
  end
  subgraph Phone["On your iPhone"]
    D --> E["The game's own ARM64 code"]
    E --> F["System stand-in<br/>files, users, sound, input"]
    E --> G["NVN graphics on Metal 4"]
  end
```

| Part | Approach |
| --- | --- |
| **CPU** | The game's own machine code, run directly. Nothing is emulated and no JIT is needed |
| **GPU** | The Switch's NVN graphics calls are carried out with Metal; shaders are translated ahead of time |
| **System** | Reimplemented by NX 18: files, accounts, sound, input, fonts |
| **Network** | Only between the game's own threads, inside the app |
| **Cheats** | Small switches built into the game's code before signing, flipped from the in-game menu |

## In this repository

| Path | What it is |
| --- | --- |
| [patches/](patches) | Four patches for NX 18, applied in order |
| [tools/](tools) | `setup.sh`, `build.sh`, `sign.sh` and `test.sh` |
| [mods/](mods) | The cheat list the app is built with |
| [docs/BUILDING.md](docs/BUILDING.md) | From a new Mac to the Liberty Dome |
| [docs/FIXES.md](docs/FIXES.md) | Every problem, its cause, its fix and how it was checked |
| [docs/CHEATS.md](docs/CHEATS.md) | What each cheat does and how it was checked |
| `nx18/`, `local/` | The engine and your private builds. Ignored by git |

## Community

Questions, builds and other ports: **[join the Discord](https://discord.gg/Y5zKSrMETU)**. Found a bug? Open an issue with your device, what you did, and the log from the in-game menu › **Share log**.

## Credits

- **[NX 18](https://github.com/kencalx/NX18)** by kencalx and contributors: the engine this port runs on.
- **[NXNative](https://github.com/seedds/nxnative)** by seedds and contributors: the project NX 18 is built on, and the source of the Crysis 3 Remastered profile (made for 1.3.0) that this one starts from, and its render-thread frame-rate change.
- **Patjenova**, for the 1.1.0 cheats on [CheatsHunter](https://github.com/xenocard/CheatsHunter) that the built-in cheats come from.

## License

The patches change NX 18, which is under the MIT License. They are offered under the same terms, and its [notice](third-party/NX18-LICENSE) is included.

Crysis 3 Remastered belongs to Crytek and its licensors. This is an unofficial fan project. It is not affiliated with or endorsed by Crytek, Saber Interactive, Nintendo or Apple.
