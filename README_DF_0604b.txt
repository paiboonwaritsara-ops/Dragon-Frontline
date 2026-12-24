DRAGON FRONTLINE v0.6.04b | EXP-04 Non-modal capture panel
Base: v0.6.04a. Upload medieval-0604b.html and df-engine-0604b.html together.
Commit: v0.6.04b Replace modal capture dialog with nonblocking report panel

Fix: native showModal blocked game input while animation continued. Replace with ordinary bounded report section outside the game touch surface; no modal backdrop or page-wide input lock. Sticky close button, metadata-only fallback, async PNG and 5-second timeout retained. Opening report resets held movement once; subsequent movement outside the report is available. PNG capture still depends on WebGL/browser support.

Test: 12 inline JavaScript scripts syntax checked; 13 Chromium fixture cases passed including actual click on an independent underlying walk button while report open, close, PNG/JSON downloads, timeout, cancellation, and metadata fallback. This is a Canvas/UI fixture, not real Safari/iPad or live Three.js input testing. Engine changed version string only. No save schema changes.

Test URL after upload:
https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0604b.html?v=0.6.04b&explore=1
