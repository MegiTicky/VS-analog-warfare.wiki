# Cannon Decoration Bearing

The **Cannon Decoration Bearing** lets a decorative contraption — a gun shield, mantlet, rangefinder, crew platform — follow a real CBC cannon, rotating around the **cannon's actual pivot** instead of some arbitrary block. The decoration tracks the gun's recoil-elevation and traverse exactly, in both axes.

## Using one

1. Place a **Cannon Decoration Bearing** and build your decoration on it (it assembles like a Create bearing contraption).
2. Right-click it with the **Analog Screwdriver** (it is now armed), then right-click the **cannon mount** it should follow: "Decoration bearing linked."
3. **Right-click the bearing with an empty hand to assemble**; sneak-right-click to disassemble.

Assembling without a link warns you to use the screwdriver first.

## Rotation modes

With a **Create wrench**, hold right-click on the bearing to open its value box and pick a rotation mode:

| Mode | Behavior |
| --- | --- |
| **Yaw + Pitch** (default) | Follows the cannon's traverse and elevation |
| **Yaw Only** | Follows traverse; pitch stays frozen at its current value |
| **Pitch Only** | Follows elevation; yaw stays frozen |

The mode persists across save/load and reassembly, and switching modes never snaps the contraption — it glides to the new behavior. Wrench clicks that miss the value box do nothing, so you can't accidentally disassemble.

## Pasted vehicles (VMod)

Decoration bearings survive being saved into a schematic and pasted back. A paste re-creates the decoration's contraption, but the handshake that re-attaches it only exists for Create's own contraptions — so VSAW detects the paste and repairs itself:

- **Self-detection:** VMod rewrites the contraption's anchor while the stored controller position stays as saved; since the two are identical in a saved (non-pasted) decoration, a mismatch *is* a paste. No guesswork, no misses.
- **Exact anchoring:** the repair rebuilds the decoration's position from the paste's exact remapped location, and if the derived controller landed 1–2 blocks off (a fractional paste offset can do that), it snaps back to the real bearing — it never steals a bearing already owned by another working decoration.
- **Neutral pose:** the pasted decoration starts from a neutral pose; the source-world aim angles it used to carry (which could look like a different rotation mode) are gone.
- **Stale links heal:** the decoration's cannon link is re-verified against the pasted ships at assemble and use time — a paste or a disassembly/reassembly no longer permanently kills it. While it works, the nearest-mount repair still applies.
- **Failures are visible:** if an assembly can't start, right-clicking now tells you why instead of doing nothing.

If you paste a whole fleet, each pasted decoration re-attaches to *its own* bearing — decorations never cascade onto a neighbor's bearing.
