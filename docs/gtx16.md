# GTX 16 series (DXR tier 1.0)

Branch `gtx16-ray-miss`. Played on one PC: GTX 1660 Super 6 GB, i5-10400F, 16 GB RAM, Windows.

**Problem.** GTX 10/16 cards have no inline ray queries (DXR tier 1.1). The 64 replacement shaders that use
them were refused and their dispatches dropped, so scenes turned white or black (upstream issues #300, #570, #1195).

**What this branch does.** Those 64 shaders are also built with every ray a miss (`shaders/replace/ray_miss.hlsli`,
into `shader-replace\ray-miss`) and used on cards below tier 1.1. `LARP_RAY_MISS=0` turns it off, `1` forces it.
Other cards behave as before.

**What you get.** Readable indoor and sunlit scenes. The light is approximate: no ray-traced shadows or
reflections and no bounce light. GTX 10 cards still lack mesh shaders, so this alone does not make them work.

**Install.** Take the `larp-gtx16-...` artifact of the latest "GTX 16 build" run (Actions tab, signed in to GitHub)
and copy its contents into `Larp\bin` of a v1.2.0 Windows NVIDIA FULL package.

## Settings used

| Setting | Value |
|---|---|
| Launcher | `series-s.cmd` |
| Output / upscaler | 1280x720, FSR performance (640x368 rendered), frame generation off |
| `options.ini` | `stream_budget = 2500` |

Measured frame rate, frame generation off: about 22 to 28 fps in light scenes, 13 to 20 fps in heavy ones, with stutters.

## Notes

- **Pause menu, phone or wardrobe do not open, objects are missing:** on a 6 GB card the automatic stream budget
  was 1732 MB. Setting 2500 fixed it on this PC.
- **First compilation is slow with 16 GB of RAM:** 4 workers by default. `LARP_PRELOAD_THREADS=8` raises that, at
  about 0.5 GB of RAM a worker.
- **Frame rate halves after changing the upscaler in the game:** seen once; restarting the game restored it.

## Indoor light (branch `gtx16-ambient`)

With every ray a miss, the diffuse light the title resolves is the sky's outdoors and next to nothing indoors
(dark walls, ceilings and people), and the reflections' miss program gives floors indoors the sky's light (bluish,
burnt). This branch ports Darner's stand-in (`crates/larp-gpu/src/ambient.rs`, GPL-3.0-or-later): after the
title's diffuse resolve the light is raised to an estimate made from what the screen shows; the air of rooms and
transparent surfaces are bounded by the light around; the reflections' miss program (opaque and transparent
surfaces) is left out and its image filled with the light around the surface seen there.

It runs only where the replacements trace with every ray a miss (`LARP_RAY_MISS`). Its few passes compile at the
first frame that needs them (a thread of their own); the title's shader cache is not touched.

| Setting | Default | |
|---|---|---|
| `LARP_AMBIENT` | `0.8` | share of the estimate; `0` off; `constant:<level>` the same light everywhere |
| `LARP_AMBIENT_AIR` | `1` | the most the air scatters, as a multiple of the light around; `0` off |
| `LARP_AMBIENT_ALPHA` | `1` | the same for transparent surfaces and particles; `0` off |
| `LARP_AMBIENT_SHADE` | `1,0.6` | strength and radius (metres) of the shade in creases |
| `LARP_AMBIENT_HOLD` | `0` | share of the room's slow mean, for rooms that go dark when their lamp leaves the view |
| `LARP_AMBIENT_REFLECT` | `0.8` | share of the light around in reflections whose rays found nothing; `0`: opaque left out, transparent the sky |
| `LARP_RAYMISS_KEEP` | unset | `1` runs the miss program (the sky in reflections again) |

## Keyboard: minigames

Hold `right_stick_mouse` (Alt): the mouse steers the right stick (turning it to start a vehicle), and the
wheel presses R2 part way, a tenth a notch, held where the wheel leaves it (cutting a lock). Letting go of Alt
lets go of R2. Without Alt the wheel cycles weapons and stations as before.
