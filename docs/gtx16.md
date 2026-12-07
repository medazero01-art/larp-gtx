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
