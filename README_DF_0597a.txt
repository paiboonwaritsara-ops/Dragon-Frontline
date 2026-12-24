DRAGON FRONTLINE v0.5.97a | Wildlife movement and visibility hotfix
Base: v0.5.97 (reported animal popping/disappearance and lack of movement; not accepted).
Upload both HTML files to the same GitHub directory.
Commit: v0.5.97a Fix wildlife roaming and visibility flicker
Live: medieval-0597a.html?v=0.5.97a
Trial: medieval-0597a.html?v=0.5.97a&test=1
Wild deer and sheep now walk when not fleeing, take short rests, avoid blocked paths, and remain within 95 units of their home. Initial wildlife discovery still requires line of sight and observer range. Once observed, animals remain rendered within a 28-unit range margin even with obstructed sight. This applies only to ordinary prey, not wild dragons or clues. Dead animals still disappear on successful hunt, with original 90-second respawn. 2D leg motion added; 3D model cache avoids re-creating meshes at each visibility change. Existing dragon behavior and save format unchanged. Wildlife remains session-only, disabled in isolated flight trial.
Validation: 11 inline JS syntax checks; 14 isolated assertions/test cases. Full gameplay and Safari/iPad not tested. Verify live Kingdom/Lore with time running. Use backup saves. Animals outside observer range or caught by a dragon can still disappear as intended.
