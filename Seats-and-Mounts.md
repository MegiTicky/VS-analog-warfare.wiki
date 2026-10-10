# Seats and Mounts

VSAW adds two blocks for building vehicles your crew can actually use: the **Invisible Seat** and the **Mount Handle**. Both work on ships.

## Invisible Seat

The **Invisible Seat** is a Create seat that renders nothing and has no collision. Riders **stand** at the spot (feet on the block's top face, at normal standing height) instead of sitting — perfect for helms, open cockpits, and crew decks that shouldn't look like furniture stores.

- **Right-click** to sit, **sneak** to dismount. Sneak-clicking *past* it places blocks normally.
- Leashed mobs can be seat-picked onto it, so animals and crew look like they're standing at their station.
- It is visible only as a **cyan wireframe** while you hold the seat item or the Analog Screwdriver and look at it.
- Works on ships — the seat travels with the ship and transforms the rider with it.
- Cannot be dyed.

## Mount Handle

The **Mount Handle** is an invisible, collision-free block that seats a player into the vehicle's crew positions. It does not hold seats itself — it points at them:

1. Right-click the Mount Handle with the **Analog Screwdriver**: "Handle selected. Right-click a Create seat with the screwdriver to link it."
2. Right-click any Create seat (or Invisible Seat) to link it. Link **several seats to one handle** to build a crew position with backups.
3. Sneak-right-click a linked seat with the screwdriver to give the role a **name** (e.g. "Driver", "Gunner") — this is what players see when choosing.

Using it:

- **Right-click the handle** to mount. One linked seat mounts you instantly; multiple seats open a role-selection screen.
- Press **R** while looking at a handle to mount or dismount — this works while scoped, so a gunner can take their station mid-firefight.
- The handle is **redstone-triggerable**: a signal mounts the linked player, great for scripted launches.
- Handles can be locked ("This vehicle mount handle is locked.") to reserve a position.

### Handles survive reloads and pastes

The handle→seat links are ship-relative, and the handle heals itself:

- **Quit + rejoin** no longer breaks the link ("That linked seat is unavailable" is fixed) — links rebase onto the ship's current runtime id, and a handle with a stale id re-captures the ship managing its own block.
- **Schematic paste:** handles rebase onto the freshly pasted ships during the paste, so pasted vehicles keep working seats with no re-linking.
- **Seat lookup is exact-block**, the same way Create's own seats resolve: a seat on a *neighboring* ship can sit within a block of yours in shipyard coordinates, and the old radius scan could then report "That seat is occupied" for your handle (or worse, mount the other ship's seat). The exact-block scan can never match a foreign ship's seat.

Typical setup: one handle at the helm linked to the driver's Invisible Seat, one at each gun linked to the gunner seats, and the role names telling your crew where to go.
