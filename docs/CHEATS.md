# Cheats

6 cheats are built into the app, all off at first. Open the in-game menu › **Cheats** and turn on what you want.

| Nanosuit and health | |
| --- | --- |
| Infinite Health | Your health stays at its maximum. Enemies' health is not touched |
| Infinite Suit Energy | Cloak, armor and the rest use no energy |
| Moonjump (hold B) | You rise for as long as you hold **B**, the jump button |

| Weapons | |
| --- | --- |
| Infinite Ammo | The reserve shows 999 |
| No Reload | The magazine doesn't empty |
| Super Accuracy | Shots don't spread |

## How they were checked

Five of them were played on a Mac, on the first deck of Post Human, beside a copy of the game without cheats doing the same thing:

| Cheat | Without it | With it |
| --- | --- | --- |
| Infinite Health | A fall from 13 metres: health 100, 12, 0, dead | The same fall: 100 all the way |
| Infinite Suit Energy | Walking cloaked empties about half the bar | The bar stays full |
| Infinite Ammo | 36 rounds in reserve | 999 |
| No Reload | Four shots: 9 rounds become 5 | 9 stay 9 |
| Moonjump | A normal jump | 13 metres up in 2.5 seconds |

**Super Accuracy was checked in an emulator only.** The five that change code (all but Moonjump) were also run in an ARM64 emulator (unicorn) on the app's own code, with every switch off and with each one on: off, the game's own instruction runs and nothing else changes.

The iPhone session in the README was played with all six off.

## Where they come from

Five come from the cheats Patjenova published for version 1.1.0 on [CheatsHunter](https://github.com/xenocard/CheatsHunter). Version 1.2.0 moved the game's code, so each place was found again by the instructions around it. Moonjump follows the game's own pointers to your vertical speed, and does nothing until every one of them is there, so it is safe to leave on in the menus.

The lists' 60 FPS cheats are left out: this port runs at 60 without them.

## Why they work on an iPhone

A cheat file normally overwrites the game's instructions, which iOS forbids. Here the choice is already in the game's code, and the cheat only flips a switch that it reads. [How it's done](FIXES.md#2-cheats-in-signed-code).

They are for version **1.2.0** only. To build without the list, put `NO_CHEATS=1` in front of `tools/build.sh`. The switches then stay off and the game runs its own instructions.
