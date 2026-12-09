# CHECK.md — Local test results

Date: 9 Dec 2026 (WIB)
Entry: Scene-Locked: The Milo Animation Formula
Slug: `u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d`

## Program runs (read-only copy, as `nobody`, cwd `/`)
- Run 1: exit 0, `entry.txt` sha256
  `5cd3e005b30ada283620b7376914b6bbdbbf7a06bd68b208b525775d749dfdb7`
- Run 2 (same output path): exit 0, identical sha256 — byte-identical.
- No-network run (`unshare -n`): exit 0, identical sha256.

## Gate
- `entry.txt`: 990 UTF-8 chars (1–1000), not only whitespace — PASS.
- `main.py` is stdlib-only, no network, no writes outside the output
  candidates; never deletes/renames/chmods `/output`.

## Freshness
- `.makefun/freshness.json`: 287 bytes, drand quicknet round 34660099
  (after competition opened 8 Dec 2026 05:23 UTC), one trailing LF.

## Kit check
- `node cli/makefun.mjs check --repo <entry-dir> --worktree`:
  4 passed, 1 failed, 14 skipped, 5 checked at submission.
- Passed: competition_open, snapshot, license_osi, entrypoint.
- Failed: transcripts_present only — no transcripts uploaded yet; the
  coordinator bundles transcripts at submit time (out of this builder's
  scope). All other transcript checks skipped for the same reason.
- At submission (repo_public, repo_owner, repo_created_after_open,
  commit_in_repo, duplicate_snapshot): to be verified by the coordinator
  at submit time; owner claim `.makefun/owner.json` is committed.
