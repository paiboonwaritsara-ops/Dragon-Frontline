DRAGON FRONTLINE v0.6.01a | EXP-01a Exploration TPS Scope Fix
Base: v0.6.01. Upload both HTML files to the same directory. Keep previous versions.
Normal: medieval-0601a.html?v=0.6.01a
Exploration: medieval-0601a.html?v=0.6.01a&explore=1
Trial: medieval-0601a.html?v=0.6.01a&test=1
Fix: the exploration dialog called show515/switch517/mode517 outside their 3D lexical scope. An explicit bridge initialized inside the 3D scope now selects the rider and enters TPS; the dialog waits for both bridge and renderer readiness, and verifies the actor ID. Dark dialog styling matches the game. Engine gameplay and temporary storage unchanged except version strings.
Tests: 12 inline JS syntax checks; Chromium engine DOM test of 3 rider starts and 3 mode guards; Chromium dialog fixture using actual dialog handler and bridge with mocked scene/engine, 2 success cases and 1 failure case, including readiness gate. Full Three.js renderer unavailable (CDN DNS failure), real iPad and complete UI integration remain unverified.
Commit: v0.6.01a Fix exploration TPS initialization scope
