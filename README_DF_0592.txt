DRAGON FRONTLINE v0.5.92 | Live Bonded Companion & Sword Sheathing
Base: v0.5.91 PATCH (previous patch supplied in conversation).

FILES: medieval-0592.html, df-engine-0592.html
Upload both HTML files to the same GitHub Pages directory. No previous HTML files need removal.
Commit: v0.5.92 Add live ground companion follow and automatic sword sheathing
Normal: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0592.html?v=0.5.92
Trial: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0592.html?v=0.5.92&test=1
Links are intended for use after upload, not confirmed deployments.

CHANGES
- TPS controlled character has a separate left-hip scabbard and hilt. Walking hand is not forced into combat pose. First attack queues 0.32 game-seconds of draw before calling the existing strike API. Repeated valid attacks extend combat duration. Automatic stow starts five game-seconds after the last successful strike request (including misses), with 0.35 game-seconds of visual transition. Existing damage and cooldown remain unchanged. Pending draw cancels when paused, boarding, incapacitated, guarding, dodging, during hand/rite interactions, or during companion feeding/petting; page/visibility changes reset the presentation. Uses existing attack button, not a new key binding.
- Scabbard remains visible for the court rig and mounted rider representation. FPV blade is only visible during draw/combat/stow; shield and reaching-hand rendering remain independently enabled. Other occupational tools are unchanged outside direct field control. Motion is procedural, not IK; the blade swaps between hip hilt and hand partway through transition.
- Existing live bonded dragon follow command chooses a ground route when the dragon is nearby/on ground; respects existing corridor/path safety, stops near rider, resumes as rider moves, waits/retries when blocked, and stops if too distant. Existing airborne following and trial follow behavior remain. Command state remains transient, not persisted; no new save schema.
- For newly promoted live wild dragons, initial post-bond trust is derived from actual ceremony trust (65%, clamped 25..65); retained existing trust/hunger save properties and pet/feed behavior. Reserve/queued dragons retain prior initialization rules. No trial score copied to real game.
- Dynamic wild dragon tracking code is unchanged.

ACCEPTANCE CHECKLIST
1. TPS standing/walking: sword sits on left hip, no blade in hand.
2. Press attack once: draw, then swing and hit/miss feedback.
3. Continue attacking: no re-draw each hit; timer refreshed.
4. Stop attacking: stow after 5 seconds (game time) + short transition.
5. Switch FPV: idle no blade, attack blade visible, shield and dragon hand gestures work.
6. Mount/dismount: no sword in hand during mounting; sheath visible where applicable.
7. Call and follow live bonded ground dragon; dragon waits near player and resumes on movement.
8. Obstacle or excessive distance: no walking through obstacles; wait command cancels follow.
9. Newly bonded live dragon receives initial trust; save/load retains existing hunger/trust fields.
10. Regression: prior tracking, trial, building walls and occupational tools still function.

LOCAL VERIFICATION
- Node syntax checks: 10/10 inline JavaScript modules/scripts.
- Extracted-function tests with stubbed game dependencies: 12/12 (sword state and input, command selection and follow branches). Not actual 3D simulation or rendered collision testing.
- Existing v0.5.91 tracking test harness: 16/16; source tracking block in both versions identical.
- Chromium headless about:blank launch timed out; no browser visual, iPad, PC, or actual save/load test performed.
- No new full IK rig, no collision solver for blade/scabbard; visually inspect clipping with walking and mounting. Ground following is restricted to existing safe-route search; complex obstacles may require manually moving/reissuing commands. Test with backup save before using real saves.
