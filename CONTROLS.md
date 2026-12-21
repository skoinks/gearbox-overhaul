# Gearbox Overhaul: features and controls

Keys are the game's defaults. Z, H and the gear buttons can be changed in MODS > Gearbox Overhaul; the rest are the game's own bindings.

## Features

**Shifting**
- A manual H shifter in place of the automatic and the gear selector, plus a transfer case lever: 2H, 4H, N and L.
- 15 shift patterns, picked in Shift pattern: Usual H, Dogleg, Range box, Splitter, Double H, Ring for reverse, Twin stick,
  Sequential, Wave, Spiral, Star, Rotary, Zigzag, Figure eight and Automatic. The truck's own keeps the usual H, or the pattern
  a modder made for that truck.
- Automatic: P R N D 3 2 1. D shifts by itself and shifts down when floored. 3, 2 and 1 hold it to that many gears. P holds
  the truck without the handbrake. It creeps in D and R.
- Gates: a ring to hold for reverse or a range, stiff gates and one-way gates, depending on the pattern.
- A knob let go between two gears stays there, in neutral.
- A worn gearbox makes the shifter slow and stiff. A broken one stays in neutral.
- Shift gears with buttons: two buttons go through reverse, neutral and the gears one at a time, on any pattern, with no clutch or ring.
  Reverse only goes in when nearly stopped. The transfer case still picks the range. In the automatic, a button takes over from D until
  you put the lever back in D. Off by default.
- Hold brake to reverse: for use with the buttons. Hold the brake when stopped in a forward gear and it goes into reverse. The brake then
  drives backwards and the throttle brakes. Hold the throttle when stopped to go back to 1st. Off by default.
- Each truck keeps the gear it was left in, saved with the game.

**Driving**
- Clutch: with a gear in and the clutch up, the engine holds the truck on a slope, pulls away at idle, lurches if it starts in
  gear and stalls if you brake to a stop.
- Engine braking downhill.
- Shift momentum: the truck carries its speed through a shift.
- Money shift damage: a gear too low for your speed damages the transmission.
- Towing damage: a truck towed with its engine off wears its gearbox unless its transfer case is in N.
- Progressive pedals on a keyboard.
- The engine sound follows the revs.
- In forklift mode the clutch key works the forks and the game's automatic drives. Your gear goes back in after.

**Gears** (sr_gearbox.asi)
- Every gearbox reworked as the game loads: evenly spaced gears, an overdrive top gear where it has High, and no random drops to
  neutral.
- A real low range: the same gears again, 2.61 times slower, on gearboxes that have low gear in the game (not a truck's default
  gearbox).
- Modded trucks get the same, or only the low range with Rework modded trucks' gears off.

**Other**
- Next Gen Gameplay support: this mod picks the gears and Next Gen Gameplay does the driving.
- For modders: a pattern designer, a sample gearbox file and a guide. A truck can have its own pattern, its own transfer case
  lever and a second lever with its own ratios.

## Keyboard and mouse

| Key | What it does |
|---|---|
| Left Shift (hold) | The clutch. The cursor comes up so you can drag the levers |
| Left mouse button | Drag a lever's knob: the shifter, the transfer case or a second lever |
| Z, or the right mouse button | Hold the ring (reverse ring, range ring, the automatic's P and R). On a pattern with a switch and no ring, switches it |
| H | The second switch |
| Numpad + / Numpad - | Gear up / gear down, with Shift gears with buttons on |
| W / S | Throttle and brake, built up gradually with Progressive pedals |
| Space | Handbrake |
| B | Engine |

**With Mouse swipe on:**

| Key | What it does |
|---|---|
| Left Shift (hold) | The clutch, with no cursor. Moving the mouse moves the lever |
| E (AWD) while holding Shift | Picks the lever the mouse moves: the gearbox, then the transfer case, then a second lever |

The game's own gear keys and the AWD key don't change gear or range: the levers do.

## Controller (Xbox names)

| Button | What it does |
|---|---|
| LB (hold) | The clutch. The right stick moves the lever |
| LB + right stick press | Next lever: the gearbox, then the transfer case, then a second lever, then back. Lever switch button changes it to the left stick or turns it off |
| X | AWD: switches 2H and 4H. Pressed again soon after, goes on to N and then L (turn this off with AWD button reaches low range) |
| LB + X | Hold the ring, or the first switch |
| LB + B | The second switch |
| D-pad left + X / B | The same as LB + X / B, without the clutch |
| D-pad left + Y / A | Gear up / gear down, with Shift gears with buttons on |
| RT / LT | Throttle and brake |
| RB | Handbrake |
| A | Engine |

Letting go of LB goes back to the gearbox. **Stick moves place to place** makes a push send the knob to the next gear that way.
**Shifter sensitivity sideways** and **up and down** set how far to push.

## Steering wheel

- The game's gear inputs work: Low 1 to 3, Auto and High pick 1st to 5th. High again goes up a gear.
- The AWD button works the transfer case as on a controller.
