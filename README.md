# Gearbox Overhaul

![Gearbox Overhaul](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

Real gear shifters for SnowRunner. An H shifter and a transfer case lever replace the automatic and the gear selector, with a mouse, a
controller or a steering wheel. There are ten shift patterns, including a sequential and two automatics, or each truck can have its real
gearbox. With a controller you feel the lever in your hands. Your game files are not changed.

![Nine of the shift patterns](images/patterns.gif)

## Videos

**Manual:** an H pattern, with a shift to low range

https://github.com/user-attachments/assets/31f70a26-9c35-4d84-9712-516a4945bab6

**Automatic**

https://github.com/user-attachments/assets/f1277647-8e0a-464c-b253-d62beef68db5

**Sequential**

https://github.com/user-attachments/assets/65a796a2-194b-44c2-a7fc-43727f2340a5

## Feel the gears

With a controller, the shifter vibrates like a real one:

- **Gates:** a light touch as the lever passes each one.
- **Synchros:** you push against the gear until it gives, longer the further it is from your speed. A gear too low for your speed has to be
  forced.
- **In gear:** one shake when it goes in, two taps when it misses or jumps out.
- **Clutch:** you feel it bite as it comes up.
- **Ring, range and splitter:** each switch clicks.
- **Trouble:** it shakes when the gearbox grinds and when the engine is about to stall.

**Shifter vibration** in MODS sets it to Light, Normal, Strong or Off. It needs Vibration on in the game's settings.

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
| Fine-tune | The slowest: 5 times slower than high range |
| Offroad, Special Offroad, Advanced Special, SnowRunner | Slow: 4 times slower |
| Highrange, Highway, Freeway, Multipurpose, Sport, Archaic | 2.61 times slower |
| Stock, Balanced, Special, Custom | No low range, except on the Burlak 6x6 and the Ford F750: 2.61 times slower |

Offroad and Fine-tune are for crawling, Highrange is for speed. These are the game's own names. A modded gearbox gets low range if it has
the game's low gear, unless it's named as a default one and has no L-. It's 2.61 times slower, or 4 to 5 times if the name says offroad,
fine-tune or crawl.
To keep a modded truck's own gears and only add low range, switch off **Rework modded trucks' gears** in the main menu's
MODS and restart the game.

## Real gearboxes

**Real gearboxes** gives each of the game's 120 trucks the number of gears, their spacing and the shift pattern of its real gearbox. The
Western Star 6900 TwinSteer gets a Fuller 18-speed with a range and a splitter, the ANK MK38 an Allison automatic, and the Kirovets K-700
its three levers. It's on by default. To keep each truck's number of gears from the game, switch it off in the main menu's MODS and restart
the game.

You can also pick the gearbox for any truck yourself, modded ones too, with one line in a text file.

[Real gearboxes](REAL_GEARBOXES.md) lists what every truck gets and how to write the file. It also marks how sure each one is: 27 trucks
are backed by sources, and for the other 93 the truck, its gearbox or its pattern is partly a best guess.
If you find a mistake, please open an issue here or leave a comment on mod.io. A manual, a data sheet or a photo of the shift pattern
helps a lot.

## Requirements

- SnowRunner on PC, Steam or Epic. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the options and keys. While you play, they're in Settings > MODS. Options
   that need a restart are greyed out there. An option that another one turns off is greyed out too, and its description says why.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one, also over Real transmission (the old name). Your settings are kept.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\sr_gearbox.asi` and `scripts\srmods\real_transmission.srmod`. If you use no other Sideloader mods, delete
`scripts\srloader.asi` and `scripts\srmods` too.

## Driving

Hold the game's **Clutch** key (Left Shift, or LB) to shift. [Features and controls](CONTROLS.md) lists every feature and key.

- **Mouse:** hold the clutch key and drag the knob. To the left of the shifter is the transfer case: 2H, 4H, N and L.
- **Controller:** hold the clutch and move the right stick. Press the stick to move to the transfer case and back. The AWD button
  (LB + X) switches 2H and 4H; pressed again soon after, it goes on to N and L. To lose less time without drive, pick the lever first: D-pad left +
  right stick press, and the clutch then goes straight to it.
- **Steering wheel:** an H shifter moves the lever: six gears, reverse, and neutral when it's out of gear. The clutch pedal is the clutch.
  [Setting it up](#steering-wheel-shifter).
- **Ring and switches** (range, splitter, reverse ring): Z, or the right mouse button while the cursor is up. H is a second switch. On
  a controller, hold the clutch and use the D-pad: up switches the range and down puts it in low, right and left work the splitter. A tap up or
  down lifts the ring.

With a gear in and the clutch up, the engine drives the wheels: it holds the truck on a slope, pulls away at idle and stalls if you
brake to a stop. Shifting into a gear too low for your speed damages the transmission. In forklift mode the clutch key works the
forks and the game's automatic drives.

With **Gradual clutch** the clutch takes hold bit by bit. Rev up and let go for a quick launch, or let go at idle for a gentle start. Give
it enough throttle in a high gear or the engine shudders and stalls; a lot of throttle from standing makes the truck lurch. With a key or a
button, tap it while the clutch comes up to keep it slipping. A clutch pedal sets it directly, and so does a controller's trigger if Clutch
is set to one.

## Reverse on a controller

Hold LB and move the right stick to R. On these patterns R is locked, so tap the D-pad up or down first:

- **Automatic and Manumatic:** tap the D-pad, then push the stick up from N or D to R. Another tap and push goes on to P. To go back to D, tap
  and pull the stick down. From P to D, keep the D-pad held while you pull.
- **Ring for reverse:** tap the D-pad, then move the stick right to the last slot and down.
- **Sequential:** tap the D-pad, then move the stick left to N and down.

One tap opens one lock. It closes when the lever is through or you let go of LB.

On all other patterns R has no lock, also where the D-pad works the range or the splitter: move the lever to R like any other gear.

To go without the lock, switch off **Ring for reverse and park**. With **Hold brake to reverse** you don't need the lever for it.

## Steering wheel shifter

1. **Settings > General:** pick the steering wheel as your controller.
2. **Settings > Steering Wheel:** set the throttle, brake and clutch pedals, then your buttons. For a Logitech G920 or G923, pick the preset with
   the shifter and skip step 3.
3. **MODS > Gearbox Overhaul:** press the row **Shifter: 1st gear** on the keyboard side and put your shifter in 1st. Do the same for the other
   gears and reverse. Go by the places on your own shifter, not by the picture on the screen:

   | | | |
   |---|---|---|
   | 1st | 3rd | 5th |
   | 2nd | 4th | 6th |

4. **Range and splitter:** set **Range or ring on the lever** and **Second switch on the lever** to buttons on your wheel. On a pattern with
   more than six places and no switch, the first of them goes on to the places after the sixth.
5. **AWD:** the AWD button works the transfer case, as on a controller.

**Wheel shifter layout** sets how the lever is drawn:

- **My shifter's:** every truck's gears sit as on your shifter, with 1st at the top left. The range and the splitter stay.
- **The truck's:** each truck keeps its real pattern and your shifter follows the picture, place by place. 1st can be in another place on each
  truck. A pattern that doesn't fit three columns is drawn the first way.

On automatic patterns any forward gear is D. Separate USB shifters work if the game sees them, or if they type keys.

You can also leave the Shifter rows empty and use the game's own gear inputs in Settings > Steering Wheel: Low-, Low, Low+, Auto and High pick 1st
to 5th, and High again goes up a gear. Tested this way with a Logitech G27: reverse at the top left and 1st under it, with Shift pattern on
Range box. Thanks to Viri-spain for that guide.

If something is off:

- **Buttons do what they would on a controller:** check step 1.
- **The wrong gear goes in:** set the Shifter rows again by your shifter's own places.
- **No neutral:** the shifter has to hold its button down while it's in gear.

## Where is low range?

On the transfer case, the small lever to the left of the shifter. In 4L (2L on a truck without AWD) you have all the
same gears again, 2.61 to 5 times slower. [How it works](#how-it-works) lists them.

- **Mouse:** hold the clutch key and drag that lever down to 4L.
- **Controller:** hold LB and press X (AWD), then again soon after to go on to N and 4L. Or hold LB, press the right stick to switch
  levers and move it to 4L.
- **Steering wheel:** the AWD button, as on a controller.

**No 4L or 2L on the lever?** That gearbox has no low range. Fit one that does, from the list in [How it works](#how-it-works).

## Shift patterns

**Shift pattern** in the MODS screen puts one of the ten patterns on every truck, fitted to its number of gears. **The truck's own** keeps the usual H,
the pattern a modder made for that truck, or its real one unless **Real gearboxes** is off.

**Automatic** never stalls and takes no shift damage. Going to or from P and R needs the ring, unless you change that in the options.

**Manumatic** is the same with P, R, N and D, and a place M beside D. In M the truck keeps its gear, and a push to + or - goes
one gear up or down. Back in D it shifts by itself again. - does nothing at a speed too high for the lower gear.

**Any other pattern can shift by itself too.** Press Numpad * (D-pad left + RB on a controller) and the truck does the shifting, with an A
beside the gear. Shift by hand at any time, with the lever or the buttons, and you have it back. It's off each time you get in a truck. The
key can be changed in MODS.

## Options

They're in the main menu's MODS > Gearbox Overhaul, and in Settings > MODS while you play. Two need a restart: **Real gearboxes** and
**Rework modded trucks' gears**. Restart after changing **Next Gen Gameplay support** too.

**Shifter**

| Option | Default | What it does | When to use it |
|---|---|---|---|
| Shift pattern | The truck's own | Which pattern the lever moves in. A pattern picked here goes on every truck | Leave it for the real or usual pattern. Pick Automatic or Sequential for easier driving |
| Ring for reverse and park | On | A locked reverse, and an automatic's P and R, need the ring: hold Z or the right mouse button, or tap the D-pad up or down with the clutch held | Off if you don't want a second button for reverse |
| Brake for reverse and park | Off | The same places need the brake pedal held. With the ring on too, both | On for a brake lock like a real automatic's. Not used with Hold brake to reverse |
| Real gearboxes | On | The game's trucks get the number of gears and the pattern of their real gearbox | Off to keep the number of gears each truck has in the game |

**Moving the lever**

| Option | Default | What it does | When to use it |
|---|---|---|---|
| Mouse swipe | Off | No cursor while the clutch key is held: moving the mouse moves the lever. The AWD key picks which lever | On if dragging the knob with a cursor is too slow |
| Stick moves place to place | Off | A push on the stick, or a swipe, sends the knob to the next place that way | On if you miss gears with the stick or Mouse swipe |
| Shifter sensitivity sideways, up and down | 5 | How far the lever moves for a move of the stick or the mouse, from 1 to 10. The same push passes as many gears sideways on every truck. Doesn't affect dragging | Lower if the lever overshoots, higher if it takes too long a move |
| Lever switch button | Right stick | With the clutch held on a controller, this button moves the stick to the next lever | Left stick or Off if you press it by accident |
| AWD button reaches low range | On | On a controller, pressing AWD again soon after goes on from 4H to N and then low range | Off if you end up in N or low range by accident |

**Easier shifting**

| Option | Default | What it does | When to use it |
|---|---|---|---|
| Steering wheel shifter | On | The shifter on your steering wheel moves the lever, and out of gear is neutral | Off if you'd rather use the game's gear inputs |
| Wheel shifter layout | My shifter's | The lever is drawn as your wheel's shifter, or as the truck's real pattern with your shifter following it | The truck's for real patterns. [More about it](#steering-wheel-shifter) |
| Shift gears with buttons | Off | Two buttons go up and down through the gears, with no clutch or ring, on any pattern | On for paddles or quick shifting. The lever still works |
| Hold brake to reverse | Off | Holding the brake when stopped goes into reverse, and the brake then drives backwards. Hold the throttle when stopped to go forward | On to back up as in the normal game |
| Gearbox Autopilot stays on | Off | For the Gearbox Autopilot key. After a gear you pick yourself, the truck goes back to shifting by itself: after 5 seconds, or as soon as you go from reverse to a forward gear | On if you use the automatic key and shift into reverse by hand |
| Show automatic shifts | On | With the HUD hidden, the shifter shows for a moment when the gear changes. Off, it stays hidden with an automatic or the Gearbox Autopilot | Off if you play with the HUD hidden |

**Driving**

| Option | Default | What it does | When to use it |
|---|---|---|---|
| Clutch | On | In gear with the clutch up, the engine holds the truck on a slope, pulls away at idle, and stalls if you brake to a stop | Off for gears without stalling. The clutch key still works the lever |
| Gradual clutch | On | The clutch takes hold slowly when pulling away, and faster in a shift. Let go at high revs and it grabs at once. A throttle on a key or a button builds up slower while it does. The throttle decides if it's smooth, shudders and stalls, or lurches. A trigger or a pedal sets it directly | Off for a clutch that's in or out. Needs Clutch |
| Creep in gear | On | In gear with no pedal pressed, the truck slowly pulls away. The lowest gears pull the hardest | Off to wait for the throttle |
| Throttle starts the engine | Off | With the engine off, pressing the throttle starts it. After a stall, let go and press again | On if you don't want to press the engine key after a stall. With Clutch off the pedals always start it |
| Stall in high gears | On | The engine stalls if the truck stays too slow for the gear for a second. First gear, reverse and low range don't stall this way | Off if you want to pull away in any gear |
| Stall warning | On | The game's dial with a falling needle shows when the engine is about to stall, and its mark over the cab when it has | Off for no warning |
| Low gear warning | On | With the clutch key held, the gears too low for your speed are red on the lever. Picking one says so on the right of the screen | Off for no warning. Needs Money shift damage |
| Synchros | On | Each gear needs a short push before it goes in, longer the further its speed is from the last gear's. A gear too low for your speed has to be forced for about a second. Let go too early and you're in neutral | Off if you want the lever to go straight in |
| Shifter vibration | Normal | On a controller you feel the gates, the synchros, the clutch coming up, the ring and the range and splitter switches. One shake when a gear goes in, two taps when it misses or jumps out. It also shakes when the gearbox grinds or the engine is about to stall. Off, Light, Normal or Strong | Light or Strong, to taste. Needs Vibration on in the game's settings |
| Progressive pedals | On | From a key or a button the throttle builds up over a moment. The brake builds up by the truck's weight, also on a controller or a wheel: at once on a scout, over 0.6 seconds on the heaviest trucks | Off for full throttle and brakes at once |
| Engine braking | On | Off the throttle downhill in gear, the engine holds the truck back. Lower gears hold harder | Off to roll freely. Needs Clutch |
| Shift momentum | On | The truck keeps its speed through a shift | Off for harder shifts in mud and uphill. Needs Clutch |
| Gearbox and axle sound | Normal | The gearbox whines with the engine's revs, louder in low gears and under load. The axles and the transfer case whine with speed. On Russian trucks you hear the gearbox clearly, on the rest mostly the transfer case. Also sets the whine in reverse | Quiet, Loud or Off, to taste |
| Turbo sound | Normal | The turbo builds up with revs and throttle and drops when you lift off. Only on trucks with a turbo sound | Quiet, Loud or Off, to taste |

With **Automatic** or **Manumatic**, Stall in high gears, Engine braking, Shift momentum and Money shift damage do nothing.

**Damage and modded trucks**

| Option | Default | What it does | When to use it |
|---|---|---|---|
| Money shift damage | On | Shifting into a gear too low for your speed damages the gearbox | Off while you learn the shifter |
| Towing damage | On | Towing a truck with its engine off wears its gearbox, fast if it's in gear | Leave it on and put the truck's transfer case in N before towing, or switch it off |
| Rework modded trucks' gears | On | Modded trucks get evenly spaced gears, like the game's own | Off to keep the gears the modder made. They still get low range |
| Next Gen Gameplay support | Off | This mod only picks the gears, and Next Gen Gameplay does the driving | On only with that mod. See [below](#with-next-gen-gameplay) |

**Keys:** the ring, the second switch, gear up, gear down, Gearbox Autopilot, and picking the lever before the clutch can be changed on the
same screen.
[Features and controls](CONTROLS.md) lists them all.

## With Next Gen Gameplay

**In this mod:** switch on **Next Gen Gameplay support** and restart the game.

**In Next Gen Gameplay's menu:**

| Tab | Setting | Set it to | Why |
|---|---|---|---|
| Gearbox | Gearbox | **Mod gearbox** | Needed |
| Controls | Driven with | **Pad** or **Keyboard** | Needed. On Wheel pedals, the default, it refuses every gear you pick with this mod |
| Gearbox | Ignore shifter | Off | Needed. On, it refuses them too |
| Gearbox | Require clutch | Off | It doesn't see this mod's clutch, so every shift would count as one without it |
| Controls | Clutch | No key | Use this mod's clutch key |
| Controls | Gear up, Gear down, Neutral, Reverse, D, AWD | Your choice | The levers here follow these keys. In low range AWD stays on |
| Gearbox | H shifter | Off | For its own gear keys only |
| Gearbox | Back to D | Never | This mod's lever picks the gear |
| Gearbox | Creep in held gear | On | Off, trucks don't creep in the gears you pick with this mod. The engine stalls if the truck is stuck in gear |

Ignore shifter, Require clutch, Clutch, H shifter and Back to D start that way. The rest of its settings are up to you.

**What changes:**

- Next Gen Gameplay does the engine and the clutch. These options here do nothing and are greyed out: Hold brake to reverse, Gradual
  clutch, Creep in gear, Progressive pedals, Engine braking, Shift momentum, Gearbox and axle sound, Turbo sound, Money shift damage and Towing damage.
- By itself it slips the clutch to keep the engine going in every gear. **Stall in high gears** leaves that to first and low range.
- Its dial counts low and high gears as one list, so high 2 on a 6-speed shows as 8.
- It can't read a gearbox with more than 30 gears, so trucks with 16 or more get no low range. With a gearbox that has low range, their own
  gears start that low.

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

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **The mod is missing:** the message at startup says why. After a game update, it may need an update too.
- **The lever works, but there is no low range and the gears are the game's own:** the gears need the current version of the game,
  and a message says so when you start driving. If yours is another version, update it. `sr_gearbox.log` has the details.

Report problems in Issues and attach `srloader.log` and `sr_gearbox.log` from `Documents\My Games\SnowRunner`.

## My other mods

- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Weather and Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): weather, wipers, smoke, mud and headlights
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Paint Shop Overhaul](https://github.com/skoinks/paint-shop-overhaul): paint for addons, rims and trailers
- [Seat and Mirror Adjustment](https://github.com/skoinks/seat-and-mirror-adjustment): move the driver's seat and turn the mirrors
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Terms

Free to use. Please don't reupload or modify it. Patterns you draw with the designer are yours to ship in your mods. The source code is
not included.

Not affiliated with Saber Interactive or Focus Entertainment.
