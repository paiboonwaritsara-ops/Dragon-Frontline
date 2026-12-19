DRAGON FRONTLINE v0.5.5 | Dynamic Day & Night
Base: v0.5.4a (iPad 3D acceptance still pending).
Upload medieval-055.html and df-engine-055.html together to GitHub main. Keep older versions.
Test: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-055.html?v=0.5.5
Commit: v0.5.5 - Dynamic Day and Night System

Shared game clock: starts 08:00, 240 game seconds per full day; manual dawn 06:00, day 12:00, dusk 18:00, night 00:00, auto.
Cycle using clock button. Combines 5 weather modes with daylight.
2D night overlay and building glow, 3D sun/moon/stars and bounded torch lights, dynamic shadow direction, existing quality settings. Human FPV viewing range is modified by daylight/weather; no new AI detection or fog-of-war rules.
Save/load preserves daylight mode and weather.

Verification: Node syntax 6 inline scripts passed. Chromium direct engine: 25 weather/daylight combinations returned finite values with no page errors; save/load roundtrip in Battle and Kingdom passed using simulated localStorage; invalid mode rejected. Night preview is from actual 2D engine.
Limitations: Three.js CDN unavailable in test environment, local HTTP navigation blocked; 3D WebGL rendering, real browser storage, iPad FPS and deployment not verified. No claim that v0.5.4a black screen is accepted.
Next: v0.5.6 city dragons and individual rider registry after acceptance. All previously approved GFX/SCALE and rider/LORD/TERR/MOUNT plans retained.
