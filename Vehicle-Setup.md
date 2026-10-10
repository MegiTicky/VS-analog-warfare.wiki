# Vehicle Setup

The **Setup Block** records how you finish assembling a vehicle — block placements, engine activation, weapon registrations, crew, wiring — and replays it with one right-click. Combined with a VMod schematic paste, this turns "paste ship, then do 20 fiddly steps" into "paste ship, right-click the Setup Block."

*(The mod ships Ponder scenes for all of this — look at a Setup Block with Create's Ponder.)*

## Recording

1. Place a **Setup Block** on the vehicle.
2. **Right-click it with the Analog Screwdriver** to start recording (this clears the previous recording).
3. Do the work normally: place the engine shaft, register weapons, configure wiring. Every block you place or break is recorded, relative to the setup block and per-ship, so multi-ship setups replay correctly too.
4. **Right-click the block again with the screwdriver** to stop. The action count is shown.

Notes:

- A placement followed by a break replays in that order. **Stop recording before removing a temporary activation shaft** if the removal shouldn't be saved.
- **Turrets and weapons register automatically** while recording. On the vs2.3 line, Tallyho weapons (including periscope cameras and missiles) are captured too.
- Sneak-right-click the setup block with the screwdriver to inspect a typed summary of the saved actions without changing anything.

## Running a setup

**Right-click the Setup Block with an empty hand.** The recorded blocks are placed automatically. Re-running places any remaining recorded blocks, so an interrupted run resumes where it stopped.

## Editing

**Sneak-right-click with an empty hand** to open the editor, where recorded actions can be reviewed and tweaked.

## Marking for removal

Recorded blocks can be flagged to be removed on the next run:

1. Hold the screwdriver and **sneak-scroll** to switch it to removal mode.
2. Right-click the Setup Block to begin marking.
3. Right-click recorded blocks to mark them (they show a red wireframe — see [[Analog-Screwdriver]]).
4. Right-click the Setup Block to stop. Marked blocks are removed next time the setup runs.

## Schematic paste (VMod)

When a recorded vehicle is saved as a VMod schematic and pasted:

- All recorded actions, scope links, stabilizer links, and setup actions are **rebased onto the freshly pasted ships** (small placement drift up to ±2 blocks is tolerated). The pasted copy replays without re-recording.
- Multiple pasted copies each get their own working links — see [[Integrations]] for how transmitters and DBW hubs are isolated per copy.

## What gets captured automatically

While recording, these companion-mod actions are captured with no extra steps (see [[Integrations]]):

- **DriveByWire** backup-block relinks and **controller item configurations** — on replay the hubs are re-linked for the new placement and the linked controller is handed to the player.
- **Trackwork** suspension stiffness set with the Trackwork Toolkit.
- **Create Ender Transmission** transmitters configured through their GUI — each pasted copy gets an isolated network identity, applied when the setup is run after the paste.
- **CBCTB ballistic goggles** — a fresh goggle is minted, pre-linked to the recorded cannon mount, and handed to the placer.
- **Steve's Army** vehicle crew — on replay the crew spawns at the recorded seats, seated and owned by the player who ran the setup (re-runs don't spawn duplicates).

## Collision Disabler

The **Collision Disabler** disables a ship's collision with the world ground once, and the setting persists after the block is broken and after a world reload. Restore ground collision with VMod's collision tool, or right-click the placed disabler with the Analog Screwdriver (which also disarms it). It is independent of setup actions and doesn't override either restore method.

## Validated integration versions

Vehicle Setup integrates by exact runtime API. Always run the version validated for your line:

| Mod | vs2.3 line | main line |
| --- | --- | --- |
| Valkyrien Mod (schematics) | 0.1.3 | 1.9.1 |
| Drive By Wire | 0.0.6b | 0.1.1 |
| Trackwork | 1.0.2c | 1.2.3 |
| Create Ender Transmission | 2.0.7 | 2.1.1 |
| Create Tweaked Controllers | 1.2.4 | — |

## Known limitations on the main line (0.5.1)

The main (VS2.4+) line is young, and three setup/paste behaviors are currently unreliable there — they work correctly on the vs2.3 line:

- **Cross-ship placements:** recorded block placements targeting a *different* ship than the setup block restore at an offset.
- **DriveByWire backup-block links:** restored through vehicle setup, backup blocks may come back unlinked.
- **Ender transmitter isolation:** after a VMod paste, transmitters may not receive their isolated network identity (an "requires a VMod placement" message appears).

Everything else — recording, same-ship replays, scope/stabilizer link rebasing, crew spawn — works on both lines.

## Fail-soft behavior

Integrations are optional. If a companion mod is missing, running an untested version, or incompatible, you get a one-time chat warning per session (on world join, starting a recording, or using the Setup Block) and only that feature is disabled — the rest of the mod keeps working.
