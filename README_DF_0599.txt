DRAGON FRONTLINE v0.5.99 | Cave Interior Exploration
Base: v0.5.98 (user accepted 10/10)
Upload medieval-0599.html and df-engine-0599.html together at the same location as previous versions.
Live: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0599.html?v=0.5.99
Trial: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0599.html?v=0.5.99&test=1
Commit: v0.5.99 Add isolated cave interior exploration and safe return
In Kingdom / Lore, walk a controlled character in TPS/FPV to within 22 world units of a surveyed cave. Unpaused, unobstructed, no ritual/guard/busy state. Use the cave entry button in the foot control tools. Exterior simulation pauses; actor stays at the entrance. Hold touch buttons or WASD/arrows, drag to turn, optional minimap. Exit button or Esc resumes exterior. No save fields, no cave loot, no actual dragon occupancy; same prototype raycast layout per cave. Trial mode has no cave entry. Tests: 12 JS script syntax checks; 13 mocked engine cases; local movement, collision, turning and safe spawn; all 138 walkable cells connected. Real iPad/browser integration not verified. Keep backup save.
