# Changelog

## 1.31

- Fixed: the brakes came on and let go a second late on every truck. They now start at once, and how fast they reach full goes by the truck's weight: at once on a scout, 0.6 seconds on the heaviest trucks.
- Fixed: the brake on a controller's trigger or a pedal follows how far you press it.
- New option Gradual clutch, on by default. The clutch takes hold bit by bit, and the throttle decides if it's smooth, shudders and stalls, or lurches. Let go at high revs and it's quick, at idle it's gentle. With a key or a button, tap to keep it slipping. A trigger or a clutch pedal sets it directly.
- Fixed: trucks that didn't creep in their lowest gears, or only after a push. Creeping carries on when you let go of the throttle, and works with Gearbox Autopilot when Clutch is off.
- Revving in neutral or with the clutch in builds up the engine's pull, so letting go at high revs is a quick launch. Works with Next Gen Gameplay too.
- Fixed: with Next Gen Gameplay, tapping the clutch quickly could leave the truck in neutral.
- Progressive pedals also builds up a throttle on a controller's button.
- New option Creep in gear, on by default. Off: the truck waits for the throttle, in D too.
- New option Wheel shifter layout. The lever is drawn as your wheel's shifter, so the picture and your hand agree on every truck. Or keep the truck's real pattern, and your shifter follows the picture.
- The readme has a step by step guide for steering wheels. Thanks to Viri-spain.
- The newest loader.

## 1.30

- Fixed: a bad line in a player's gearboxes file no longer stops the game while it loads.
- Fixed: the ring for reverse and park works on a controller. Hold the clutch, tap the D-pad up or down, then move the stick.
- D-pad up with the clutch held switches the range both ways. D-pad down still works.
- On 13-speeds the splitter is locked in low range, as on the real gearbox.
- Automatic and Gearbox Autopilot: with the throttle down they no longer stay in a gear when the speed stops rising and the next gear can hold it. On a hill, a gear that didn't hold isn't tried again for a while.
- A short bar on the shift pattern marks a stiff gate, such as the one between the halves of Double H.
- The newest loader (Sideloader 1.31).

## 1.29

- New option Show automatic shifts, on by default. Off: with the HUD hidden, the shifter stays hidden when an automatic or the Gearbox Autopilot changes gear.
- MODS has a tab for each kind of mod instead of one long list, with each mod's keys under its options.
- The newest loader (Sideloader 1.30).

## 1.28

- No sound of a shift lever when the truck changes gear by itself. You still hear it when you move the lever.
- The newest loader (Sideloader 1.29).

## 1.27

- A tenth shift pattern, **Manumatic**: P, R, N and D, with a place M beside D. In M the truck keeps its gear, and a push to + or - goes one
  gear up or down.
- The key Automatic on or off is now called **Gearbox Autopilot**.
- New option Gearbox Autopilot stays on: after a gear you pick yourself, the truck goes back to shifting by itself. Off by default.
- The Tatra 805's reverse is where the plate in its cab has it.
- The newest loader (Sideloader 1.28).

## 1.26

- Installs through Spotter Launcher too. Add Sideloader there as well.
- The newest loader (Sideloader 1.27).

## 1.25

- The Chevrolet Kodiak C70 has the gearbox drawn on its lever: 4 gears, with a button for the high and low axle. Thanks to Ruby_ for the report.
- The newest loader (Sideloader 1.26).

## 1.24

- New: H shifters on steering wheels work like the lever: 1st to 6th, reverse, and neutral out of gear. The game's shifter presets for the
  Logitech G920 and G923 need no setup. For others, set each gear once in the list of keys. Thanks to Viri-spain for reporting it.
- New: all of the mod's keys can go on steering wheel buttons too, such as the range and the splitter.
- Fixed: with the game's Logitech shifter presets, 2nd and 3rd were swapped and 6th was neutral.
- Fixed: with some ASI loaders the mod didn't start, or only on some starts of the game.
- Fixed: the Burlak 6x6 and the Ford F750 had no low range with their own gearbox.
- Fixed: low range was too slow on many modded gearboxes. The slowest one is now only on those named offroad, fine-tune or crawl. The Highrange
  of the HIB Billert M816 and the Multipurpose of the Mack Defense M917 have the usual one too.

## 1.23

