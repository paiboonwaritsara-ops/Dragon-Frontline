DRAGON FRONTLINE v0.5.4a — 3D Black Screen Hotfix

Upload the two HTML files into the repository root. Keep older versions.
Test: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-054a.html?v=0.5.4a
Commit: v0.5.4a - Fix 3D Black Screen and Free Look Scope

Fix: df052Update referred to an undeclared df052WaveMat. Use the declared df050WaveMat.
Also fix clearGesture scope used by setFreeLook. Engine changes limited to version labels.
Tests: 6 inline scripts node --check; old ReferenceError reproduced; 24 lighting function mock cases passed; two Free Look scope tests passed; TypeScript name/scope scan of 3D module reports no unresolved names in checked categories; Chromium direct HTML content Kingdom and Battle startup passed.
Limitations: WebGL/Three.js CDN and iPad not tested; CDN DNS unavailable. Test 3D view and weather switching on device before accepting.
