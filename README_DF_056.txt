DRAGON FRONTLINE v0.5.6 | Dragon Territory & Rider Registry
Base: v0.5.5 accepted by player. Upload only medieval-056.html and df-engine-056.html to repository root; keep earlier files.
Test: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-056.html?v=0.5.6
Commit: v0.5.6 - Dragon Territory and Rider Registry

Added strategic roster of 16 unique dragons: 10 bonded, 3 unclaimed, 3 wild placeholders; 14 city records and 10 unique rider IDs. Initial allocation is a game scenario inspired by early Dance, not a simultaneous canonical snapshot. Tessarion assigned Oldtown/HIG, Rhaenys/Meleys Driftmark/VEL, Arrax Dragonstone/TAR-B. Actual 13 models unchanged. Wild dragons have no location or model yet.
Auto rules: Kingdom -> Lore; Battle -> Sandbox. Explicit Lore/Sandbox selectable before start. Lore reserves dragons and rejects all deployment until v0.5.7; no free spawn bypass, wrong faction and riderless checks. Sandbox preserves original free deployment, mount and maximum 3 per team. Old saves missing mode load as Sandbox to preserve prior fleet. Registry appears in game header and outer dragon catalog, with all/own/current-city/unclaimed filters. Named rider check uses ID; physical rider NPC, mobilization, bonding, wild discovery and AI not implemented in this patch.

QA: 7 JS script blocks syntax checked with Node; Chromium document-injection/srcdoc test 50 assertions passed, no pageerror reported. Browser policy blocks normal URL/file navigation; CDN requests blocked; no actual WebGL, live GitHub, iPad or sustained FPS validation. Preview is actual Chromium 2D registry dialog from test. No old files overwritten.
Next: v0.5.7 Dragon Mobilization: buildings, resources, deployment eligibility.
