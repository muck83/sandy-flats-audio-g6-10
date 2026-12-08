# Sandy Flats K-10 narration, Grades 6-10

Narration clips for the lessons in [sandy-flats-arcade/k10](https://github.com/muck83/sandy-flats-arcade/tree/main/k10), served by GitHub Pages at https://muck83.github.io/sandy-flats-audio-g6-10/.

- Layout: `<module>/<key>.mp3` plus `<module>/manifest.json`. The key is the FNV-1a hash of the spoken line, computed the same way by the lesson engine (`k10/g23/engine.js`) and by the narrator.
- Voice: Kokoro-82M, `af_heart`, speed 0.9, mono MP3 at 24 kHz, 32 kbps.
- Made by `k10/g23/tools/narrate.py` in the main repository, which writes into a checkout of this repository placed next to the main one. Don't edit clips by hand. See the "Narration" section of `k10/CLAUDE.md`.
- History may be reset when the whole set is re-voiced, so old clips don't pile up toward the 1 GB Pages limit.
