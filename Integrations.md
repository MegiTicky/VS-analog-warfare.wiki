# Integrations

VS Analog Warfare plays well with the mods a vehicle build usually has on board. All integrations are **optional** — when a companion mod is missing or an incompatible version, you get a one-time chat warning and only that feature switches off. Validated versions per release line are listed on [[Vehicle-Setup]].

## DriveByWire / Create Tweaked Controllers — scope as controller

A scope can act as a **wireless tweaked controller**: while you are scoped, keys **1–8** send wire signals on a DriveByWire channel, so you can drive throttles, clutches, and lights without leaving the gunsight.

Setup: right-click the scope with the **Analog Screwdriver**, and in the link screen click **Add controller**, then right-click a **Tweaked Controller Hub** ("Scope linked to Tweaked Controller Hub. Scope keys 1-8 send wire signals.").

When you open the scope, the server swaps a live, hub-linked tweaked controller into your main hand (your own held item is stashed and returned when you close the scope), and the game's full controller pipeline runs. If you are already holding a configured controller, it is used as-is.

## Ping Wheel & Steve's Army — pings through the scope

Pings used to raycast from the real player's head — which the scope freezes — so a ping landed wherever you looked *before* scoping. Both mods now aim along the **scope view** instead:

- In the normal scope view, a ping lands where the **reticle** points (the same ray the rangefinder uses).
- In the scope's **third-person view**, the ping follows the rendered orbit camera's ray, so there's no parallax from the camera back-off.
- Ping Wheel entity pings (live-follow markers) work through the scope too, and the **V-key rangefinder** shares the same ray — it measures from the orbit camera in third person.

This works through a general compat layer: while you are scoped, your eye position and look vector report the scope view's ray, so other player-ray mods (ping/spotter mods, crosshair targeting) aim at the reticle too. Toggle it with the client option `virtualizePlayerLookWhileScoped` (on by default); the Ping Wheel / Steve's Army compat keeps working even with the toggle off. Both integrations are probed at load and silently skip when the mods are absent (tested against Ping Wheel 1.12.0 and Steve's Army 0.4.0).

## Steve's Army — vehicle crew

While a setup recording is running, spawning/placing **Steve's Army vehicle crew** is captured as part of the recording. On replay the crew spawns at the recorded seats, sits down, is owned by the player who ran the setup, and re-runs don't duplicate them. See [[Vehicle-Setup]].

## CBCTB — ballistic goggles

Vehicle setup links **CBC Terminal Ballistics** goggles: on replay a fresh goggle is minted, pre-linked to the recorded cannon mount, and handed to the placer — no need to obtain and link one by hand.

## Trackwork — suspension stiffness

Using the **Trackwork Toolkit** stiffness mode on a suspension track during a recording captures the stiffness; after a schematic paste, the replayed track gets the same stiffness.

## Create Ender Transmission — isolated pasted networks

Transmitters configured during a recording are captured with the setup. When the vehicle is pasted:

- Each pasted copy gets a **per-placement network identity** (the first 16 characters of your password are preserved, a placement suffix is appended). The rename is applied when you **run the setup** after the paste (right-click the Setup Block), and the placement id persists on the block — so isolation still applies after a world restart.
- Transmitters that shared a channel *inside one vehicle* stay connected to each other, but two pasted copies of the same schematic **cannot talk to each other** — no crossed wireless lines between sibling vehicles.
- Unrecorded transmitters are untouched, so intentional shared/base networks keep working.
- To attach an external engine to a pasted vehicle: **sneak-right-click the vehicle's transmitter with the Analog Screwdriver**, then right-click the external transmitter — the vehicle's channel and password are copied to it ("Ender transmitters paired.").
- The transmitter GUI's password field is extended to 32 characters.

*On the main line (0.5.1), transmitter isolation after a paste is currently unreliable — see the known limitations on [[Vehicle-Setup]].*

## VMod — schematic paste rebasing

VMod schematics are the reason recorded setups work: when a vehicle is pasted, all recorded actions and links (scope↔cannon, stabilizer, setup actions, transmitter identities, DBW hub links) are **rebased onto the newly placed ships** automatically. Paste → right-click the Setup Block → the vehicle comes alive. See [[Vehicle-Setup]].

## Tallyho — weapon registration (vs2.3 line only)

On the vs2.3 line, **Tallyho** weapons — including periscope cameras and missiles — register automatically while a setup recording runs, and replay on the pasted vehicle. On the main line (VS2.4+), ship schematic features are provided upstream instead.