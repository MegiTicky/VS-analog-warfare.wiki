# Scopes and Camera

The **Analog Cannon Scope** puts you behind a Create Big Cannons cannon mount with a proper gunsight: a ballistic reticle, world-stabilized aim on moving ships, free look, zoom, a rangefinder, and an optional third-person gun view.

## Linking a cannon

A scope must know which cannon it shows before it will let you in.

1. Craft/place an **Analog Cannon Scope** anywhere on (or off) your ship.
2. Right-click the scope with the **Analog Screwdriver** to open the *Scope cannon links* screen.
3. Click **Link primary cannon**, then right-click the CBC **cannon mount** you want. The screwdriver carries the link ("Primary cannon linked.").
4. Optionally click **Link new secondary** for each additional mount (multiple secondaries supported) and delete links from the same screen.

Links are stored ship-relative, so they survive schematic pastes, world reloads, and the ship drifting through the world — and they **heal themselves**: after a paste the scope re-scans the new ships (retrying until the pasted ships are ready) and re-verifies its links, re-finding the cannon automatically if a link can't be resolved; a hull edit that shifts the ship's bounding box no longer reads as a broken link either. A scope never unlinks its cannon on its own — only a manual unlink does. A scope with no linked cannon tells you so when you try to use it.

## Entering and leaving

- **Right-click the scope block** to enter the view. This works whether you are seated, standing on the deck, or standing on the ground.
- **Shift** exits.

While scoped, the vanilla crosshair and your hands are hidden, block interactions (doors, chests) and mining are denied — configurable with the client option `disablePlayerBlockInteractionWhileScoped` (default on).

## The view

The scope shows a circular aperture with a **ballistic reticle ladder** computed from the linked cannon's projectile profile, so the marks on the ladder correspond to real ranges for that gun. Three readouts share the sight:

- `ZRN: <distance>` (green) — your current sight zero; turns amber with `HI` + quadrant elevation while artillery zeroing (see [[Ballistics-and-Zeroing]]).
- `RNG: <distance>` (green) — the last rangefinder result; red `RNG: > <max>` when the target is beyond range. A measurement takes ~3 seconds and stays displayed for ~7 seconds.
- A help line listing your current keybinds, so a rebound setup always shows the right letters.

### World stabilization

The aim is **world-stabilized**: the camera frame is built from the cannon's actual bore, filtered through a smoothing filter, and counter-rotated against your ship's motion and roll. On a pitching, rolling ship the picture glides with the world instead of thrashing, and your aim point stays where you put it. With a [[Gyro-Stabilizer]] linked to the mount, the elevation lock pins the view even harder.

## Camera keys

| Key | What it does |
| --- | --- |
| **C** | Toggle scope zoom. Mouse sensitivity is scaled down while zoomed (`scopeZoomSensitivityMultiplier`, default 0.65). |
| **X** | Toggle scope **free look**. Your mouse now looks freely; the aim direction is where you look. This is also how you drive the [[Mouse-Aim-Controller]]. Free look is tethered: the camera can stray only so far from the crosshair (`freeLookTetherDegrees`, default 15°) before it pins, and hull rotation drags it back along the edge. |
| **Z** | Toggle between the normal scope view and a **third-person camera behind the gun** — useful with mouse aim and for watching the barrel. The camera lifts above the gun (`scopeThirdPersonCameraLift`, default 2 blocks) and never clips through your own ship. Holding **X** while in third person pauses the aim: the view keeps turning with the mouse, but the turret holds its last commanded aim until you release. |
| **V** | Fire the **rangefinder** at the crosshair. Works against terrain and ships, out to `maxRangefinderDistance` (default 2000 blocks). |
| **Shift** | Leave the scope. |

All of these are rebindable; the on-sight help line updates to show your actual binds.

## Scope + vehicle mounting

Pressing **R** on a targeted [[Seats-and-Mounts|Mount Handle]] mounts or dismounts you while scoped, so you can take a crew position without leaving the sight. While mounted on a moving/rotating ship, the free-look direction stays fixed in **world** space — a small mouse move can't send the turret into a spin.

## Configuration (client)

| Option | Default | Meaning |
| --- | --- | --- |
| `scopeZoomSensitivityMultiplier` | 0.65 | Mouse sensitivity while zoomed |
| `disablePlayerBlockInteractionWhileScoped` | true | Deny block use/mining while scoped |
| `scopeMountedRotationCompensation` | true | Compensate camera while mounted on rotating ships |
| `scopeThirdPersonCameraLift` | 2.0 | Third-person camera height above the gun |
| `freeLookTetherDegrees` | 15 | How far free look may stray from the crosshair before it pins (180+ disables the tether) |
| `virtualizePlayerLookWhileScoped` | true | While scoped, your eye position/look vector report the scope's ray, so player-ray mods (pings, crosshair targeting) aim at the reticle. Disable if another mod misbehaves. |
| `smoothScopeAim` / `scopeAimFilterAlpha` / `scopeAimFilterBeta` | true / 0.45 / 0.35 | Aim smoothing strength (raise alpha = snappier, more jitter) |

`maxRangefinderDistance` (default 2000) lives in the common config.
