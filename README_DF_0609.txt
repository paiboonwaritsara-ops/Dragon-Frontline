DRAGON FRONTLINE v0.6.09 OPT-02
Base: v0.6.08 OPT-01. Upload both HTML files together.
Spatial foliage batches 30 renderer units; pine/palm low geometry beyond 50 units from batch bounds, restore at 42. Broadleaf retains original geometry. Village decorative doors use same hysteresis from village origin. Native frustum culling per foliage batch. Wind indices retained. opt02=off restores original batching and full detail. opt01 remains independent. No save schema changes.
Test normal and ?explore=1&opt02=off, same camera, compare calls/triangles in recovery panel and EXP-05. Check 2D, RTS, TPS, FPV, summon, landing, city switch, wind, villages and near/far transitions. More batches can increase calls; actual FPS not verified. No live deployment.
