# Changelog

## Unreleased
- CI and release jobs have a 10-minute time limit (`timeout-minutes`) instead of GitHub's 6-hour default; the slowest so far took about a minute. The game is unchanged.

## 0.3.0 — 2026-10-27
- Prize boxes every 120–220 m: freeze the avalanche for 4 s or push it back 50 m.
- Configurable game speed (Chill/Normal/Fast/Turbo) via G or the Game menu (⌘1–⌘4); simulation substeps at 60 Hz.
- High scores record the slowest speed used in a run.
- First public release: universal (Apple silicon + Intel) app in a drag-to-Applications DMG, built and published by GitHub Actions.

## 0.2.0 — 2026-10-27
- Synthesized music loop, avalanche rumble and sound effects; M cycles music/effects/mute.
- Random creature attacks with edge warnings: penguin, polar bear, yeti (snowballs), narwhal.
- Combo multiplier (×1–×8, 3 s window) across spins, grabs, big air, gates, clears, creature hops and close calls.
- Local top-10 high-score table with name entry; H shows it from the title.
- Snapshot dev mode runs silently against a throwaway leaderboard and can force creatures.

## 0.1.0 — 2026-10-27
- First playable: steering, tuck/brake, jumps and ramp spins, moguls, gates, trees/rocks,
  chasing avalanche with gap meter, procedural course, best score, pause on focus loss.