- Fixed: the automatic shifted up without a break on trucks with 18 gears. It skips gears now, so every shift changes the revs.
- Real gearboxes, corrected on nine trucks: International HX520 (Allison 6-speed automatic, by the pedals and buttons in its cab), Azov 43-191
  Sprinter (ZF 16-speed), Derry Savior (Allison 7-speed automatic), Wortek 250T (the Thornycroft Antar's 12 gears on two levers), PLAD 450
  (Allison 6-speed automatic), PLAD 440 (ZF 6-speed), Mercer 6x6R 230 (Berliet 5-speed), Avenhorn A15 (Fuller 13-speed) and Futom 7290RA (the
  CLAAS Xerion's stepless ZF, as an automatic with 23 close steps).
- Thanks to Ronnie1910, whose mod [Real Life Trucks Names](https://mod.io/g/snowrunner/m/real-life-trucks-names) catalogs which real truck
  each one in the game is. It helped to confirm these. Nothing from it is used in this mod.
- With Gauges Overhaul, the gear indicator shows L in neutral and reverse too when the transfer case is in low.

## 1.22

- New: the mod follows the game's language, with 11 translations next to English. They're made by AI, and corrections are welcome.
- Fixed: with Next Gen Gameplay support on, Next Gen Gameplay's own keys for gears and AWD didn't work or were undone. Now they work and the
  levers follow them, also when its automatic shifts.

## 1.21

- Real gearboxes, corrected to match the lever and pedals in the truck's cab: the GMC Brigadier 8000, Kenworth C500, Navistar 5000-MV and
  Azov 5319 are automatics, the Mack Pinnacle and Caterpillar CT680 are manuals, and the PLAD 450 has an 8-speed semi-automatic.
- Fixed: Gearbox and axle sound didn't change the whine in reverse. Off silences it now.

## 1.20

- Synchros: a new option, on by default. Each gear needs a short push before it goes in, and a gear too low for your speed has to be forced.
- Shifter vibration: a new option. On a controller you feel the gates, the synchros, the clutch, the ring and the range switches, one shake for
  a gear and two taps for a miss. It also shakes when the gearbox grinds or the engine is about to stall.
- Throttle starts the engine: a new option, off by default. After a stall, let go of the throttle and press it again.
- Fixed: a truck started in neutral for the first time got a small shove forward.
- A message in the game when the new gears and low range can't work, such as on another version of the game.

## 1.19

- Sound, rebuilt: the engine is louder and set for each truck, and the gearbox, axles and turbo no longer cover it. Russian trucks have a
  clear gearbox whine, the rest mostly the transfer case.
- Turbo sound: a new option. Off, Quiet, Normal or Loud. Before, no option changed the turbo.
- Low range is slower on Offroad and Fine-tune: 4 and 5 times slower than high range. Highrange stays at 2.61.
- Stall warning: the game's dial with the falling needle shows when the engine is about to stall, and a mark shows when it has. It can be
  switched off.
- Low gear warning: with the clutch key held, the gears too low for your speed are red, and picking one says so. It can be switched off.
- Towing damage no longer counts trucks carried on a trailer or other players' trucks.
- Fixed: letting go of the fork key in forklift mode could damage the gearbox.
- Fixed: the gears remembered for one save could overwrite another's.
- Your own gearbox files: a truck can use a gearbox from any of them, and a mistake on one line no longer stops the rest.
- Fixed: the mods didn't load with some versions of `initial.pak` rebuilt by other mods, with the message "not back to back with the entry
  before it". Next Gen Graphics is likely one of them.
- If one mod fails or two clash, the others keep working.
- The README has the launch options for Linux and Steam Deck.

## 1.18

- Gearbox and axle sound: the gearbox whines with the engine's revs, louder in low gears and under load, and the axles and the transfer case
  whine with speed. Russian trucks have the louder gearbox. Off, Quiet, Normal or Loud. Not used with Next Gen Gameplay support.
- The engine's sound rises and falls more with the revs, and shifting up is no longer louder in higher gears.
- Automatic: the places are labelled left and right in turns, so the labels have more room.
- The ENGINE button lights up in the same colour as the game's AWD and diff lock.
- In MODS, a key can have almost any controller button, or two pressed together, B, X, View and the triggers too. The message that the game
  uses a button is gone. On a key's row, hold left for the original button or right for none.

## 1.17

- The same loader as Overdue Maintenance 1.17, whose new Controller buttons mod needs it. Nothing else has changed.

## 1.16

- Fixed: with another plugin that gives the game its own `initial.pak`, such as Every Log Counts, that plugin's changes were lost, and a save
  that needs them could crash. The mods now go on top of them.

## 1.15

- Controller: the range and the splitter are on the D-pad with the clutch held. Up and down for the range, right and left for the splitter.
  Hold it down for the reverse ring.
- Fixed: on gearboxes with a range or a splitter, LB + X and LB + B did those instead of AWD and the headlights. They're the game's again.
- Fixed: in the controller layout with the clutch on the right stick press, the same press switched levers. There it's the left stick now.
- Fixed: the range and splitter's label above the pattern was cut off, so the splitter's L or H didn't show.

## 1.14

- Fixed: the mods didn't load ("the game's way of opening files wasn't found") with a second ASI loader or another plugin that opens files.
- Shift patterns with four or more columns are wider, so the gears are further apart and easier to hit.
- With the stick or Mouse swipe, the lever's speed sideways follows how far apart the gears are. The same push passes as many gears on every
  truck, so one sensitivity suits them all.

## 1.13

- Ring for reverse and park: switch it off and the lever goes into reverse, and the automatic's P and R, without holding a second button.
- Brake for reverse and park: those places need the brake pedal held, like in a real automatic. Off by default.
- Stall in high gears: a gear too high for the speed stalls the engine. First gear and low range don't. It works with Next Gen Gameplay too,
  where its clutch would keep the engine going in any gear. On by default.
- Options that another one turns off are greyed out in the menu, and their descriptions say why. For example, Next Gen Gameplay support greys
  out Engine braking.
- Real gearboxes is now on by default, also for you if you never changed it. The game's trucks can get another number of gears and another
  shift pattern. Switch it off in the main menu's MODS and restart to go back.
- The guide for Next Gen Gameplay now says to set its Driven with to Pad or Keyboard. On Wheel pedals, where it starts, it refuses every gear
  picked with this mod.
- Fixed with Next Gen Gameplay: a 16-speed or 18-speed with low range had more gears than it can read, so none worked. With Next Gen Gameplay
  support on, those now have one long range that starts as low.

## 1.12

- Fixed the mod not working when another mod's loader starts it early, for example in a setup with Spotter. Thanks to Ruby_ for reporting
  it and testing the fix.
- The shifter no longer disappears until you press the clutch key again.
- The lever no longer slips out of gear from a tiny move of the mouse or stick. Taking it out needs a definite push, and a lever let go
  almost in a gear goes in.
- With **Stick moves place to place**, letting go of the clutch key while the lever is still moving no longer drops you in neutral.
- With **Automatic**, a gear picked with the shift buttons no longer jumps back to D when you hold the clutch key.
- Going into forklift mode with the clutch key held no longer leaves the lever held.

## 1.11

- Real gearboxes: each of the game's 120 trucks gets the number of gears, their spacing and the shift pattern of its real gearbox. Off by
  default, and needs a restart. REAL_GEARBOXES.md lists them all and marks the 96 that are partly a best guess.
- Pick the gearbox for any truck, modded ones too, with a line in a text file.
- Shift pattern's description shows the id of the truck you're in and which gearbox it has.
- A pattern can have two levers besides the gearbox and the transfer case. The Kirovets K-700 has its real three.
- The MODS tab in the in-game Settings also lists the options that need a restart, greyed out. Change them in the main menu.

## 1.10

- A MODS tab in the in-game Settings: change options and keys while you play. MODS in the main menu is still there.
- A new Shift pattern goes on the truck you're in right away.
- Switching the whole mod on or off needs a restart, and its description now says so. That switch and Rework modded trucks' gears are only in
  the main menu.

## 1.9

- Automatic on or off: a key that has the truck shift by itself on any pattern. Shift by hand to take over.
- Pick the lever before the clutch: D-pad left + right stick press, or the AWD key with Mouse swipe, and the clutch goes straight to it.
- Hold brake to reverse works without Shift gears with buttons too.
- Shift pattern has the nine useful patterns, with the most used ones first. Your choice is kept. Wave, Spiral, Star, Rotary, Zigzag and
  Figure eight are gone from the list, but modders can still use them for a truck.
- Fixed: with the Automatic pattern, the gear up button went from N into 1st by hand, not into D, and the buttons couldn't reach P. They
  now go P, R, N, D.

## 1.8

- Shift gears with buttons: go up and down through the gears with two buttons, on any pattern, on the keyboard or a controller. Off by
  default.
- Hold brake to reverse: with the buttons on, holding the brake when stopped goes into reverse. Off by default.

## 1.7.1

- New name: Gearbox Overhaul. It was Real transmission. The files and your settings carry over.

## 1.7

- Automatic shift pattern: P R N D 3 2 1.
- Mouse swipe: hold the clutch key and move the mouse to move the lever, with no cursor.
- Shifter sensitivity sideways and up and down, for the stick and Mouse swipe.
- Stick moves place to place: a push sends the knob to the next gear that way.
- AWD button reaches low range can be switched off, so the AWD button only switches 2H and 4H.
- The sequential has R and N as places of their own, gated like a real one.
- A knob let go between two gears stays there, in neutral.
- For modders: your own transfer case lever, and a second lever with its own ratios. A second sample gearbox shows both.
- Many fixes, among them forklift mode, Next Gen Gameplay support and a worn gearbox's shifter.

## 1.6

- Shift patterns of any shape, 14 built in. Modders can give a truck its own with the pattern designer.
- On a controller, press the right stick with the clutch held to move to the transfer case and a second lever. The AWD button moves
  the transfer case on controllers and wheels.
- Next Gen Gameplay support.
