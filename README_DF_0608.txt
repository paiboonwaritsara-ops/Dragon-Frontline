DRAGON FRONTLINE v0.6.08 | OPT-01 Local Static Draw Call Batching
Base: DRAGON_FRONTLINE_v0.6.07_PATCH.zip (user accepted 10/10).
Base archive SHA-256: 79cc3303672b800e4029851971ad118226bbf243369b6e1aaf7ceccdf2912fba
Upload both new HTML files to the same GitHub Pages folder. Keep previous versions and saves.
Commit: v0.6.08 OPT-01 Batch static bridge and siege meshes
Expected test URL after upload and publishing: https://paiboonwaritsara-ops.github.io/Dragon-Frontline/medieval-0608.html?v=0.6.08
Explore: same URL with &explore=1. Reference mode: add &opt01=off (same release without the new batching).

Changes: local instancing for identical opaque box meshes within each terrain bridge and each siege wall segment. Existing geometry, material, local transform, shadow classification and parent wall scale/visibility are retained. No new distance culling or LOD; existing terrain/foliage batches remain unchanged. Batches built only with terrain or siege construction, not every frame. Failed batch construction leaves original meshes and increments fallback counter. Instance resources disposed when scenery/siege is replaced. Existing 3D recovery panel shows actual renderer draw calls and structural potential savings, not measured delta; structural savings may differ from actual draw calls due to frustum/shadows. EXP-05 JSON adds opt01 flag; existing CSV fields unchanged.
Engine file differs from v0.6.07 only in version labels. No gameplay, save schema, summon, economy, or input changes. Nominal reduction per full bridge: 22 individual box meshes to 5 render objects (17 fewer potential draw submissions); per non-gate siege segment: 4 identical battlements to 1 (3 fewer). No measured FPS gain claimed. Existing frame rate caps remain.

QA: all 12 inline scripts passed node --check; 25/25 mocked Three.js/source assertions covering grouping, matrices, protected meshes, off-mode, fallback, disposal, parent wall scale, engine equality and integration. No real WebGL, actual iPad/PC, live GitHub Pages deployment, or full gameplay regression test performed in this environment. See checklist below.

Manual acceptance (same city, quality, time/weather, camera for both modes):
01 launch 0.6.08 and start 2D/3D; 02 bridge geometry/rails/planks unchanged; 03 siege wall and gate appearance unchanged, gate opens and damaged wall collapses normally; 04 switch RTS/TPS/FPV; 05 explore summon, land, mount, fly and dismount; 06 no main-save or resources changes from explore; 07 3D recovery panel shows OPT-01 on and fallback 0; 08 use &opt01=off, panel shows off and structural savings 0; 09 compare actual calls and triangles using same camera/quality, repeat EXP-05 capture if desired; 10 change city/rebuild 3D and verify no missing scenery or error.
If the actual calls do not improve in a controlled comparison or a visual regression occurs, record the map and mode and investigate before OPT-02. Next only after acceptance: v0.6.09 OPT-02 distant object rendering; then v0.6.10 OPT-03 PC/iPad comparison; v0.6.11 ART-01 Blender asset preparation.
