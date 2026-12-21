# Interval, Mosaic & Halo

Original three-pair evaluation package for ClawHunt #5194, batch 025/30. Three independent designed motion films with complete separately editable native scenes and deterministic shared source for the accompanying videos.

| Sample ID | Design | Duration | Frames |
|---|---|---:|---:|
| sample_047601 | CLOCKWORK / INTERVAL — decorative gear assembly, interlocking radial turns and sweeping hands, release into graphic constellation | 18s | 432 |
| sample_047631 | METRO / MOSAIC — scattered chromatic modules become a coordinated grid, typographic M, exchanged grid and resolved mosaic | 42s | 1008 |
| sample_047691 | HALO / TESSELLATION — kinetic seed, radial expansion, grid, wave, rosette and halo formation | 66s | 1584 |

Each is a conceptual graphic design film, not an asset turntable, and uses original mesh geometry, orchestration and color systems. Mechanical/timepiece motifs are illustrative, not real gear engineering; transit motifs show no actual routes or operational data. No stock or buyer assets were used.

## Files and reproducible playback
See `meta/metadata.jsonl` for the actual project/video paths, duration, format and configuration. Each `data/sample_ID/project` contains an independently runnable project, a native `scene.blend` with named editable mesh objects, materials, orthographic camera, F-curves, chapter labels and packed fonts, and the source used for generation of the matching video. Each `data/sample_ID/video.mp4` is H.264 1920×1080, 24 fps. The exact video renderer and native scene use the same underlying 3D meshes and per-frame transformation matrices; Blender Workbench lighting and live timing text have small differences from the software rendering path, so use the latter for exact MP4 reproduction.

From an individual project directory, install pinned Python requirements and have FFmpeg and Blender 4.3.2 on PATH. Replace KEY with clock, metro or halo respectively:
```
python render.py KEY --output restored.mp4
python render.py KEY --frame 100 --output frame.png
python qa.py KEY ../video.mp4
blender -b --python-exit-code 1 -P native.py -- KEY rebuilt.blend
blender -b rebuilt.blend --python-exit-code 1 -P reopen.py -- KEY
```
`VERIFICATION.md` reports actual decoded stream, independent source checks, native matrix checks and native reopen results. Each project audit includes detailed JSON and native preview. Verify archive contents using SHA256SUMS.txt. Open fonts are licensed SIL OFL with included notices. All graphic scene content is original. Full 150-pair production is subject to approval of these three sample pairs, written agreed requirements and use-rights terms, schedule and funding.

Halo's opening storyboard `halo-opening-study.jpg` shows actual source frames at 0, 2, 4, 6, 8, 10, 12, 15 and 18 seconds. The seed intentionally grows from a small initial mark into a visible orbit by 4s, then a larger coherent ring, before the later grid and rosette transformations.
