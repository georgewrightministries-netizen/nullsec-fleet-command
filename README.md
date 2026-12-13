# Nullsec Fleet Command

George's EVE Online-style single-player browser RTS: a single self-contained
HTML file. Command ships, fit equipment, fight NPCs and rival empires, explore
sectors, and run a mining and trade operation. Modes: solo PvE, a configurable
Universe campaign, a frigate combat arena, and a sandbox. Desktop browser;
save format 1.

Current version: **v0.021** — percentage repair modules at k = 0.35
(Shield Booster restores 126 shield and Armor Repairer 84 armor per cycle on a
stock Vulture). George's hands-on playtest passed on 2026-12-13 — v0.021 is
accepted, which also closes the acceptance for v0.020's tenfold HP change.

## Layout
- `releases/` — immutable shipped versions, one per tag (`v0.021`, ...),
  plus the six-member release bundle zip for v0.021.
- `docs/` — the five-document set for the current release: Project,
  AI Reorientation, Engineering, Process (versioned), Manifest (versioned,
  with SHA-256 for every artifact).
- `source/` — the living copy of the current playable HTML. The implementing
  builder's `x0001` branch sources are the build of record; this repo holds
  the shipped release, its docs, and the living playable copy.
- `SHA256SUMS.txt` — checksums of the latest release files.

Releases are cut only when George calls for them.
