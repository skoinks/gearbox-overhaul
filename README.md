# Gearbox Overhaul

![Gearbox Overhaul](images/banner.png)

Real gear shifters for SnowRunner. An H shifter and a transfer case lever replace the automatic and the gear selector, with a mouse, a
controller or a steering wheel. There are nine shift patterns, including a sequential and an automatic, or each truck can have its real
gearbox. Your game files are not changed.

![The nine shift patterns](images/patterns.gif)

## Videos

**Manual:** an H pattern, with a shift to low range

https://github.com/user-attachments/assets/31f70a26-9c35-4d84-9712-516a4945bab6

**Automatic**

https://github.com/user-attachments/assets/f1277647-8e0a-464c-b253-d62beef68db5

**Sequential**

https://github.com/user-attachments/assets/65a796a2-194b-44c2-a7fc-43727f2340a5

## How it works

The mod takes the gearbox your truck already has and makes it a manual. There is nothing to buy or fit: every gearbox is converted as the
game loads, including the ones on modded trucks.

![What each of the game's gears becomes](images/controls.png)

- **The game's trucks get their real number of gears.** See [Real gearboxes](#real-gearboxes). The slowest and the fastest gear keep the
  speed of the gearbox you fitted.
- **Modded trucks keep their number of gears.** A 4-speed gets a 4-speed shifter and an 8-speed gets an 8-speed shifter. The gears between the
  slowest and the fastest are spaced evenly: each is the same number of times faster than the last. The game's trucks get this too with
  Real gearboxes off.
- **High is gone as a separate gear.** If the gearbox had it, the top gear is an overdrive, 20% faster than the one below.
- **L-, L and L+ are gone too.** In their place, the transfer case has a low range with every gear in it.
- **The diff lock works in any gear,** not only in the lowest.
- **No random drops to neutral.**

![The gears of an Offroad gearbox before and after](images/gears.png)

Better gearboxes from the garage still matter: they have more or faster gears, and low range.

| Gearbox in the garage | Low range |
|---|---|
| Offroad, Highrange, Fine-tune, Highway, Freeway, Multipurpose, Advanced Special | Has low range |
| Stock, Balanced, Special, Custom | No low range |

These are the game's own names. A modded gearbox gets low range if it has the game's low gear, unless it's named as a default one.
To keep a modded truck's own gears and only add low range, switch off **Rework modded trucks' gears** in the main menu's
MODS and restart the game.

## Real gearboxes

**Real gearboxes** gives each of the game's 120 trucks the number of gears, their spacing and the shift pattern of its real gearbox. The
Western Star 6900 TwinSteer gets a Fuller 18-speed with a range and a splitter, the ANK MK38 an Allison automatic, and the Kirovets K-700
its three levers. It's on by default. To keep each truck's number of gears from the game, switch it off in the main menu's MODS and restart
the game.

You can also pick the gearbox for any truck yourself, modded ones too, with one line in a text file.

[Real gearboxes](REAL_GEARBOXES.md) lists what every truck gets and how to write the file. It also marks how sure each one is: 24 trucks
are backed by sources, and for the other 96 the truck, its gearbox or its pattern is partly a best guess.

## Requirements

- SnowRunner on PC. Tested on the Steam version.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the options and keys. While you play, they're in Settings > MODS. Options
   that need a restart are greyed out there. An option that another one turns off is greyed out too, and its description says why.

To update, copy the new `scripts` folder over the old one, also over Real transmission (the old name). Your settings are kept.

To uninstall, delete `scripts\sr_gearbox.asi` and `scripts\srmods\real_transmission.srmod`. If you use no other Sideloader mods, delete
`scripts\srloader.asi` and `scripts\srmods` too.

## Driving

Hold the game's **Clutch** key (Left Shift, or LB) to shift. [Features and controls](CONTROLS.md) lists every feature and key.

- **Mouse:** hold the clutch key and drag the knob. To the left of the shifter is the transfer case: 2H, 4H, N and L.
- **Controller:** hold the clutch and move the right stick. Press the stick to move to the transfer case and back. The AWD button
  switches 2H and 4H; pressed again soon after, it goes on to N and L. To lose less time without drive, pick the lever first: D-pad left +
  right stick press, and the clutch then goes straight to it.
- **Steering wheel:** the game's gear inputs work. Low 1 to 3, Auto and High pick 1st to 5th, and High again goes up a gear.
- **Ring and switches** (range, splitter, reverse ring): Z, or the right mouse button while the cursor is up. H is a second switch. On
  a controller it's X or B with the clutch held.

With a gear in and the clutch up, the engine drives the wheels: it holds the truck on a slope, pulls away at idle and stalls if you
brake to a stop. Shifting into a gear too low for your speed damages the transmission. In forklift mode the clutch key works the
forks and the game's automatic drives.

## Where is low range?

On the transfer case, the small lever to the left of the shifter. In 4L (2L on a truck without AWD) you have all the
same gears again, 2.61 times slower.

- **Mouse:** hold the clutch key and drag that lever down to 4L.
- **Controller:** press X (AWD), then again soon after to go on to N and 4L. Or hold LB, press the right stick to switch levers and move
  it to 4L.
- **Steering wheel:** the AWD button, as on a controller.

**No 4L or 2L on the lever?** That gearbox has no low range. Fit one that does, from the list in [How it works](#how-it-works).

## Shift patterns

**Shift pattern** in the MODS screen puts one of the nine patterns above on every truck, fitted to its number of gears. **The truck's own** keeps the usual H,
the pattern a modder made for that truck, or its real one unless **Real gearboxes** is off.

**Automatic** never stalls and takes no shift damage. Going to or from P and R needs the ring, unless you change that in the options.

**Any other pattern can shift by itself too.** Press Numpad * (D-pad left + RB on a controller) and the truck does the shifting, with an A
beside the gear. Shift by hand at any time, with the lever or the buttons, and you have it back. It's off each time you get in a truck. The
key can be changed in MODS.

## Options

- **Mouse swipe:** no cursor while the clutch key is held. Moving the mouse moves the lever, and the AWD key picks which lever.
- **Shift gears with buttons:** go up and down through the gears with two buttons instead of the lever, on any pattern, with no clutch or
  ring. Off by default.
- **Ring for reverse and park:** off, the lever goes into a locked reverse, and the automatic's P and R, without holding the ring.
- **Brake for reverse and park:** those places need the brake pedal held. With both on it takes both. Not used with
  Hold brake to reverse. Off by default.
- **Hold brake to reverse:** holding the brake when stopped goes into reverse. Off, you shift into reverse yourself.
- **Stick moves place to place:** a push on the stick, or a swipe, sends the knob to the next gear that way.
- **Shifter sensitivity sideways** and **up and down:** how far to move the stick or the mouse.
- **Stall in high gears:** with the clutch up, the engine stalls when the truck is too slow for the gear. First and low range don't. Off by
  default.
- **Clutch**, **Engine braking**, **Money shift damage** and the rest switch single features off.

## With Next Gen Gameplay

1. In Next Gen Gameplay's menu, set the gearbox to **Mod gearbox**.
2. On its Controls tab, set **Driven with** to **Pad** or **Keyboard**. It starts on Wheel pedals, and then it refuses every gear you pick
   with this mod.
3. Leave its own **Clutch** without a key and **Require clutch** off, as they start. Use this mod's clutch key.
4. In this mod's options, switch on **Next Gen Gameplay support** and restart the game.

This mod then only picks the gears, the range and the transfer case, and Next Gen Gameplay does the engine and the rest. By itself it slips
the clutch to keep the engine going in every gear. **Stall in high gears**, on by default, leaves that to first and low range. Its dial counts
low and high gears as one list, so high 2 on a 6-speed shows as 8.

It can't read a gearbox with more than 30 gears, so trucks with 16 or more get no low range with it. With a gearbox that has low range, their
own gears start that low.

## For modders

A truck can have its own shift pattern, drawn in the pattern designer. There is no code to write: the result is one tag in your gearbox
file. Without this mod, players get a normal truck.

![The shift pattern designer](images/designer.png)

You can make:

- any pattern, with straight or curved lines, rings, stiff and one-way gates, and range and splitter switches
- a second lever, with its own ratios if you want an auxiliary box, and a third one written by hand
- your own transfer case lever
- low range, with a ratio you choose

The `for_modders` folder in the zip has:

- **shift_pattern_designer.html:** the designer. It opens in a browser, works offline, and lets you try the shifter as you draw.
- **[guide.txt](for_modders/guide.txt):** how to make a pattern and put it in your truck, and what every setting does.
- **[sample_gearbox.xml](for_modders/sample_gearbox.xml):** two finished gearboxes, a 10-speed range box and a 5-speed with an auxiliary
  lever and its own transfer case.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **The mod is missing:** the message at startup says why. After a game update, it may need an update too.

Report problems in Issues and attach `srloader.log` and `sr_gearbox.log` from `Documents\My Games\SnowRunner`.

## Terms

Free to use. Please don't reupload or modify it. Patterns you draw with the designer are yours to ship in your mods. The source code is
not included.

See also [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance), [Tank Tracks](https://github.com/skoinks/tank-tracks) and
[Sideloader](https://github.com/skoinks/sideloader).

Not affiliated with Saber Interactive or Focus Entertainment.
