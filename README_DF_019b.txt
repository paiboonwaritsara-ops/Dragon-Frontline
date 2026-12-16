DRAGON FRONTLINE v0.1.9b - RTS Camera Rotation Fix (cumulative)
Base: v0.1.9a. Upload all three files to repository root. Earlier patch not required to open this page. Open medieval-019b.html?v=0.1.9b after Pages publishes.
Change: reverse sign of two-finger twist in the 3D RTS viewport to follow the screen rotation of the fingers. One-finger drag, pinch zoom, camera buttons, 2D command screen and dragon steering patch unchanged. 2D command screen does not implement rotation.
Tests: Node syntax for all 3 inline scripts; 25 assertions on extracted actual gesture functions (clockwise/counterclockwise, angle wrap, zoom, drag, finger count changes); exact source comparison except twist sign/version/engine filename; ZIP integrity. No actual WebGL/iPad test.
Checklist: open/start; RTS drag; pinch in/out; clockwise/counterclockwise; release/restart gestures; buttons/reset; ride dragon left/right; AI continues; no freeze.
Next: v0.2.0 Dragon Fire System after acceptance. Westeros city selector, per-city maps, houses and Plan C remain on roadmap.
