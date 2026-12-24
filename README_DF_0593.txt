DRAGON FRONTLINE v0.5.93 | Living Dragon Routine
Base: user-accepted v0.5.92 PATCH.

UPLOAD: medieval-0593.html and df-engine-0593.html to the existing GitHub Pages directory. Keep previous versions.
Commit: v0.5.93 Add opt-in bonded dragon daily routines and paid stable meals
Normal: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0593.html?v=0.5.93
Trial regression: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0593.html?v=0.5.93&test=1
URLs intended after upload, not deployed/verified here.

CHANGES
- Open dragon catalogue, select a live owned bonded dragon, and enable its routine. Default off, per-dragon, session only. No changes to save schema or trial mode. RTS commands disable that dragon's routine; existing companion follow/wait takes priority. Danger, rider, combat, movement orders and other busy conditions suspend the routine. 
- During daylight, a safe, idle, fed dragon can walk short routes around an anchor (target 12–26 world units from anchor). Ground-only; checks navigation, building/resource rectangles, nearby people and other dragons, and burning locations. Stops if blocked, no teleport or automatic flight. Remains near its rider when nearby instead of wandering.
- Nighttime or low energy/health prioritizes rest (existing sleep pose and energy recovery); not a new healing system. Night uses existing game clock, 18:00–06:00.
- Hunger >=65 near a safe owned stable: consumes five meat from existing stock; hunger -30, energy +10, no extra trust or HP, 20 game-second meal cooldown. No free food, no animal hunting simulation. Away from stable or without sufficient stock, waits for feeding. Existing hunger/trust, stock and save behavior retained. Existing stable keeper remains separate; meal marks prior feeding to reduce duplicate delivery.
- Routine status displayed in dragon catalogue and existing TPS companion care panel. Wild dragon tracking and sword draw/sheath untouched.

ACCEPTANCE
1. Select live owned bonded dragon, catalogue displays routine toggle (off initially).
2. Enable and observe status when idle, away from rider in safe open area during daylight.
3. Dragon walks short distances without passing through blocked route, then rests.
4. Switch to nighttime; dragon rests rather than roams (if no competing command).
5. Near rider, stays nearby instead of roaming.
6. Hungry dragon near safe stable consumes five meat; verify hunger and energy change.
7. No stock or away from stable: no free meal, status indicates waiting.
8. Give RTS stop/move or companion follow/wait; verify command priority and no competing autonomous walk.
9. Save/reload: old data retained; routine defaults off after reload.
10. Regression: sword sheath, tracking, mounting, trial, original stable care.

LOCAL VERIFICATION
- Node syntax: 10/10 inline executable scripts.
- Extracted functions with stubbed dependencies: 14/14 test groups. Includes eligibility, toggle, route bound, blocked route, rest, food accounting and cooldown, lack of stock/away, danger, rider proximity, existing follow priority, RTS command priority, and transient state.
- Not a real browser/gameplay/3D test. No device testing or real save/load performed. Navigation checks use existing geometry; complex paths may not be found. No new animations or true prey/hunting mechanics. Use copied save for testing.
