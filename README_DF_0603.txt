DRAGON FRONTLINE v0.6.03 | EXP-03 Exploration Start Locations
Base: v0.6.02. Upload both HTML files to the same GitHub directory; retain previous versions.
Normal: medieval-0603.html?v=0.6.03
Exploration: medieval-0603.html?v=0.6.03&explore=1
Trial: medieval-0603.html?v=0.6.03&test=1
Choose a rider and one of five outdoor starts: castle (default), road, forest edge, riverbank, open field. Uses the rider's existing home city. Checks ground navigation, obstacles, nearby occupants, distance from other factions' bases and reachable walkable cells. If no matching safe candidate, returns to the default castle start and shows a message. No hidden cave or dragon positions are used. No new persistent data. Existing EXP-02 diagnostic HUD and ecology retained. This is not a teleport during gameplay: change rider/start by restarting exploration (temporary data discarded).
Tests: 12 inline JS syntax checks; Chromium real engine via DOM 15/15 rider/start combinations across Dragonstone, King's Landing and Oldtown (3 riders, five starts each, all actual requested starts, movement and ecology confirmed); 4 guard cases; 3 mock scene dialog/bridge cases. Full Three.js scene, actual Safari/iPad, long exploration and all ten riders not tested. Candidate selection is based on navigation grid and terrain heuristics; a suitable start is not guaranteed on every map.
Commit: v0.6.03 Add safe exploration starting locations
