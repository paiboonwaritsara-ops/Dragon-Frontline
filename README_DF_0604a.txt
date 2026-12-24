DRAGON FRONTLINE v0.6.04a | EXP-04 Capture Stability Fix
Base: v0.6.04. Upload both HTML files to the same GitHub directory.
Game: medieval-0604a.html?v=0.6.04a
Exploration: medieval-0604a.html?v=0.6.04a&explore=1
Commit: v0.6.04a Reduce capture workload and add metadata-only fallback

Changes: metadata dialog opens first; single frame copied at maximum scene side 800 px, footer 104 px; asynchronous canvas.toBlob PNG encoding, Blob URLs, cleanup; 5-second timeout for responsive event loop; separate metadata-only action avoids GPU readback. If capture freezes the entire browser, timeout cannot run; reload and use metadata-only + device screenshot. Export JSON remains available while waiting or if image fails. Does not change gameplay, save schema, or engine logic (engine version only).

Checks: 12 inline JavaScript blocks syntax checked. Chromium Canvas2D fixture 13/13 (initial guard, dialog, next-frame coordinates, JSON, PNG, cleanup, metadata-only, null blob, timeout, cancellation, map change, FPV, exit guard). Real WebGL/Safari/iPad not tested; GPU readback may still stall. User verification required.
