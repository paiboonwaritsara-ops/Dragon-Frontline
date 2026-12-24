DRAGON FRONTLINE v0.5.97 | Wild Encounters & Wildlife Art
Base: v0.5.96; user requested next plan and animal art correction. Full v0.5.96 checklist not explicitly confirmed.
Upload both HTML files to the same GitHub directory.
Commit: v0.5.97 Improve wildlife proportions and add nonlethal wild dragon encounters
Live: medieval-0597.html?v=0.5.97
Trial: medieval-0597.html?v=0.5.97&test=1

Wildlife: distinguish deer antlers, long neck, slender legs and sheep wool, short legs and dark face in 2D and 3D. 3D models use shared geometry and the same df047Human(k) world scale as villagers; four articulated leg pivots move only when wildlife actually changes position. 2D uses recognizable side silhouettes with a bounded readable size. Existing hunt, prey populations, respawn and observer gating retained.
Wild dragon encounters: Kingdom/Lore live only; two idle ground wild dragons within 42 world units, unobstructed line of sight, neither near active foot-mode observer (65 units). Larger effective size wins (Cannibal multiplier 1.45, tie broken by ID); display faces other dragon, yield attempts a safe 42-unit retreat. If blocked, holds position. Interaction lasts up to five game seconds, 32-second per-dragon cooldown. No combat, injuries, food gain, changes to ownership or territorial sites. No interaction with bonded fleet. Amber ring on already-visible wild dragons only; no extra position data. Encounter records are session-only, transient retreat goal removed from saved wild state.
Validation: 11 inline JS syntax checks; 21 isolated logic checks including 12 hunting regressions. No full browser/Three.js/iPad gameplay verification; model proportions and appearance still need in-game review. Use backup saves.
