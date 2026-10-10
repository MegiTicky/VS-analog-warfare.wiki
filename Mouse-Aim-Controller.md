# Mouse Aim Controller

The **Mouse Aim Controller** lets you point a Create Big Cannons cannon with your mouse, like a vehicle game. Place it **adjacent to a cannon mount**, power it with a shaft, open your scope, and your free-look direction becomes the gun's target.

## Placing and powering

- The block is an in-line kinetic block (like an encased chain drive) and must sit **next to a CBC cannon mount**. The wrench rotates its axis.
- Wire a shaft into **either end** — that end is the power input and the **opposite end becomes the rotation output** (used by turret mode).
- The input shaft speed sets how fast the gun can traverse: the output ceiling scales linearly with input RPM up to `turretAim.maxOutputRpm` (default 16 RPM). **256 RPM input = the full ceiling; a quarter of that input = a quarter of the ceiling.** In cannon mode the chase rate is a quarter of the input RPM, capped at a quarter of that same ceiling. There is no minimum power gate — a slow crank gives fine aim, and zero input means the block simply does nothing.
- The input shaft is *power as throttle, not direction*: you are not turning the gun with torque, you are telling the servo how fast it may move.

## Setting it up

**Right-click the block with an empty hand** to open its config screen:

- **Aim mode — Cannon**: the mouse slews the barrel's yaw and pitch directly. Classic point-and-shoot.
- **Aim mode — Turret**: the mouse keeps control of the barrel's **pitch**, but horizontal tracking is done by physically rotating the whole turret with a physics bearing (see below). Turret mode adds the **Servo tuning** section.

## Using it in game

1. Open your [[Scopes-and-Camera|scope]] (the scope must be linked to that cannon).
2. Press **X** (free look) or **Z** (third person). The mouse now drives an aim point.
3. The controller servos the cannon toward your aim point, in **world space** — your target stays fixed even while the ship maneuvers. The view, the gun, and the servo all converge on the same point.
4. Close the scope or release free look and the turret **ramps to a stop** instead of freezing or snapping back.

While free-looking, the camera is tethered: it can stray only so far from the crosshair (`freeLookTetherDegrees`, default 15°, client config; 180+ disables it). Mouse input past the edge is absorbed, and hull rotation that carries the crosshair away drags the camera along — the turret is never left behind. The aim cross tints amber while the camera is pinned.

**Pings while scoped:** with the scope open, Ping Wheel pings and Steve's Army ping-wheel orders land where the **reticle** points (the orbit camera's ray in third person), not where your hidden first-person head looks — see [[Integrations]].

## Turret mode

In turret mode the controller outputs a PID-controlled Create rotation (RPM) on its output face, sized for driving a **Clockwork physics bearing** that rotates the entire turret structure. The servo auto-manages acceleration, deceleration, and stop — the bearing just follows the command.

Typical wiring:

```
[Mouse Aim Controller] --shaft--> [Ender Transmitter] ~wireless~ [Ender Transmitter] --shaft--> [Physics bearing, facing up]
        on the turret ship                                                        on the hull, turret mounted on it
```

- **Direct shafts cannot cross the bearing joint** — bridge the gap with a matched pair of Create Ender Transmission transmitters.
- **Leave the cannon mount's yaw shaft unpowered.** At zero speed CBC freezes the mount's yaw, so the barrel holds its heading inside the turret while the ring rotates. Aim the barrel roughly forward before engaging so it sits naturally in the ring.
- The output network is isolated: the block's input power can never leak into the bearing, and the bearing's stress is provided by the controller (`turretAim.stressCapacity`, default 4096).
- If your turret rotates the wrong way, set `turretAim.invert = true`.
- Limitation: aiming **yaw while mounted on the turret itself** is not supported (the aim frame would rotate with the turret). Pitch still works.

## Servo calibration (turret mode)

Real turrets are heavy: they take seconds to spin up, and every design lags differently. The **Calibrate** button runs a small ±2 RPM step test on the actual turret and measures that lag:

1. Open the controller screen (turret mode, block powered, ship still) and click **Calibrate**.
2. Keep the ship still while the test runs.
3. The result is reported as `response <N>% of ideal (lag <N> ticks)` and the tuned gains are **stored in the block** — a calibrated turret keeps its tuning through schematic paste and reloads.

Light turrets score above 100% (the gain cap protects them); heavy dragged ships score lower and get gentler gains. **Reset tuning** reverts the block to the global template.

Known calibration messages: needs input power, no adjacent cannon mount, lost the cannon bore, turret did not move (check the bearing), turret moved too far, or a hint that response is much slower than ideal (dragged ships / misaligned bearing axis).

## Working with the Gyro Stabilizer

Link a [[Gyro-Stabilizer]] to the mount and mouse aim upgrades itself:

- **Barrel pitch pins to your aim direction** every tick instead of chasing — no elevation lag while you sweep. CBC's elevation limits still clamp.
- **Hull motion is compensated at full speed**: the ship's pitch/roll is subtracted from the aim correction before the input-scaled slew limit applies, so the bore stays on your aim point even on a violent deck.

Without a stabilizer, neither applies — the plain servo rides the hull as far as its drive rate allows. That gap is what the gyro block is for: mouse aim alone is not a free stabilizer.

## Configuration (common, `turretAim` section)

| Option | Default | Meaning |
| --- | --- | --- |
| `maxOutputRpm` | 16 | Traverse ceiling in RPM; input RPM scales the used fraction |
| `kp` / `kd` | 0.40 / 1.20 | Template servo gains (proportional / damping) |
| `feedForward` | 0.05 | Lead term while the aim is sweeping |
| `outputSlewRpmPerTick` | 10.0 | Max output change per tick (ramp-up and ramp-down) |
| `deadbandDeg` | 0.05 | Errors smaller than this command nothing (prevents dither) |
| `calibrationReferenceLagTicks` | 75 | Spin-up lag of the hand-tuned reference turret; calibrations score 100% near this |
| `stressCapacity` | 4096 | Stress provided on the output network |
| `invert` | false | Flip the output direction |

Mouse-aim packet rate (`mouseAim` section) defaults are fine for most setups; raise `mouseAimPacketIntervalTicks` only if you need to reduce network traffic.
