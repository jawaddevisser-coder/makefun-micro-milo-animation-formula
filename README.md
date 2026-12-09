[![make.fun](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d) [![rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/jawaddevisser-coder/makefun-micro-milo-animation-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d) [![reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/jawaddevisser-coder/makefun-micro-milo-animation-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

# Scene-Locked: The Milo Animation Formula

Entry for the [make.fun bounty](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d): the formula that makes AI animation video of **Milo the Orange Cat and the Rain Lantern** hold character, sound and visual quality scene after scene — from the first rainy street to the lantern's glow.

## What it is

`main.py` (stdlib only, deterministic) writes a 990-character formula to
`/output/entry.txt`. The formula contains:

- **LOCK** — a verbatim character spec pasted into every scene prompt (same
  cat, same design and proportions, every shot).
- **TEMPLATE** — a composable prompt formula: LOCK + action + camera +
  light + sound, with fixed output constraints.
- **SOUND** — numeric locks: rain −18 dB in every scene, lantern hum
  220 Hz −24 dB from scene 4, piano motif C–Am–F–G at 72 bpm in scenes
  1/5/7, no dialogue, one meow in scene 3.
- **WORKFLOW** — 7 concrete steps: storyboard, ref sheet (seed 42),
  image-to-video (Pika/Kling, motion 3/10, seed locked), 2x upscale,
  DaVinci teal-orange LUT, −14 LUFS mix, freeze-frame continuity check.
- **SCENES** — 7 beats from the rainy street to the lantern glow at dawn.
- **LOOK** — blue rain vs amber lantern, low-angle 35 mm, rim light on
  wet fur, rain at 45°.

## Run

```sh
python3 main.py
```

Writes `entry.txt` to `$MAKEFUN_OUTPUT_DIR`, then `/output/entry.txt`,
then the script's own directory as fallback.

## Files

- `main.py` — the entry program
- `STRATEGY.md` — judge-criteria strategy
- `CHECK.md` — local test results
- `LICENSE` — MIT

## License

MIT — see `LICENSE`.
