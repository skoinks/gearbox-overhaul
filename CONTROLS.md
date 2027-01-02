# Gearbox Overhaul: features and controls

Keys are the game's defaults. Z, H, the gear buttons and the automatic's key can be changed in MODS > Gearbox Overhaul; the rest are the game's own bindings.

## Features

**Shifting**
- A manual H shifter in place of the automatic and the gear selector, plus a transfer case lever: 2H, 4H, N and L.
- Ten shift patterns, picked in Shift pattern: Usual H, Sequential, Automatic, Manumatic, Dogleg, Range box, Splitter, Double H, Twin stick and Ring for
  reverse. The truck's own keeps the usual H, or the pattern a modder made for that truck.
- Real gearboxes: each of the game's trucks gets the number of gears and the shift pattern of its real gearbox. On by default, and changing it needs
  a restart. Your own file can pick the gearbox for any truck. See Real gearboxes.
- Automatic: P R N D 3 2 1. D shifts by itself and shifts down when floored. 3, 2 and 1 hold it to that many gears. P holds
  the truck without the handbrake. It creeps in D and R.
- Gates: a ring for reverse, stiff gates and one-way gates, depending on the pattern. A short bar across the line marks a stiff gate: push a
  moment longer there.
- On a 13-speed the splitter only works in high range and is locked in low.
- Ring for reverse and park, and Brake for reverse and park: what a locked reverse and the automatic's P and R need. The ring, the brake
  pedal, both or neither. With the brake on, the gear buttons need it there too. The brake isn't used with Hold brake to reverse.
- A knob let go between two gears stays there, in neutral.
- A worn gearbox makes the shifter slow and stiff. A broken one stays in neutral.
- Shift gears with buttons: two buttons go through reverse, neutral and the gears one at a time, on any pattern, with no clutch or ring.
  Reverse only goes in when nearly stopped. The transfer case still picks the range. In the automatic they go
  R, N, D, and then up or down takes over from D. Off by default.
- Gearbox Autopilot: a key that has the truck shift by itself on any pattern, with an A beside the gear. Shift by hand, with the lever or
  the buttons, to take over. Press it again to stay in the gear you're in.
- Hold brake to reverse: hold the brake when stopped in a forward gear and it goes into reverse. The brake then
  drives backwards and the throttle brakes. Hold the throttle when stopped to go forward again. Off by default.
- Each truck keeps the gear it was left in, saved with the game.

**Driving**
- Clutch: with a gear in and the clutch up, the engine holds the truck on a slope, pulls away at idle, lurches if it starts in
  gear and stalls if you brake to a stop.
- Gradual clutch: the clutch takes hold over about half a second when pulling away, and faster in a shift. Too little throttle in a high gear
  shudders and stalls, a lot from standing lurches. A trigger or a pedal sets how far it's in. On by default.
- Creep in gear: with no pedal pressed the truck slowly pulls away. Off, it waits for the throttle. On by default.
- Stall in high gears: with the clutch up, the engine stalls when the truck stays too slow for the gear for a second. That's about 2 km/h in a
  usual second gear and more in taller ones. First, reverse and low range don't stall this way, and neither does an automatic. Works with Next
  Gen Gameplay too, where the clutch or neutral lets the throttle start the engine again. On by default.
- Throttle starts the engine: with the engine off, pressing the throttle starts it. After a stall, let go and press again. Off by default.
- Synchros: each gear needs a short push before it goes in, longer the further its speed is from the last gear's. A gear too low for your
  speed has to be forced for about a second. Let go too early and you're in neutral. On by default.
- Shifter vibration: on a controller you feel the gates, the synchros and the clutch coming up. One shake when a gear goes in, two taps when
  it misses or jumps out. It also shakes when the gearbox grinds or the engine is about to stall. Off, Light, Normal or Strong.
- Engine braking downhill.
- Shift momentum: the truck carries its speed through a shift.
- Money shift damage: a gear too low for your speed damages the transmission.
- Towing damage: a truck towed with its engine off wears its gearbox unless its transfer case is in N.
- Progressive pedals on a keyboard.
- The engine sound follows the revs.
- Gearbox and axle sound: a gearbox whine with the engine's revs, and an axle and transfer case whine with speed. Off, Quiet, Normal or Loud.
- In forklift mode the clutch key works the forks and the game's automatic drives. Your gear goes back in after.

