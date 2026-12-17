DRAGON FRONTLINE v0.4.3 — Walls, Gates & Fortifications
Base: v0.4.2. Upload medieval-043.html and df-engine-043.html to repository root; start a new match.
AUTO PLAY is pinned next to the game title in the 2D HUD and available in the outer header in 3D RTS.
Kingdom > Build base > Defense. Select a wall, gate, arrow tower or watchtower. For a row of walls, use two points, max 5 segments in one queue; select confirm. Gates default open; select gate toggle in Defense list. No close if occupied. Arrow towers require barracks. Watchtowers currently decorative/blocking.
16 additional defense pieces per faction; 16 regular buildings; queue max 5 shared. Defenses use shared builders and resources. No destruction/repair, fog-of-war, drag drawing, auto gate operation or full AI city walls yet. AI selects basic defenses after economy.
Tests: 24 engine assertions; 4 viewport checks; actual worker steps and gate obstruction tests; 2D and simulated 3D UI auto toggles; battle startup; JS parse. WebGL and iPad not verified.
Commit: v0.4.3 - Walls Gates Fortifications and Pinned AUTO
