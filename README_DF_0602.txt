DRAGON FRONTLINE v0.6.02 | EXP-02 Field Graphics Diagnostics
Base: v0.6.01a. Upload both HTML files to the same GitHub directory. Keep previous versions.
Normal: medieval-0602.html?v=0.6.02
Exploration: medieval-0602.html?v=0.6.02&explore=1
Trial: medieval-0602.html?v=0.6.02&test=1
In free exploration TPS/FPV open เพิ่มเติม, then แผงตรวจ: ปิด to enable. ตั้งจุดอ้างอิง stores current actor position and opens HUD; ล้างจุด clears it. Shows X/Z in engine map units, camera yaw (+X = 0 degrees), straight-line horizontal displacement, map terrain, game clock, observed successful 3D renders per wall-clock second, draw calls, triangles, lighting quality. FPS is renderer throughput, not display refresh rate. HUD is off initially and not clickable; hidden while other drawers are open, in RTS, during flight/boarding, on hidden page or render failure. Reference resets when actor/map changes. No additional persistent data; engine identical except version strings. Does not reveal hidden wildlife/cave locations.
Tests: 12 inline JS syntax checks, Chromium engine DOM 3 rider starts and 3 mode guards, mock renderer DOM fixture 12 diagnostics cases and 5 viewport sizes, previous entry bridge mock 3 cases. Full integrated Three.js renderer, actual FPS, overlap with all live panels, and iPad/Safari not tested. No screenshot/persistent report export yet (EXP-04).
Commit: v0.6.02 Add exploration-only graphics and terrain diagnostics
