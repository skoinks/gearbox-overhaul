# Gearbox Overhaul

![Gearbox Overhaul](images/banner.png)

Real gear shifters for SnowRunner. It replaces the automatic and the gear selector with an H shifter and a transfer case lever,
worked with the mouse, a controller or a steering wheel. There are 15 shift patterns to pick from, an automatic among them. Your game
files are not changed.

It was called Real transmission up to version 1.7.

## What you need

- SnowRunner on PC. It's made for and tested on the Steam version.
- **Ultimate ASI Loader**, 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`, next to `SnowRunner.exe`. Many mod setups already
  have it. If yours doesn't, get it from https://github.com/ThirteenAG/Ultimate-ASI-Loader

Sideloader, the mod loader, is already in the zip.

## Install

1. Close the game.
2. Download the newest zip from the Releases page, on the right.
3. Copy the `scripts` folder from the zip into `SnowRunner\Sources\Bin`. You should have `srloader.asi`, `sr_gearbox.asi` and a
   `srmods` folder in `Sources\Bin\scripts`.
4. Start the game. The main menu has a **MODS** entry with the mod's options and keys.

To update, copy the new `scripts` folder over the old one. This works over Real transmission too. Your settings are kept.

To remove it, delete `scripts\sr_gearbox.asi` and `scripts\srmods\real_transmission.srmod`. If you have no other mods for Sideloader,
delete `scripts\srloader.asi` and `scripts\srmods` as well.

## Driving

Hold the game's **Clutch** key (Left Shift, or LB) to shift. [Features and controls](CONTROLS.md) lists every feature and key.

- **Mouse:** hold the clutch key and drag the knob. To the left of the shifter is the transfer case: 2H, 4H, N and L.
- **Controller:** hold the clutch and move the right stick. Press the stick to move to the transfer case and back. The AWD button
  switches 2H and 4H; pressed again soon after, it goes on to N and L.
- **Steering wheel:** the game's gear inputs work. Low 1 to 3, Auto and High pick 1st to 5th, and High again goes up a gear.
- **Ring and switches** (range, splitter, reverse ring): Z, or the right mouse button while the cursor is up. H is a second switch. On
  a controller it's X or B with the clutch held.

With a gear in and the clutch up, the engine drives the wheels: it holds the truck on a slope, pulls away at idle and stalls if you
brake to a stop. Shifting into a gear too low for your speed damages the transmission. In forklift mode the clutch key works the
forks and the game's automatic drives.

**Low range** (L on the transfer case) is the same gears again, 2.61 times slower. Gearboxes that have low gear in the game get it,
apart from a truck's default gearbox. A truck whose gearbox has no low range has no L.

## Options

**Shift pattern** in the MODS screen puts another pattern on every truck: range boxes, a splitter, a twin stick, a sequential, a
spiral and more. **The truck's own** keeps the usual H, or the pattern a modder made for that truck.

**Automatic** is one of them: P R N D 3 2 1. Going to or from P and R needs the ring. It never stalls and takes no shift damage.

The others you are most likely to want:

- **Mouse swipe:** no cursor while the clutch key is held. Moving the mouse moves the lever, and the AWD key picks which lever.
- **Stick moves place to place:** a push on the stick, or a swipe, sends the knob to the next gear that way.
- **Shifter sensitivity sideways** and **up and down:** how far to move the stick or the mouse.
- **Clutch**, **Engine braking**, **Money shift damage** and the rest switch single features off.

## Gears

`sr_gearbox.asi` reworks every gearbox as the game loads it: evenly spaced gears, an overdrive top gear where the gearbox has High, a
real low range, and no random drops to neutral. Modded trucks get the same. To keep a modded truck's own gears and only add low
range, switch off **Rework modded trucks' gears** and restart the game.

Without the plugin, or on a game version it doesn't know, trucks keep their plain gears and have no low range.

## With Next Gen Gameplay

Set Next Gen Gameplay's gearbox to **Mod gearbox** and switch on **Next Gen Gameplay support** here. This mod then only picks the
gears, the range and the transfer case, and Next Gen Gameplay does the clutch, the engine and the rest. Its dial counts low and high
gears as one list, so high 2 on a 6-speed shows as 8.

## For modders

You can give your truck its own shift pattern. The `for_modders` folder in the zip has a page for drawing one, two sample gearboxes
and a guide. A pattern goes into your gearbox file as one tag. Players with this mod get it on your truck, and players without it get
a normal truck.

## If something's wrong

- **No MODS entry in the menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in `Sources\Bin\scripts`.
- **The mod didn't load:** the message at startup says why.
- **After a big game update:** the mod switches itself off until it's updated.

Please attach `srloader.log` and `sr_gearbox.log` from `Documents\My Games\SnowRunner` when you report a problem in Issues. The second
one lists what was done with each gearbox.

## More mods

- **Overdue Maintenance**, a QoL and bugfix pack: https://github.com/skoinks/overdue-maintenance
- **Sideloader**, the mod loader by itself: https://github.com/skoinks/sideloader

## Source and terms

This repo has the downloads and the bug reports, not the source code.

Gearbox Overhaul is free to use. Please don't reupload or modify it. Link here instead. Shift patterns you draw with the designer are
yours, and you can ship them in your own mods.

It's a fan project. It isn't made or endorsed by Saber Interactive or Focus Entertainment.
