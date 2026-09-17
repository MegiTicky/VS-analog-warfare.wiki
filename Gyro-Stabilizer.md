# Gyro Stabilizer

The **Gyro Stabilizer** holds a cannon's elevation at a fixed angle **relative to the world** — not the ship. When your ship pitches and rolls under the gun, the stabilizer keeps the bore where you left it, so a rolling deck can't drag your line of fire.

## Linking

1. Place a **Gyro Stabilizer** within link range of the cannon mount (default 24 blocks).
2. Right-click the stabilizer with the **Analog Screwdriver** — it is now armed.
3. Right-click the **cannon mount**: "Stabilizer linked. It will hold the cannon's world elevation when you stop rotating."
4. Sneak-right-click the stabilizer with the screwdriver to unlink.

The link is ship-relative and survives schematic paste and world reload, like all VSAW links.

## What it does

The stabilizer is a **hold-on-release** servo:

- While you are actively aiming — mouse aim, scroll zeroing, dragging the CBC handwheel — it stays out of the way.
- The moment you stop, it takes over and holds the cannon at its current **world-frame elevation**. Ship motion is compensated at up to `maxCompensationDegPerTick` (default 4°/tick), so even a fast roll barely moves the bore.
- Errors smaller than `deadZoneDeg` (default 0.02°) are ignored to keep the servo perfectly quiet.
- The held target survives for about 5 minutes, including across world reloads — restart and the gun is still holding.

While you are scoped with the lock engaged, the stabilizer also **levels the horizon**: the scope's up-vector follows the world, so the deck can roll out from under you and your sight picture stays level. The zoomed view is additionally render-locked against the ship's interpolated motion, removing the 20-TPS stepping you'd otherwise see at high zoom.

## Working with mouse aim

The stabilizer and the [[Mouse-Aim-Controller]] are designed to run together: the controller turns the gun toward your cursor, and the instant you stop moving the mouse the stabilizer freezes the elevation in the world frame. On a pitching gun boat, that's the difference between aiming at the sea and aiming at the target.

## Configuration (common, `stabilizer` section)

| Option | Default | Meaning |
| --- | --- | --- |
| `enabled` | true | Master switch for the block |
| `maxCompensationDegPerTick` | 4.0 | Max compensation speed (also the slew rate for large corrections) |
| `deadZoneDeg` | 0.02 | Errors below this are not corrected |
| `linkRange` | 24.0 | Max distance between stabilizer and mount |
| `renderLock` | true | Visual only: stabilize the rendered gun pitch per frame in the zoomed scope |