**Gears** (sr_gearbox.asi)
- Every gearbox reworked as the game loads: evenly spaced gears, an overdrive top gear where it has High, and no random drops to
  neutral.
- A real low range: the same gears again, slower, on gearboxes that have low gear in the game (not a truck's default gearbox).
  5 times slower on Fine-tune, 4 on Offroad and others that crawl in the game, 2.61 on the rest.
- Modded trucks get the same, or only the low range with Rework modded trucks' gears off.

**Other**
- Next Gen Gameplay support: this mod picks the gears and Next Gen Gameplay does the driving. In its menu, set the gearbox to Mod
  gearbox and Driven with to Pad or Keyboard, and leave its Clutch without a key.
- For modders: a pattern designer, a sample gearbox file and a guide. A truck can have its own pattern, its own transfer case
  lever, a second lever with its own ratios, and a third lever.

## Keyboard and mouse

| Key | What it does |
|---|---|
| Left Shift (hold) | The clutch. The cursor comes up so you can drag the levers |
| Left mouse button | Drag a lever's knob: the shifter, the transfer case or any other lever the truck has |
| Z, or the right mouse button | Hold the ring (reverse ring, range ring, the automatic's P and R). On a pattern with a switch and no ring, or with Ring for reverse and park off, switches it |
| H | The second switch |
| Numpad + / Numpad - | Gear up / gear down, with Shift gears with buttons on. On the Automatic: P, R, N, D |
| Numpad * | Gearbox Autopilot |
| W / S | Throttle and brake, built up gradually with Progressive pedals |
| Space | Handbrake |
| B | Engine |

**With Mouse swipe on:**

| Key | What it does |
|---|---|
| Left Shift (hold) | The clutch, with no cursor. Moving the mouse moves the lever |
| E (AWD) | Picks the lever the mouse moves: the gearbox, then the transfer case, then any others. Pressed before Shift: the lever lights up, and Shift goes straight to it |
| Numpad / | The same, only before Shift |

The game's own gear keys and the AWD key don't change gear or range: the levers do.

## Controller (Xbox names)

For the game's default controller layout. In its other layouts the clutch, AWD, headlights and handbrake can be on other buttons.

| Button | What it does |
|---|---|
| LB (hold) | The clutch. The right stick moves the lever |
| LB + right stick press | Next lever: the gearbox, then the transfer case, then any others, then back. Lever switch button changes it to the left stick or turns it off. It's the left stick in the layout with the clutch on the right stick press |
| D-pad left + right stick press | Picks the next lever before the clutch, so LB goes straight to it. The lever lights up |
| LB + D-pad up | Switches the range between high and low, or goes round the places of a lever |
| LB + D-pad down | Low range, or the previous place of a lever |
| LB + D-pad right / left | Splitter high / low |
| LB + D-pad up or down (tap) | Lifts the ring, on patterns where reverse or park needs it. Then move the stick. Held, it stays up |
| LB + X | AWD: switches 2H and 4H. Pressed again soon after, goes on to N and then L (turn this off with AWD button reaches low range) |
| D-pad left + X / B | The first and the second switch without the clutch |
| D-pad left + Y / A | Gear up / gear down, with Shift gears with buttons on |
| D-pad left + RB | Gearbox Autopilot |
| RT / LT | Throttle and brake |
| RB | Handbrake |
| LB + A / B / Y | Engine, headlights, diff lock |

Letting go of LB goes back to the gearbox. **Stick moves place to place** makes a push send the knob to the next gear that way.
**Shifter sensitivity sideways** and **up and down** set how far to push. The same push passes as many gears
sideways on every truck.

## Steering wheel

- An H shifter moves the lever: 1st to 6th, reverse, and neutral out of gear. The game's shifter presets for the Logitech G920 and G923 need
  no setup. For others, set the Shifter rows in MODS: press a row on the keyboard side and put your shifter in that gear.
- Wheel shifter layout draws the lever as your own shifter, or keeps the truck's pattern and your shifter follows the picture.
- All of the mod's keys can go on wheel buttons: press the row and then the button. Put the range and the second switch there for gearboxes
  with more than six gears.
- Without a shifter, the game's gear inputs work: Low 1 to 3, Auto and High pick 1st to 5th. High again goes up a gear.
- The AWD button works the transfer case as on a controller.
