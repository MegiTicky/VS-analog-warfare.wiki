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
