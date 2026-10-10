# VS Analog Warfare

Analog optics, fire control, and vehicle tooling for **Create Big Cannons** on **Valkyrien Skies** ships. Aim real cannons from real scopes, drive turrets with your mouse, stabilize the gun against hull motion, and record whole vehicle setups that replay from a schematic paste.

## Features at a glance

- **Analog Cannon Scope** — look through a linked cannon with a ballistic reticle, free look, zoom, rangefinder, third-person gun view, and full artillery zeroing (including high-arc fire). The view is world-stabilized: your aim point stays put while the ship pitches and rolls under you. Links survive schematic pastes and heal themselves, and Ping Wheel / Steve's Army pings land where the reticle points.
- **Mouse Aim Controller** — point a cannon with your mouse. *Cannon* mode slews the barrel directly; *Turret* mode drives a physics-bearing turret ring with a self-calibrating PID servo. Input shaft speed sets how fast the gun may move, and a free-look tether keeps the camera near the crosshair.
- **Gyro Stabilizer** — holds the cannon's world elevation the moment you stop aiming, so a rolling deck can't drag your shot line. With mouse aim it pins elevation to the view direction and compensates hull motion at full speed.
- **Setup Block** — records how you assemble a vehicle (block placements, weapon registrations, crew, engine activation) and replays it after a schematic paste.
- **Cannon Decoration Bearing** — decorative contraptions that follow the linked cannon's pivot, with yaw-only / pitch-only modes. They survive schematic paste and repair themselves.
- **Analog Screwdriver** — the multi-tool that links, records, marks, and highlights.
- **Invisible Seat** and **Mount Handle** — build crewed vehicles that look crewed; handles keep their seat links through world reloads and schematic pastes.

## The blocks

| In-game name | What it does |
| --- | --- |
| Analog Cannon Scope | Enter a scope view bound to a cannon mount |
| Mouse Aim Controller | Mouse-driven cannon/turret servo |
| Gyro Stabilizer | Holds world elevation on a linked mount |
| Setup Block | Records and replays vehicle assembly |
| Collision Disabler | Disables a ship's ground collision |
| Mount Handle | Click (or redstone) to seat crew into linked seats |
| Cannon Decoration Bearing | Decorative contraption that follows a cannon |
| Invisible Seat | Invisible, collision-free seat; riders stand |
| Analog Screwdriver (item) | Linking, recording, marking, pairing tool |

All blocks and the screwdriver are found in the **VS Analog Warfare** creative tab. The mod ships no crafting recipes — add your own with a recipe mod/data pack if you want them survival-obtainable.

## Controls

Defaults are shown; every key is rebindable under **Options → Controls → VS Analog Warfare**.

| Key | Action |
| --- | --- |
| Right-click scope block | Enter the scope |
| Shift | Exit the scope |
| C | Toggle scope zoom |
| X | Toggle scope free look |
| V | Fire the rangefinder |
| Z | Toggle scope / third-person view |
| Caps Lock (hold) + scroll | Adjust sight zero |
| R | Mount / dismount a targeted vehicle handle |

See [[Scopes-and-Camera]] for the full control set.

## Compatibility

VS Analog Warfare targets **Minecraft 1.20.1 + Forge** and ships in two lines. Use the line that matches your Valkyrien Skies version — they are **not** interchangeable.

| | vs2.3 line (`0.5.3-vs2.3`) | main line (`0.5.1`) |
| --- | --- | --- |
| Valkyrien Skies | 2.3.x | 2.4.7 – 2.4.x |
| Create | 0.5.1.j | 6.0.8 – 6.0.x |
| Create Big Cannons | 5.8.2 | 5.10.2 – 5.x |
| VMod (schematics) | 0.1.3 | 1.9.1 |
| Drive By Wire | 0.0.6b | 0.1.1 |
| Trackwork | 1.0.2c | 1.2.3 |
| Create Ender Transmission | 2.0.7 | 2.1.1 |

Optional integrations degrade gracefully — if a companion mod is missing or an untested version, you get a one-time chat warning and everything else keeps working. Feature differences between the lines are small and called out on their pages (the vs2.3 line additionally records Tallyho weapons in setups; everything else is on both lines).

## Recent releases (vs2.3 line)

- **0.5.3** — Ping Wheel and Steve's Army pings work through the scope (reticle ray in scope view, orbit-camera ray in third person) via the virtualized-look compat layer (`virtualizePlayerLookWhileScoped`); third-person aim pause (hold X); mount handles survive world restarts and VMod pastes, with exact-block seat lookup (a *neighboring* ship's seat can no longer report "That seat is occupied"); VMod link fixes — scope links (primary and controller hub) verified and healed at use, paste scan retries until pasted ships are ready; decoration bearings repair themselves after a paste.
- **0.5.2** — War Thunder-style free-look tether; Ping Wheel and Steve's Army pings work through the scope, including third person; the gyro stabilizer works with mouse aim (pitch hard-set to the aim direction, hull motion compensated at full speed) and its link survives paste; setup block preserves placed block NBT and applies transmitter isolation on the setup click.
- **0.5.1** — mouse aim's input-speed cap with doubled chase/pitch rates; recorded vehicle setups rebase onto pasted ships.

## Installation

1. Install Minecraft 1.20.1 with Forge 47 or newer.
2. Install the Valkyrien Skies / Create / Create Big Cannons trio matching your chosen line (table above).
3. Drop the matching VS Analog Warfare jar into your `mods` folder.

## Pages

- [[Scopes-and-Camera]] — the scope view, linking cannons, camera modes
- [[Ballistics-and-Zeroing]] — the reticle, zero wheel, artillery high-arc fire
- [[Mouse-Aim-Controller]] — cannon mode, turret mode, calibration, wiring
- [[Gyro-Stabilizer]] — linking and stabilization behavior
- [[Vehicle-Setup]] — recording and replaying vehicle assembly
- [[Decoration-Bearing]] — cannon-following decoration contraptions
- [[Analog-Screwdriver]] — the link/record/mark multi-tool
- [[Seats-and-Mounts]] — Invisible Seat and Mount Handle
- [[Integrations]] — DriveByWire, Steve's Army, CBCTB, Trackwork, Ender Transmission, VMod

## License

VS Analog Warfare is open source under **GPL-3.0**. Source: [GitHub](https://github.com/MegiTicky/VS-analog-warfare).
