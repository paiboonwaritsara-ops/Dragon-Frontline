DRAGON FRONTLINE v0.5.98 | Habitat Defense
Base: v0.5.97a
Upload both HTML files together at the existing repository root.
Commit: v0.5.98 Add nonlethal wild dragon habitat defense
Live: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0598.html?v=0.5.98
Trial: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0598.html?v=0.5.98&test=1
Territorial encounters occur only between idle grounded wild dragons with clear line of sight and no nearby TPS/FPV observer. Resident bonus 18%, range 60, up to 8 game seconds, cooldown 48. Losing visitor attempts retreat away from the resident habitat if safe; fallback to normal retreat. No HP damage or new save fields. Observed dragons only: 2D orange encounter ring and label, 3D threat display. Existing randomized roar clue; no exact location tracker.
Tests: 11 inline JS syntax checks, 15 isolated mocked logic scenarios. Wildlife roaming/visibility and clue creation source unchanged. Full game renderer, live browser and saves not tested. Back up saves. Actual encounter frequency may be low.
