DRAGON FRONTLINE v0.5.2 - Dynamic Lighting & Shadow System
Base: verified v0.5.1 release. Upload medieval-052.html and df-engine-052.html together to repository root. Preserve previous versions. README optional.
Demo: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-052.html?v=0.5.2
Commit: v0.5.2 - Dynamic Lighting and Shadows

3D graphics presets: Low (shadows off, DPR max 1, no fire point lights), Balanced (1024 shadow map, max 1.25 DPR, 100ms refresh interval plus camera region changes, 1 fire light), High (2048 shadow map, max 1.5 DPR, 50ms refresh plus region changes, 2 fire lights). Actual resolution capped by GPU capability. Setting stored locally. Fullscreen: sun button near zoom controls. Settings can be changed before opening 3D. Sun shadows on opaque lit geometry, excludes overlays/flat surfaces from casting. Phong water highlight, not a mirror reflection. Engine unchanged except three version labels. No new combat mechanics.

Verification: six JS scripts syntax checked; 48 checks on isolated lighting logic using mock Three objects; actual UI tested at 1180x820, 820x560, 390x700, 844x390 via Chromium set_content with srcdoc engine and emulated storage; Kingdom and Battle startup tested via Chromium, no pageerror. CDN DNS inaccessible; WebGL not rendered, FPS, real localStorage and visual shadows not verified on iPad. Screenshot is UI only, intentionally displays CDN test error. Default Balanced; switch to Low if sluggish. Next: v0.5.3 ground/wall anti-dragon game unit, no mounted archers.
