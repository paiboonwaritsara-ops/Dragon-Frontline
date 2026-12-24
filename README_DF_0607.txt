DRAGON FRONTLINE v0.6.07 | EXP-07 Summon Companion
Base: v0.6.06 (user acceptance 10/10)
Upload both HTML files to the same GitHub Pages folder. Do not delete older versions.
Commit: v0.6.07 Add free exploration-only bonded dragon summon and safe arrival
Game: medieval-0607.html?v=0.6.07
Explore: medieval-0607.html?v=0.6.07&explore=1
Instructions: Select rider and open Bond (คู่พันธะ) in TPS/FPV. Tap เรียกคู่พันธะ (ฟรี). The registered dragon is deployed in flight from a distant point, then uses existing call and landing logic. Wait for landing, then use the existing mount command. If no safe landing point, move to an open area. Existing deployed dragons use the original recall. No extra dragon beyond existing fleet cap, no duplicate, no resurrection, no free deployment in the main game or trial. No cost for initial deployment in exploration. Exploration data remains temporary. 
Checks: choose rider, free call visible, no preparation/resources, arrival, landing, mount, flight, dismount, repeat without duplicate, no main save changes.
Verification: 12 inline JavaScript scripts node --check. Chromium loaded actual engine via set_content with test-only exploration flag override: 3 rider/dragon pairs (Syrax, Vhagar, Tessarion) from field start, wrong actor rejected, repeat call no duplicate, resources unchanged, simulated flight and landing, mount finished. Separate mode/paused/follow/wait/dead guards. No real Three.js/iPad input or full flight/dismount visual test. New free deployment restricted to original court riders with registered bonds; existing field bonds keep original mechanics. Existing capacity limit and safety checks remain.
