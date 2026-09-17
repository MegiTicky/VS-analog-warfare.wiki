# Ballistics and Zeroing

The scope's reticle is a real ballistic table for the linked cannon, and the zero wheel lets you align sight and impact point exactly — including lofted artillery fire over hills and walls.

## The reticle

In the normal low-arc view, the vertical **reticle ladder** shows holdover marks computed from the cannon's projectile profile (muzzle velocity, drag, gravity, and the projectile's real lifetime). The marks correspond to actual ranges for that gun: put a ship on a mark and fire.

## The zero wheel

While scoped, **hold the zero key** (default **Caps Lock**) and **scroll**:

- Scrolling **up** raises the zero distance; scrolling down lowers it, clamping at the bore (`ZRN: 0`).
- The readout shows the new zero (`ZRN: 300m`), and the gun's **elevation handwheel physically turns** by the matching amount.
- Each scroll step is `zeroingStep` meters (client config, default 50).
- The zero is stored per scope in its NBT and comes back when you reopen it.
- The sight glides to the new zero over ~0.1 s — no jiggle while you spin the wheel.

The wheel always ends at the mount's **real** elevation/depression limits read from the CBC mount, so it never commands an angle the gun can't reach.

## Artillery (high-arc) fire

Keep scrolling past the cannon's maximum range and the zero **crosses the apex** into the high arc: the zero distance walks back down while the barrel keeps elevating toward vertical. This is lofted fire — dropping shells onto a target behind cover.

In the high-arc branch:

- The reticle ladder is replaced by an amber readout `ZRN: 600m HI QE 43.7°` (quadrant elevation), because a low-arc ladder can't represent quadrant fire.
- Scrolling back down reverses exactly through the apex into the low arc again.
- The maximum commanded elevation is `maxZeroPitchDegrees` (client config, default 89°) — match it to your mount's elevation limit.

## Zeroing tips

- Rangefind the target (V), then scroll the zero onto that distance — the ladder or QE readout does the aiming math for you.
- The gun follows the wheel only as fast as its handwheel can slew; fast scrolls on heavy guns will catch up over a few ticks.
- Without a ballistic profile for the gun (e.g. an exotic custom projectile), the wheel falls back to a plain distance clamp up to `maxRangefinderDistance`.
