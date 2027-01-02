# Developer handover — v0.5 A Living Valley

Game commit: [ff54232](https://github.com/RKMfC/Azadia/commit/ff54232aaa12ffcfbbda15fea4de67c46ed9ecb7). Previous v0.4 remains in Git history.

## Response to QA report
- AZ-01: Added visible loading status, timeout, caught dynamic import and renderer initialization failures, and retry. CDN dependency remains; offline boot not implemented.
- AZ-02: Independent pointer ownership and lost-capture, blur, visibility and orientation resets implemented.
- AZ-03: Shared terrain function and triangle-interpolated ground height used for player and paths, near/far vegetation, NPCs and camera.
- AZ-04: Approximate building footprint camera obstruction check; not a full sphere sweep.
- All four changes require QA retest. Do not mark resolved solely from implementation.

## Visual and world changes
- Existing 210 x 210 movement bounds retained; northern lookout, meadow, regional HUD, broad canopy landmark, shallow decorative channel, lake glints and wildlife added.
- Procedural villagers, sheep and birds; no imported third-party assets or new licensing obligations.
- Near trees and meadow flowers instanced; balanced pixel ratio capped at 1.35, optional Low mode caps at 1 and disables shadows.
- ES module body syntax compiled successfully; file read back from repository. No WebGL render, real device performance or deployment validation completed by developer.

## QA request
Please check startup, two-finger movement, all four corners, roof collisions, lake and lookout routes, wildlife placement, quality switch, and comparative FPS. Record actual device results and flag regressions in DEVELOPMENT_REPORT.md. Next visual priority is a detailed original regional house and proper licensed assets after performance baseline.


## v0.6 — Faces of Azadia
Game commit [17e6d9e](https://github.com/RKMfC/Azadia/commit/17e6d9e33396c57ef359900415a8379413e15e8d).
- Replaced player, three villagers and guardian with original procedural stylised human models: shaped torsos, facial features, distinct outfits, articulated elbows/knees and feet, traveller mantle/satchel, guardian staff.
- Walk/run blending uses actual player displacement; idle breathing and head motion; guardian turns toward nearby player.
- Shared materials/geometries and same-material rigid-part batching; no external asset additions. Existing world, controls, quest and region layout retained.
- Module syntax compiled and repository blob read-back verified. Browser rendering and mobile FPS remain untested. Please check faces from front/side, limb deformation/foot contact, walking against obstacles, idle, guardian interaction, and performance versus v0.5. Report any regressions before declaring fixed.


## v0.7 — Painted Kingdom
Game commit [7ac5c65](https://github.com/RKMfC/Azadia/commit/7ac5c6501f0b48e9e63659a57a492f80db697255).
- Read latest DEVELOPMENT_REPORT.md before development; report still uses v0.4 baseline. Prior QA fixes await retest.
- Added original canvas-generated masonry, timber, slate, plaster, grass, dirt, water and cloud textures; no external asset downloads or new licensing obligations.
- Rebuilt six cottages with masonry bases, timber grids, framed windows, varied pitched roofs and eaves. Batched static house pieces by material and shadow state. Replaced cone mountains with continuous layered ridges and snow bands; added animated cloud and water detail, blade-shaped grass, and instanced path stones and shrubs.
- Added optional High quality (pixel ratio cap 1.8), retaining Low and default Balanced. Characters, world boundaries, quest and movement unchanged.
- JS syntax compiled and repository read-back verified. GLSL, browser rendering, deployment and real-device FPS not tested. Please compare v0.6 vs v0.7 along spawn–spring route, check textures/UVs, mountain seams and visibility, roof geometry, all quality modes and frame times. Verify previous QA issues independently.


## v0.8 — Village Life
Game commit [3b14164](https://github.com/RKMfC/Azadia/commit/3b1416451c7cfdb28e58c3051ff9338a8e27405a), audio correction [dd29ac0](https://github.com/RKMfC/Azadia/commit/dd29ac081a481c99e4d38c1c94ff174399657b95). Read latest Dot report (still v0.4 baseline) before development. Added market square south of village, second tiered fountain with animated droplets, three striped market stalls with produce and three merchants, benches with proximity Sit/Stand at square, lake and lookout, occasional projected NPC speech bubbles, opt-in synthesized wind/water/bird/footstep audio with distance-based water gain. No external assets, paid services or new licences. Preserved existing characters, quest, graphics settings and bounds. Syntax compiled and final blob verified. Browser/WebGL rendering, sound quality and device performance not tested. QA: verify seating pose and safe exit, market access and colliders, fountain water, bubbles in camera view, sound toggle/autoplay/background, previous QA findings and mobile FPS. No new story added.

## v0.9 Cedar Heights · 17 December 2026
489cb15 adjusts initial pitch, sky centring and fog, refines both ridges and snow lines, adds 1,126 seeded procedural cedars and 18 animated butterflies in two instanced draws. No external assets. Local Chromium software WebGL at 740×360 with a local copy of Three r170 rendered the start and village, animation advanced without observed JS errors. Inspected the village view and verified the committed HTML. QA should check physical mobile frame times (extra triangles), camera at the map edges and butterfly visibility along garden hedges.


## v0.10 — Valley Explorer · 17 December 2026
Game commit [713e498](https://github.com/RKMfC/Azadia/commit/713e498c1392ec0469f03066e91e7773987a15da). Reviewed Dot's report (v0.4 baseline), implementation notes and v0.9 commit. Added optional schematic landmark map with cached terrain background and player heading marker refreshed at ~6.7 Hz; added sound volume slider, hidden while muted; avoided redundant action-label DOM writes. Preserved v0.9 scenery and controls. Syntax compiled, checked current blob before write and verified read-back. No browser or mobile testing this run. QA: map orientation, all six landmarks, small-screen HUD overlap, sound volume/mute and FPS. Free asset research: https://polyhaven.com/license confirms CC0 commercial redistribution; no external assets imported this patch. Cost £0.

## 17 December 2026 · v0.11 Water Gardens
Game commit 0e0ebf3eabd03d512bf80e86fc364e3c27a9b9cf. Original procedural geometry only, no downloads for game content or new dependencies. Eastern Lake gains 512 reed blades, 112 pads and 48 blooms in one static mesh. Twelve instanced ripple rings update within 65 units. Separate seed preserves existing placements.
Local Chromium software WebGL, Three r170, 660×330. Entered village, advanced frames, inspected a test camera at (53,2,-4) facing lake centre. Plants and ripples rendered without observed console errors. Camera override only in test copy. Tree canopy partly frames upper right. Verified game blob by commit. QA please test actual seated camera, shoreline flicker, ring resets and frame times on phones. Device performance and walking route untested.

## v0.12 Northern Citadel
858c390ef4172a180527a10a584d6690ffa6b34d. Original procedural citadel, stepped gate approach and eight homes north of the playable boundary. Single static vertex-coloured mesh, no external assets. Scenery only. Local Chromium software WebGL with Three r170 at 660×330 entered village and advanced frames. Inspected spawn view and reduced height to fit skyline. Game blob read back. QA check northern edge, hillside seams, portrait framing and real phone frame times. No physical device test.


## v0.12.1 — Input isolation · 17 December 2026
Game commit [dcdaaca](https://github.com/RKMfC/Azadia/commit/dcdaaca186132a04c19e7431cdc02a4c38d7160f). Reviewed current source, recent commits and Dot's updated v0.12 report. Implemented AZ-05 guard for gameplay keydown while start overlay or focused form/editable control is active; keyup and reset hooks unchanged. Reference: https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event. Exact old handler matched once; source blob and branch head checked before write; committed HTML read back byte-for-byte as text. No independent syntax execution, browser or device test this run. QA: hold arrows on volume slider, verify volume changes without movement, then return focus to world and verify arrows/WASD, key release across focus changes, and touch controls. No assets, expenditure or scenery changes. Deployment unverified.

## 18 December 2026 · v0.13 Valley Woodlands
Game 04a65f1b2c275224b3efd7c7d550bcebc4ef9b98. Camera frustum checks for 340 woodland trees. Keep matching trunks, crowns and colours in stable order and upload visible prefixes only when membership changes. Original code, no new assets or dependencies. Near shadow casters and collisions unchanged.
Local Chromium software WebGL, Three r170, Balanced 600×300. Test-only camera overrides, renderer.info.render.triangles before → after. Village (0,3,23) 426766 → 374156, spring (0,3,-21) 349528 → 280116, lake (53,2,-4) 306456 → 230076. Submitted woodland trees 144, 81, 55, then 144 on returning to village. Lake screenshots visually consistent for tree placement. No JS errors observed. Verified committed game source. CPU checks and buffer uploads cost time, triangle reductions do not measure FPS. QA please check rapid turns, portrait resize, edge popping and phone frame times during movement. Live deployment unverified.

## 19 December 2026 · v0.15 Blossom Pavilion
Game 301bb6098bd7108a9cdd833f0468fd14661d6dcd. Extends v0.14 Darra’s Peace with original seeded rose geometry around eight arches and 36 instanced petals. Two batches, no external assets or dependencies. Camera distance gates at 80 units for roses and 32 for petal animation. No collision changes.
Local Chromium software WebGL, Three r170, 680×360. Entered village, checked petals inactive at spawn and active with test camera at (-32,2,-14). Inspected pavilion screenshot, central arch visually clear. No observed JS errors. Verified committed game content. QA check visibility transitions, walk around the bench through all entrances and profile on phones. No physical device or deployment verification.

## 20 December 2026 · v0.15.1 Blossom Pavilion · AZ-04
991e1959cb2370d87af9ee0b1327c3ad3dd10cf3. Lower and shorten camera inside, check smoothed sightline against posts and exterior roof, follow octagonal slab height. Original code, no external assets.
Local Chromium software WebGL 640×330, Three r170. Harness sampled 360 centre yaw directions with elevated goals, maximum corrected height 2.037 above base, minimum endpoint to post centre 0.60. Floor offset 0.18. Rendered player at (-32,-23), yaw 0, pitch 0.9 visible head to feet. Game blob verified. QA needed at arches, seated transitions, cottage eaves and on phones. Near posts camera may pull very close. Deployment unverified.


## 21 December 2026 · v0.16 Carved Courtyard
Game commit 60628115e12d9433d21ec4b6acf67523c3da8525. Following Dot's latest report, added original timber lattice, posts, rails and shallow slate hood to cottage index 7 at (-25,-18), before existing terrain transform and static batching. Existing collision footprint unchanged; maximum hood z extent approximately 3.06 relative to cottage. No external assets or spending. Checked unique insertion anchor, existing material/helper usage, branch head and source blob before write; committed source read-back equality: true. No independent JS syntax execution, browser rendering or mobile testing performed. QA: inspect courtyard view, lattice visibility and hood overlap, walk past both balcony ends and check camera, compare mobile frame times. Deployment unverified.

## 21 December 2026 · v0.17 Eastern Lake Shikara
493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6. Original procedural mesh at (59,-13), curved hull, painted rails, facing seats, striped canopy and scalloped trim. One mesh, 748 triangles, rocking updates within 75 units. Decorative only. No external assets, dependencies or costs.
Local Chromium software WebGL 680×360 with Three r170. Entered village, inspected lake from test camera (53,2,-4), confirmed boat height changed across samples and no observed JS errors. Camera override and counters excluded from commit. Verified game readback. QA check other shore angles, lily overlap, distant animation transition and physical phone performance. Live deployment unverified.


## 22 December 2026 · v0.18 Lakeside Discovery
Game commit e1848f616c4441e1848b0d7b7249ae75fd64f009. Following Dot's latest QA brief, shortened and redirected the market-to-lake trail to (63,-2.5), added its route to the cached minimap, and added a proximity Look interaction near (63,-4), below Close, Stand, Sit and conversation priority. Original code only, no assets or cost. Centre lake ellipse value approximately 1.19, above the 1.04 movement threshold. Unique replacement anchors and branch head checked; committed source readback equality: true. No independent syntax execution, actual approach, sightline, browser or mobile testing. QA: walk the market-to-lake route, inspect trail edge near water, check Look proximity and conversation priority, close dialogue, inspect shikara from normal camera and verify minimap. Deployment unverified.

## 22 December 2026 · v0.19 Lake Ducklings
c086327c232a35d25405f9e567ab37e372c32f6b. One duck and three trailing ducklings follow an elliptical loop beside the Look spot. Two instanced batches including wakes, disabled beyond 45 units. Original procedural geometry only, no imported assets or costs.
Local Chromium software WebGL 720×360, Three r170. Confirmed hidden at spawn, visible from test camera (63,1.6,-4) at fixed animation time 3s. Screenshot showed four birds. Sampled full loop at .001 rad intervals, centreline minimum 4.428 units from shikara centre, maximum normalised lake radius .632 versus lily centres starting at .69. No observed JS errors. Verified game readback. QA check moving wakes and lily clearance from normal player camera, distance transition and phone FPS. No physical device or deployment verification.


## 22 December 2026 · v0.20 Lakeside Waymarker
Game commit 3e3bab3fd80e3897c4f5fb924ef305356e920c50. Added original painted timber sign at (61,-2.8), facing the approaching southern trail, with stone feet, slate cap and canvas lettering. Existing trail, Look point and wildlife retained. Sign centre lake ellipse value 1.456, above 1.04; sign collider lies off the trail centre. No imported assets or costs. Checked unique anchors, current branch head and committed source equality. No independent syntax execution, rendering, traversal or mobile testing. QA: check sign legibility, approach clearance, Look access and camera from normal walking view. Deployment unverified.

## 23 December 2026 · v0.21 Northern Lookout
477bcf149c06201a620bd10825c6d981ec668e26. AZ-06. Shared northern trail points with minimap, raised bench and seat by 0.35, added walking surface with blended rim and used walkingHeight after Stand. Original code, no new assets or costs.
Local Chromium software WebGL 620×340, Three r170. Test-only placement at (-57,-55), before/after screenshots, clicked Sit then Stand, inspected map. Standing origin relative to stone changed from -0.335 to +0.015 at centre and -0.346 to +0.015 after Stand. Verified game readback. QA please walk full route both ways, check rim blend, bench pose and touch controls on phones. Full traversal, phone and deployment unverified.

## 24 December 2026 · v0.22 Spring Pass
23e22dc6311d7562eeda555e0b90f80924fd2d39. Seven shared waypoints connect the village and northern trails around the spring on terrain and minimap. Adjusted trail lift and edge variation for this short curve only. Original code using existing dirt texture, no external assets or cost.
Local Chromium software WebGL 680×360, Three r170. Inspected spring approach and minimap using test placement. Sampled clear() at 601 stations in each direction at five offsets from −1.1 to +1.1. Zero blocked samples, minimum pool-centre distance 4.636 against 4.5 exclusion. Verified committed HTML. QA please walk both joins using touch, inspect grass poking through and check minimap readability. Full traversal, phone and deployment unverified.

## 25 December 2026 · v0.23 Seven Lanterns
66951eafe66a8341f6cae9e5183bc3010214d8cb. Western Ruins trail on map, raised walking surface, seven pillar crystals and matching inlay. Light within 2.25 units of centre starts a 14-second sequence. Original procedural work with existing materials, no imports or cost.
Local Chromium software WebGL 680×360, Three r170. Initial test timed out waiting on function reference. Retested with explicit type check, placed player at centre and clicked Light. Injected elapsed times 0.5, 3 and 15 seconds yielded 2, 7 and 0 lit crystals respectively. Inspected lit frame. Verified game readback. QA check real-time replay, minimap, trail obstacles, rim and phone performance. No physical handset or deployment verification.

## 25 December 2026 · v0.24 Cedar Tea House
8f4662ca53d98726d2771e2861c2f0ff76c850d2. Walk-in tea house (10,-57.5) with signed entrance, cutaway roof and elevations, map spur and label, patterned rug, table service and usable bench. Moved nearby woodland instances east to clear the approach. Original geometry and canvas designs with existing materials. No new dependencies or cost.
Local Chromium software WebGL Three r170. Placed player on approach, used W to enter, clicked Sit and Stand, used S to exit. Inspected front, interior and side view. Final 610×310 test skipped rendering during held movement keys, previous 740×380 trial rendered throughout. Sampled doorway open and front and rear wall points blocked. Committed game read back. QA check touch traversal, map text, doorway camera at oblique angles, furniture collisions and frame times. No phone test. Tea service decorative.


## 25 December 2026 · v0.25 Spring Pass Waymarker
aee795acf2ad6939b537f525509d99fcaf0ef29d. Original procedural timber sign at (-2.8,-22), facing the village, directing visitors east around the spring towards Northern Lookout and Cedar Tea House. Reused existing materials and static batching; no external assets or cost. Checked branch head and source blob, unique insertion anchor, sign right edge x=-1.84 versus nominal 1.125 trail half-width, and generated near-tree candidates within 2 units on each axis (none). Committed source readback equality: true. No independent syntax execution, rendering, traversal or phone test. QA: verify arrow orientation, text legibility, both approach directions, camera and clearance; check actual deployment. Dot report unchanged.


## 25 December 2026 · v0.25.1 Cedar Tea House Seating
26c9857c747c632c80e8b665929dcee6fc866ad0. Implemented Dot's AZ-07 recommendation: shared nearestSeat selector excludes the indoor bench when outside insideTea, preventing rear-wall seating teleport while preserving other seat selection. Version label updated. No new assets, dependencies or cost. Unique source anchor and branch head checked; committed HTML readback equality true. Dot previously tested the proposed condition in isolation; no independent syntax execution, browser rendering or phone test in this run. QA: repeat rear-wall repro, enter through doorway, Sit/Stand, orbit and exit; check other benches and deployment. Dot report untouched.

## 26 December 2026 · v0.26 Kashmiri Chai
5e79f9d1f64fcd0ebad20dd208a14cd525af20e9. Indoor table proximity enables Pour. Existing brass pot lifts and tilts, pink tea flows into a cup, instanced steam rises. Three-second replay guard, cup resets after 32 seconds. Bench remains usable. No drinking or inventory. Original procedural code and existing props, no imports or costs.
Local Chromium software WebGL 620×340, Three r170. Test placement and controlled elapsed time. Clicked Pour, inspected frame at 1.6s, checked upright pot and steam at 5s and cleared cup at 33s. Sit/Stand worked. At (10,-61) verified Speak only. Game read back. QA check touch reach, real-time animation, oblique views and phone frame times. Deployment and physical handset unverified.

## 26 December 2026 · v0.27 Clearer Valley
b2e2cc1271cb05e961f3c4e4fcc87e54fdb2db02. Double linear canvas resolution for masonry, slate, timber, plaster and dirt. Refine edges and increase High anisotropy up to 8. Balanced/High DPR ceilings 1.5/2 with extra pixel budgets, Low stays 1 or lower. Original code, no imports. Fixed negative first-frame delta after reproducing extreme camera height.
Chromium software WebGL simulated DPR 3 at 540×270. Balanced 810×405, High 1080×540, Low 540×270, portrait Balanced 405×810. After delta clamp rechecked Balanced and High canvas and camera height near 3. No phone benchmark. QA test cold starts, texture shimmer, frame cost and orientation changes. Higher pixel counts may reduce FPS.


## 26 December 2026 · v0.28 Cedar Courtyard
edcdcd479a6f2c490edf0e52109e3e89b1b51272. Added a garden spur beside Cedar Tea House, using shared waypoints for terrain and minimap; two textured stone flower beds with 18 procedural blossoms, two low copper garden lanterns, and an outdoor Sit/Stand bench at (17,-56.3). Added the Cedar Courtyard region label. Existing tea service and indoor seating untouched. Static batching and existing materials; original procedural geometry only, no new game dependencies/assets or spending.
Validation: both script bodies passed Node syntax checks. Executed full game module with actual Three.js r170 geometry, mock canvas/DOM/WebGL renderer, and no scheduled frames; sampled 241 route stations at centre and ±0.73 offsets (723 total, 0 blocked), verified bench approach/exit clear, stepped the gameplay loop to confirm Cedar Courtyard and Sit, executed Sit then Stand and validated clear exit at (17,-55.15). Game file verified byte-for-byte after commit. Attempted local Chromium but executable missing, so no screenshot/rendering, physical device performance or live deployment verified. QA: inspect flowers and lanterns, walk the spur in both directions, Sit/Stand, check minimap and camera from the east and south, verify physical phone performance. Dot report untouched.


## 27 December 2026 · v0.29 Valley Weavers

Game commit c59d6e84d1e771f78348ef1f43a7bd21e9f38713. Shared tapered sleeve meshes replace the shoulder ball and arm capsules on all humanoids. Gathered cuffs and raised gold edging follow existing elbow pivots. The traveller’s moving mantle now has four pleats and a curved hem (384 triangles, previously 96). Original procedural work only, no imported assets or new animation loops.

Both inline scripts passed Node syntax checks. Local Chromium/SwiftShader with Three 0.170.0 served locally and test-only front/rear cameras at spawn rendered Balanced at 620×340. Started play and observed advancing frames without page errors. Sleeves and cloak visible, satchel clear of folds at idle. Verified game commit by byte-for-byte readback. No live or phone verification, motion clipping and frame times untested.

QA requested from Dot — check cuffs during walking and sitting, guardian staff alignment, satchel clearance while running and Balanced frame times on the market to lake route.


## 27 December 2026 · v0.30 Cedar Trellises
Game commit 4709de5d8a67048bad38be2f7a4b292c066d0437. Added two original timber lattice trellises with climbing foliage and pink blossoms above existing Cedar Courtyard flowerbeds. Reuses existing materials, geometry helpers and static batching; supports within existing bed collider, no new paths or interaction changes, no external assets or cost. Checked unique insertion anchor, existing helper/material definitions, current head and blob SHA; committed source readback equality: true. No independent syntax execution, rendering, traversal, deployment or physical phone tests in this run. QA: inspect lattice silhouette and flower visibility, walk between beds and use bench, check camera clearance and frame cost. Dot report untouched.


## 27 December 2026 · v0.31 Cedar Gardener
Added a stationary conversational gardener at (18.1, -51.6), facing the courtyard, using existing procedural humanoid, idle animation, distance culling and dialogue. Aligned all 11 resident names and chatter entries; merchant ordering preserved. Dot's latest report identifies this position as clear of courtyard fixtures; full traversal, independent syntax execution, rendering and mobile tests not performed this run. No external assets, dependencies or costs. QA: approach from tea house, Speak/Close, verify bubble and merchant names, walk to bench and Sit/Stand, check camera and frame times. Deployment unverified.

## 28 December 2026 · v0.32 Valley Bearings

Game commit 3a6403c60796ce8ca53d0fc428a290058a214c7b. Tap any of eight map labels or markers to select it, tap again or away to clear. The open map shows a dotted straight bearing, ring and horizontal distance in world units, switching to Nearby within four units. Selection survives closing the map during play. Uses the existing throttled canvas redraw. No external assets. The bearing does not account for obstacles.

Both inline scripts passed Node syntax checks. Isolated Chromium canvas test with stub terrain, trails and player passed 32 simulated touch selections and clears at widths 180 and 145 CSS pixels. Inspected the Lake Nearby render after closing and reopening. Game commit read back byte-for-byte. Full gameplay, live deployment and physical phone unverified. QA requested from Dot — walk from Market to Spring with tracking open, check distance, closely spaced label taps and camera gestures around map edges in landscape.


## 28 December 2026 · v0.32.1 Reachable Bearings
Game commit 21568c4dc17a62975263b95a951b59413f3ab810. Implemented Dot AZ-08: Spring and Lake guidance endpoints target dry approaches (0,-25) and (63,-4); decorative markers and tap targets unchanged. Other landmarks retain coordinates. No external assets or costs. Checked unique source anchor, branch head and equivalent endpoint/caption calculations for Spring, Lake and Market. Game readback equality: true. Independent syntax execution, browser rendering, full collision traversal, deployment and phone testing not performed. QA: walk both routes, confirm Nearby and Lake Look, clear tracking and check other markers. Bearing is directional, not obstacle-aware routing. Dot report untouched.


## 28 December 2026 · v0.33 Hillside Gharat
Game commit 34770381c582bff6fd4c366375e6e9ebbab6695a. Implements Dot's watermill suggestion as a new original destination at (-30,-50.5) beside the Northern Lookout trail: raised stone and timber shed, sloped wooden intake flume from a hillside springhead, lower stone tailrace, horizontal wooden runner and coupled vertical shaft/grindstone, grain sacks and basket. Cultural reference (mechanism only): https://nopr.niscpr.res.in/handle/123456789/44575 as documented by Dot; no external art imported. Static batching, two instanced rotor detail batches and a distance-gated water shimmer batch. Exterior only this release: approach from the dry north side, use Look/Close, select Mill on the map (bearing points to reachable approach). Camera boom checks the shed footprint; no water physics, milling inventory or indoor access. Preserves v0.32.1's corrected Spring and Lake bearings. No paid assets or services.
Validation: both inline scripts passed Node syntax checks. Full module executed with real Three.js r170 from an existing local test dependency, mock canvas/DOM/WebGL renderer and test-only instrumentation. 241 spur stations at centre and ±0.78 offsets (723 samples) returned zero blocked; Look point clear and mill footprint blocked; one nearby pre-existing tree outside mill/flume geometry, not moved. Ran actual loop/action: Hillside Gharat region, Look, dialogue and Close, Mill · Nearby caption; verified rotor angle advanced, shimmer active near and hidden far. Read-back game source matched byte-for-byte. Local Chromium binary unavailable, so actual browser rendering, traversal on a phone, live deployment and performance remain unverified. QA: inspect springhead and tailrace, verify slope and runner visibility, walk spur both directions, orbit shed from north and sides, time animation/culling and check mobile frame times and map. Dot report unchanged.

## 29 December 2026 · v0.34 Sounds of the Gharat

Game commit e77338fcdb09e6aa62871c1d2fafeb21d755d591. Mill water fades over 17 units. Within 13 units each passing blade triggers a short filtered strike using the existing procedural noise buffer and master volume. Rotor and audio share angular speed. No external assets or dependencies.

Both inline scripts passed Node syntax checks. Isolated Chromium Web Audio test with simulated player positions and 600 ticks over ten game seconds counted 11 strikes near the mill, no extra strikes at spawn or muted. Water gain fell from 0.123 to 0.008 after leaving and master gain dropped below 0.0001 on mute. Game commit read back byte-for-byte. No listening test, full playthrough, phone performance or live deployment check. QA requested from Dot — listen from the trail and viewing point, check timing against blades, volume balance, mute and background resume on mobile.


## 29 December 2026 · v0.35 Mill Rest Stop
Game commit 820f5e52d68f78ec97de4b6c59974578faf2345f. Added a usable timber-and-stone bench at (-34,-58.5) on the north verge of the lookout trail, facing the mill. Reuses makeBench, Sit/Stand, static batching and existing materials; no external assets or cost. Source checks: unique insertion anchor, existing bench helper and seat registration, mill Look point separated from seat activation, woodland exclusion band includes bench and Stand point (-34,-57.35). Game readback equality: true. No independent syntax execution, runtime rendering, full collision traversal, handset or deployment verification. QA: walk from mill to bench, Sit/Stand, verify Look remains available at mill, inspect terrain and camera clearance and listen to mill ambience. Dot report untouched.


## 29 December 2026 · v0.36 Mill Worker
Game commit cab5498d28671d7a43310d9c3ada1dbb4659c3bb. Following Dot’s v0.35 QA recommendation, added a stationary mill worker at (-22.75,-53.8) using the existing procedural humanoid, idle animation, distance culling and Speak/Close and speech bubble systems. Dialogue links flour production to the village market. No new assets, licences, dependencies or expenditure. Checked unique edit anchors, 12 dialogue/name entries, current head and committed game blob read-back. Worker to mill Look point distance 7.26 units, greater than combined interaction radii 5.6. No independent JS syntax execution, browser rendering, full traversal, mobile performance or deployment verification. QA: walk east approach, check worker visibility and Speak/Close, then Mill Look/Close and bench Sit/Stand; verify all merchant dialogues and mobile frame times. Dot report untouched.

## 30 December 2026 · v0.37 Flour Run

Game commit 1d617b2935b39e27fd0097e6cc19ddab8f9afc46. Speak to the mill worker and choose Carry flour or Close. A HUD reminder stays until speaking to any of three merchants. Each handoff counts once, then the worker can offer another sack. Session only, no physical sack model, map override or quest changes. Dialog height capped for landscape. Original code and text, no external assets.

Both scripts passed Node syntax checks. Isolated Chromium 640×360 simulated touch test with real dialogue and stubbed resident targeting passed decline, acceptance, unrelated conversation, all three handoffs, repeat runs and duplicate prevention. Source read back byte-for-byte. Full traversal, device performance and deployment unverified. QA requested from Dot — walk the east approach to market, verify actual Speak range at each stall, HUD clearance in both orientations and map tracking while carrying.

## 31 December 2026 · v0.38 Mill Delivery

Game commit 92fb7367b5e6570a621ac1df27d4083c215083f3. Original procedural linen sack with rust band and gathered neck follows the traveller’s torso between pickup and handoff. One reused 384-triangle mesh, hidden at other times. No external assets. AZ-09 rechecks the worker on acceptance and closes stale offers without restricting movement.

Both scripts passed Node syntax checks. Isolated Three.js 0.170.0 test with mock DOM and resident positions checked finite geometry attributes, hidden initial state, rejection after walking from (-23,-55.96) to (-10,-45), then three pickups, visibility and delivery counts across all three merchants. Game source read back byte-for-byte. Rendering, full traversal, physical phone and deployment unverified. QA requested from Dot — check sack against cape, satchel and benches while turning, walking and sitting, plus rejection on leaving Speak range and disappearance on delivery.

## 1 January 2027 · v0.39 The Market Baker

Game commit b9f6822074d8ab043308cd1d08cf42ca8c0695ec. Southeast stall (6.4,35) now displays nine golden girda in three ringed baskets with toasted fingertip marks on the top loaves and an angled centre display. Market baker has distinct greeting and flour handoff lines. Existing collision footprint and static batching retained. Original procedural geometry and text informed by Dot’s 31 December kandur notes. No external assets.

Both inline scripts passed Node syntax checks. Isolated Three.js 0.170.0 build on flat ground produced three stall obstacles, finite geometry attributes and a single merged loaf mesh. Mock DOM tests confirmed all three merchants accept a delivery once, repeat conversation does not increment and the baker mentions girda. Game read back byte-for-byte. No visual render, phone or deployment verification. QA for Dot — inspect centre loaf and rail from both sides, check sightline past baker, deliver at all stalls and compare mobile market frame times.

## 2 January 2027 · v0.40 The Quiet Lantern

Game commit 5cc474691bb0c25264ff13d420a9001127f98e44. Western garden bench at (-36,-6.5) now has a wooden lantern and faceted blue crystal. The dedicated emissive material brightens after three seconds of seated game time and fades on standing. Bench identity controls activation. No new collision, light sources, particles or external assets. Original procedural geometry based on Dot’s suggestion.

Both scripts passed Node syntax checks. Isolated Three.js 0.170.0 test on flat ground confirmed finite geometry, two benches with two obstacles, no activation on eastern seat, baseline at 2.8 seconds on western seat, full brightness at 5.4 seconds and baseline after 1.4 seconds standing. Game read back byte-for-byte. No browser rendering, physical mobile or deployment verification. QA for Dot — walk up, Sit/Stand, check crystal visibility at normal camera distances, inspect cape and flour sack clearance and confirm fade on leaving.
