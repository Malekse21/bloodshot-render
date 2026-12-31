# bloodshot-render

Render workspace for a Bloodshot film — **Reading Room**, a path-traced 3D interior written in the [Blood](https://github.com/anomalyco/blood) language for [Bloodshot](https://github.com/anomalyco/bloodshot).

The film source is `reading_room.blood` (pinned upstream Bloodshot commit `28a7d870141fec85c0468d960c206c8b3cd78644`). The GitHub Actions workflow clones upstream, installs the pinned toolchain, builds the film, and renders stills on free standard runners using the CPU path tracer.

## Rendering

Run the workflow manually (**Actions → render → Run workflow**) and pick a preset:

| Preset | Output | Notes |
|---|---|---|
| `test` | 640×360, 8 spp, frames 0/30/57/120 | Pipeline check, ~2 min render |
| `stills` | 960×540, 24 spp, frames 0/60/150/239 | Good-looking previews |
| `hd` | 1920×1080, 48 spp, frame 0 | Hero frame |

Stills land as a `stills` artifact on each run.

Adjustable look parameters (without recompiling): `sun_az`, `sun_el`, `sun_power`, `sky_power`, `lamp_power`, `fire_power`, `exposure`, `fstop` — pass e.g. `--set sun_az=0` to the render command in the workflow.
