DRAGON FRONTLINE v0.5.96 | Wild Dragon Natural Hunting
Base: v0.5.95, accepted by user. Upload both HTML files to the same GitHub directory.
Commit: v0.5.96 Add finite wild prey and natural dragon hunting
Live: medieval-0596.html?v=0.5.96
Trial: medieval-0596.html?v=0.5.96&test=1

Kingdom/Lore live only. Up to 70 wildlife slots (deer and wild sheep), safe spawn attempts, not all slots are necessarily populated. Visible animals render in 2D/3D within observer range and line of sight. Wild dragons hunt when hunger reaches 45, only on the ground, within habitat radius + 65 units, with safe direct path. Prey flee from nearby wild dragons within 48 units; hunt timeout 22 game seconds. Successful capture within 11 units removes that prey, reduces hunger by 40 (deer) or 32 (sheep), and attempts to create carcass/claw/scale clues using existing rarity limits. Failed hunt does not feed or create carcass. Respawn attempt after 90 game seconds; if unsafe retry later. No food credited to kingdom stocks. Bonded dragons retain previous care and routines. No automatic dragon location disclosure. Wildlife population and chase targets are session-only and reinitialized on load; old forage state resets to rest. Existing territory and shelter save extension preserved. Simple models, no attack animation, no pathfinding around obstacles.

Validation: 11 inline JS syntax checks, 12 isolated logic checks. No full browser / Three.js / iPad gameplay verification. Back up saves before real testing.
