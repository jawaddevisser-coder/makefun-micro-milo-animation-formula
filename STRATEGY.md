# Strategy — Scene-Locked: The Milo Animation Formula

## Competition
- Slug: `u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d`
- Title: Scene-Locked: The Milo Animation Formula
- Prize pool: $2 (1st $0.91 / 2nd $0.64 / 3rd $0.45)
- Deadline: 9 Dec 2026 12:25 WIB
- Judge: pairwise AI judge (animation-director brief), criteria in order:
  1. prompt formula applied scene by scene, on the Milo story
  2. character lock (same cat, same design/proportions every scene)
  3. sound lock (rain + lantern hum consistent)
  4. concrete workflow, tool chain and settings
  5. visual quality (lighting, colour, camera, coherent start to finish)
- Gate: `/output/entry.txt` must be UTF-8, 1–1000 chars, not only whitespace.

## Entry design (990 chars)
The entry is a dense, followable formula, not a sketch. Every line earns its
place against a judge criterion:

- **LOCK block** — one verbatim character spec pasted into every prompt
  (orange tabby, amber eyes, white chest patch, round ears, head 1/3 body,
  cel-shaded 3D, hex #E8862E, never photoreal). This is the character lock.
- **TEMPLATE** — a composable prompt formula: LOCK + action + camera +
  light + sound, with fixed output constraints (same cat, same lantern,
  16:9, 24fps, no text).
- **SOUND** — numeric locks: rain −18 dB every scene, lantern hum 220 Hz
  −24 dB from scene 4, piano motif C–Am–F–G at 72 bpm only in scenes 1/5/7,
  no dialogue, one meow in scene 3.
- **WORKFLOW** — 7 numbered steps a stranger can follow: storyboard,
  ref sheet with locked seed 42, image-to-video (Pika/Kling, motion 3/10,
  seed locked), 2x upscale, DaVinci teal-orange LUT, −14 LUFS mix,
  freeze-frame continuity check.
- **SCENES** — 7 beats from the first rainy street to the lantern glow at
  dawn, each one sentence, each carrying the story forward.
- **LOOK** — colour war (blue rain vs amber lantern), low-angle 35 mm,
  rim light on wet fur, rain at 45°, lantern as sole warm light.

## Why this shape wins pairwise
- Criterion 1 is the first tie-break: the entry is explicitly scene-by-scene
  and names the story in the title line.
- Criteria 2–4 are answered with numbers and verbatim blocks, not adjectives,
  so a judge comparing two entries finds concrete differences fast.
- 990 chars sits just under the 1000-char gate: maximum content density
  without risking the gate, and a smaller text wins exact ties.

## Risks
- Brevity vs completeness: some rival entries may list more scenes or tools.
  Mitigation: every judge criterion is covered with at least one concrete,
  checkable element; nothing is pure flavour.
- No network at grade time: main.py is stdlib-only and writes a fixed
  string, so the run is deterministic and byte-identical every time.
