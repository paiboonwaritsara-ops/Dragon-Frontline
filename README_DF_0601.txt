DRAGON FRONTLINE v0.6.01 | EXP-01 Free Exploration
Base: v0.6.00a
Upload both HTML files to the same GitHub directory. No need to replace prior versions.
Normal: medieval-0601.html?v=0.6.01
Exploration: medieval-0601.html?v=0.6.01&explore=1
Trial: medieval-0601.html?v=0.6.01&test=1
Exploration: select a rider (10 options), start TPS outside the castle, switch FPV or return RTS. Wildlife and caves use normal Kingdom/Lore rules; no hidden locations revealed. Crossing territory boundaries does not require confirmation in exploration. Use จบสำรวจ to return to normal mode. Saves and settings in exploration are temporary in-memory; reload or close discards them. Normal gameplay simulation (including AI) continues; this is not invulnerability or a graphics-only scene.
Tests: 12 inline JavaScript scripts syntax checked. Chromium engine DOM test (set_content, injected query for testing only): 3 rider starts, enter/leave/reenter, movement, wildlife and cave generation; mode guards checked for normal, trial and conflicting query. Full Three.js / iframe integration and iPad interaction not verified; local HTTP navigation blocked by administrator.
Commit: v0.6.01 Add isolated free exploration with rider selection and live ecology
