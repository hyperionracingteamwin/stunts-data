# Lamborghini Bravo (1974) — HBRV V21

A cockpit-only revision of the Lamborghini Bravo Stunts model by Alain il Professore, Hyperion Racing Team. The graphite shift gate and fine metallic trim are newly textured from the real interior reference. The shift gate is shown only during the original game's shift animation; the carpet background is restored afterward. All vehicle geometry, paintjobs, physics, other cockpit sprites, gear positions and knob resources remain byte-identical to V20.

## Install
Close Stunts. Back up any four existing HBRV resources. Copy `CARHBRV.RES`, `STHBRV.3SH`, `STDAHBRV.VSH` and `STDBHBRV.VSH` into your own Stunts 1.1 VGA / ReStunts data directory. Existing V20 users can update only `STDAHBRV.VSH` after backing up the V20 file.

## Validation
ReStunts engine capture: 2,415 frames of TOPBRV08. Across 2,196 resting frames, the shift-gate rectangle was exactly equal to the original DASH background. The 219 animated frames differ only in the intended region, and zero pixels outside it changed in the dashboard. Eight actual gear changes. Three original DOS BB 1.1 replays reproduced 1:59.70, zero penalty and identical physical traces over all 2,414 ticks. The cockpit animation proof was captured in ReStunts; original DOS tests confirm physical equivalence.

V20 remains available unchanged here: https://hyperionracingteamwin.github.io/stunts-data/packs/lamborghini-bravo-1974/HBRV_Lamborghini_Bravo_V20.zip

Verify the four files using `SHA256_V21.txt`.
