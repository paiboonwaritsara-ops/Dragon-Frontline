DRAGON FRONTLINE v0.6.00 | Ecology Checkpoint & Cave Accessibility
Base: v0.5.99 PATCH. Upload both HTML files together to the same GitHub Pages directory. Keep a copy of the previous version and save data.
- Correct palm canopy height: central crown overlaps trunk; leaves lowered and palm wind amplitude reduced.
- Cave placement: on start/load, aim for at least two reachable cave sites and one moderately distant site where space permits. Existing discovered sites remain unchanged. Navigation connectivity, approach clearance, and spacing checked. No hidden cave coordinates published by the survey/status UI.
- Registry status explains mode, pause, discovered cave count or entry proximity. Real Kingdom / Lore only. Cave entry still within 22 world units, on foot, with a clear approach. Cave discovery uses the existing 68-unit cap (reduced by fog/observer range).
- Existing wildlife, hunt, territory, clues, bond, and shelter save logic unchanged. Interior remains a separate raycast prototype, no real dragons inside. Old saves may acquire extra undiscovered cave sites on load.
Validation: 12 inline JS syntax checks; 12 cave placement/discovery mock cases; 13 cave session mock cases; cave walking/wall/turn checks. Prior wildlife and encounters mock fixtures rerun (14 and 15 cases), not full live integration. No live iPad/Safari or 3D render validation.
Commit: v0.6.00 Improve cave accessibility and fix floating palm canopies
Game: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0600.html?v=0.6.00
