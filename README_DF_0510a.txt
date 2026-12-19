DRAGON FRONTLINE v0.5.10a | 3D Scene Recovery & Adaptive Fog
Base: v0.5.10 Tracking & Livestock Fix.
Upload medieval-0510a.html and df-engine-0510a.html into repository root. Keep older versions.
Test: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0510a.html?v=0.5.10a
Commit: v0.5.10a - Adaptive Fog and 3D Scene Recovery

Fix: old fog ends at 115 render units while default RTS camera focus depth is 145. Adjust RTS fog near/far by camera depth and map size. Retain riding fog.
Reset RTS camera on entry; constrain RTS pan to map + 6 render units. Temporary clear visuals for 2 frames on entry/recovery. Does not alter actual weather.
Header button ตรวจ/กู้ 3D opens diagnostic panel; กู้ฉาก rebuilds scenery, resets camera and viewport. Two consecutive exceptions trigger one retry, then two more fall back to AI view; 20 successful frames rearm recovery. Context loss/restoration is handled separately. No iframe reload or save deletion. Fallback releases manual riding controls as existing AI button does.
Renderer scenery cache commits only after successful construction. Engine file unchanged except version labels.

Tests: 7 inline scripts syntax checked with Node; 350 assertions on fog/camera/recovery helper functions; embedded Chromium test with forced CDN import failure verified title, visible AI iframe and API, recovery button message, no uncaught JS errors. ZIP integrity verified.
Limits: no real WebGL test: CDN DNS unavailable and Chromium blocks local navigation. Embedded test uses srcdoc only for test. No claim that every possible blank scene is fixed. Collision clipping issue still queued for v0.5.11. No new bonding mechanics.
