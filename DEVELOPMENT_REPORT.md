# Azadia Development Report

## Latest review · 2 January 2027 · v0.40 “The Quiet Lantern”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `5cc4746`](https://github.com/RKMfC/Azadia/blob/5cc474691bb0c25264ff13d420a9001127f98e44/index.html) byte-for-byte (blob `df0da03`, SHA-256 `a4fc2a3c6d0c5b5554b25457f8f7abdebe7dfaca2a750e2da81e969aa33e2a02`); both scripts passed Node syntax checks. The quiet lantern is already live. The Creative Director liked the small addition; this is not evidence of a completed handset playthrough.

### Priority 1 · Quiet Lantern state and timing

Running the exact [bench and lantern controller](https://github.com/RKMfC/Azadia/blob/5cc474691bb0c25264ff13d420a9001127f98e44/index.html#L784-L806) and [Sit/Stand handler](https://github.com/RKMfC/Azadia/blob/5cc474691bb0c25264ff13d420a9001127f98e44/index.html#L1331-L1333) with isolated geometry and mock flat terrain verified that the west bench (−36, −6.5) activates only when seated; Stand returns to z −5.35 and fades the crystal to its baseline emissive intensity .12. The east bench (−28, −6.5) is inert. No additional collision rectangle, light or particle emitter; the crystal's dedicated material stays separate under static batching.

The [game loop](https://github.com/RKMfC/Azadia/blob/5cc474691bb0c25264ff13d420a9001127f98e44/index.html#L1410) caps delta at 40 ms. Fixed-rate simulation with the exact controller produced:

| Simulated frame rate | First intensity change | Near full intensity |
| --- | ---: | ---: |
| 60 fps | 3.02 s | 4.82 s |
| 20 fps | 3.75 s | 6.00 s |
| 15 fps | 5.00 s | 8.00 s |

These are simulations, not measured device frame rates. On a slow handset, allow 6–8 seconds before interpreting the absence of a change as a defect. If timing materially affects the experience on a real phone, use a **lantern-only elapsed active-time clock**, excluding hidden-tab time, rather than changing the movement timestep. Keep the current subtle effect unless a problem is reproduced.

### Priority 2 · Crystal visibility from normal camera angles

Used the exact Three r170 bench, lantern, traveller, seated pose and sack builders, with flat terrain and simplified settled camera (65° FOV, 6.5 cos(pitch) boom, normal target height; no surrounding scenery or house/pavilion camera constraints). At 412×915 CSS pixels and pitch .19, the crystal projects to about 25–42 px wide and 45–58 px high across eight yaw samples. Ray tests from the camera through eight crystal face centroids returned:

- yaw 0° (front) and 270° (west side): all 8 first hit the crystal, with and without the carried sack.
- yaw 45°: 6/8; yaw 225°: 2/8; 90°, 135°, 180°: none. This indicates likely partial or full obstruction by bench/character/frame at those angles in the isolated scene, not a rendered screenshot or proof that every crystal pixel is hidden.
- At high pitch .9, sampled centroid visibility was more limited. There was no change in sampled ray hits with the sack enabled.

**Handset acceptance:** approach the west bench, Sit, hold normal front/side orbit for at least 6–8 seconds, observe blue brightening, Stand and wait for fade; repeat at east bench and while carrying flour. Try a slow orbit to see whether the wood frame, traveller, cape or bench masks the effect. Keep free orbit; do not force a camera angle or increase global lighting. If the lantern is too easy to miss even from the useful approaches, compare a small height/placement change within the existing bench footprint. Validate visual attachment, seated/standing clearance and actual draw calls before adopting it.

### Priority 3 · Finish one route before growing more systems

The mill–baker route and the Quiet Lantern now give the valley both purposeful and unhurried activities. Preserve these small additions and run a representative phone walk: enter the village, take flour at the mill, deliver to the baker, then rest at the Darra's Peace west bench. Check two-finger movement/look, map tracking, close dialogs and sack/mantle contact along the route.

Record three warmed Balanced runs on the same handset and orientation, with median/p95 frame time and renderer draw calls if available. Compare to the same route in the previous build before adding more animated residents or effects. If the game feels smooth, keep the next world addition similarly small and regional rather than introducing another inventory or quest system. Existing AZ-04/AZ-06 and handset acceptance remain open. No game files changed by QA.

## Review · 1 January 2027 · v0.39 “The Market Baker”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `b9f6822`](https://github.com/RKMfC/Azadia/blob/b9f6822074d8ab043308cd1d08cf42ca8c0695ec/index.html) byte-for-byte (blob `e06b237`, SHA-256 `22fc093053db39d48e2b2b9cd5ddc37971b325e01012a180acacda20c33fd719`); both scripts passed Node syntax checks. The market baker is committed **and live**, so do not repeat that patch. The following are isolated source and geometry tests, not a handset playthrough.

### Priority 1 · Baker acceptance and delivery regression

The third market stall now has a distinct baker at (6.4, 33.35), retaining the previous stall footprint (6.4, 35). Running the exact [dialogue code](https://github.com/RKMfC/Azadia/blob/b9f6822074d8ab043308cd1d08cf42ca8c0695ec/index.html#L1307-L1362) with mock DOM and positions verified 12 aligned residents/names/chatter entries, Market baker greeting without flour and a separate girda thank-you with flour. All three deliveries clear the mesh, HUD and carry state exactly once; reopening dialogue or repeated Carry clicks cannot double-count. AZ-09 remains source-fixed (stale offer rejected at 15.49 units). Guardian, Mill Look and the selected bearing remain unaffected.

**Handset route:** approach the market baker from the fountain side at roughly (3.9, 32.8), 2.56 units from the baker and outside sampled stall/fountain rectangles; Speak/Close, then repeat after picking up flour. This off-axis point may make the bread display more visible than approaching directly behind the baker. It is not a played route or proven occlusion issue. Try front/side, close and ordinary walk-distance views, in both orientations. Check that the tilted centre loaf reads as bread, flour sack does not conspicuously intersect the mantle (previous geometry finding), and both sack/HUD clear on delivery.

### Priority 2 · Geometry budget and regional detail

The exact [breadCounter and marketStall builders](https://github.com/RKMfC/Azadia/blob/b9f6822074d8ab043308cd1d08cf42ca8c0695ec/index.html#L581-L620) with r170 and shipped static batching, isolated at flat ground with the material cache, return:

| Third stall | Triangles | Batched meshes |
| --- | ---: | ---: |
| Produce variant | 3,404 | 9 |
| Baker variant | 4,844 | 8 |

The baked goods add 1,440 triangles, with one fewer batched mesh in this test, no new texture or external asset, and unchanged collision rectangle (6.4,35,1.72,1.28). These are builder counts, not measured renderer frame time or draw calls. Nine loaves across three baskets and surface markings give the market a distinct local trade; see the earlier [Sahapedia field reference](https://www.sahapedia.org/kandurs-srinagar-breadmaking-kashmir-valley) for cultural context, not redistribution rights. Keep the new geometry unless device testing finds it unreadable or unnecessarily costly; then test fewer segments on the smaller loaves and marks before changing the prominent centre loaf.

### Priority 3 · Optional quiet landscape detail: a blue lantern by a seat

Balance the new deliveries with a small reason to slow down. Try an original blue crystal lantern at the far end of one existing Darra’s Peace bench (e.g. bench at −36, −6.5, within its existing footprint). Keep the seated centre and standing approach clear; a small wooden mount, crystal and emissive material are sufficient. Use the existing `seated` state: gradually increase only its emissive intensity after a few seconds in that specific seat, fade back on Stand. No dynamic light, particles, new quest, story text or extra downloads. Use a separate material for the crystal so changing it cannot affect other props. Acceptance: the blue detail reads at normal orbit, no interference with Sit/Stand, no other seat activates it, no stale glow or conspicuous clipping. Keep the first prototype small; do not treat it as a canonical story event.

Physical-device touch, AZ-04/AZ-06, sack contact acceptance, and three same-handset Balanced benchmarks remain open. QA modified no game files.

## Review · 31 December 2026 · v0.38 “Mill Delivery”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `92fb736`](https://github.com/RKMfC/Azadia/blob/92fb7367b5e6570a621ac1df27d4083c215083f3/index.html) byte-for-byte (blob `7f894d9`, SHA-256 `4dcf9b8c341a97a043ec93203c3cde0d06498921785a3f7af71067be5e3472c9`); both scripts passed Node syntax checks. Both yesterday's stale-offer guard and visible sack have already shipped. Do not implement them again. The following checks are independent source/geometry tests, not a phone playthrough.

### Priority 1 · AZ-09 source-fixed; delivery state and presentation

Running the shipped [selectors and dialogue logic](https://github.com/RKMfC/Azadia/blob/92fb7367b5e6570a621ac1df27d4083c215083f3/index.html#L1277-L1332) with mock DOM, actor positions and sack visibility:
- Close without taking the offer leaves state and mesh empty; accepting after moving to (−10, −45), 15.49 units from the mill worker, closes the panel without granting flour, setting HUD or showing sack. AZ-09 source-verified.
- Three normal pickup/delivery cycles (one per stall at the existing approach points) incremented the counter once each, hid the sack and cleared the HUD. Extra clicks and reopened dialogue did not double count. Mill Look and unrelated residents did not consume the sack; the map bearing was unchanged and Guardian completion still worked.
- **Phone acceptance:** start with v0.38; Speak/Close for a no-carry case, then Speak/Carry. Walk, run, turn and sit/stand while carrying; check front, side and rear views. Deliver to a different stall and confirm both mesh and HUD disappear. Test out-of-range acceptance if the controls allow walking while the offer remains open.

### Priority 2 · Check sack and mantle contact before expanding the rig

Running the exact [sack builder](https://github.com/RKMfC/Azadia/blob/92fb7367b5e6570a621ac1df27d4083c215083f3/index.html#L1284-L1303) with Three r170 gives one mesh, 221 vertices, 384 indexed triangles (352 nondegenerate), one vertex-coloured material and no texture download. It stays invisible when not carrying; keep this inexpensive approach.

There is a source-level geometry concern: the sack sits at torso-local (−.145, .04, −.415) while the [mantle](https://github.com/RKMfC/Azadia/blob/92fb7367b5e6570a621ac1df27d4083c215083f3/index.html#L1138-L1152) swings through 0–.21 radians depending on movement. Ray parity tests with the exact two geometries found 21 of 225 mantle vertices inside the sack at angle 0, 27 at .09 and 29 at .21 (32, 50 and 66 triangle centroids respectively). Some overlap may be hidden and consistent with cloth tucked under a sack; this is not a verified visible defect. Check for cloth protruding through the striped surface, especially at a run, and interference with satchel/arms. If visibly distracting, trial a small outward offset plus reduced mantle swing during carrying; moving the sack alone too far back may look detached. For comparison, z = −.52 and mantle angle .045 had no sampled vertices/centroids inside; z = −.60 cleared sampled angles but likely detaches it from the character. Do not adopt either blindly. Acceptance: inspect a rotating traveller in normal third-person view, preserve a believable attachment and walking/running/sitting, no added textures or rig. Profile actual frame time before enlarging inventory.

### Priority 3 · Next small regional world detail: a bread stall

[First-hand cultural documentation by Mayank Soni](https://www.sahapedia.org/kandurs-srinagar-breadmaking-kashmir-valley) describes Kashmiri bakers (kandurs), clay ovens, and round golden girda with fingertip impressions; [Taha Mughal's heritage research](https://www.sahapedia.org/baking-baraka) describes wicker bread baskets, modest wood counters, and the bakery as a neighbourhood meeting place. These are references for an original design, not asset/image redistribution licenses.

Make the mill-to-market errand more tangible by differentiating one existing stall (e.g. index 2 at 6.4, 35). In the [marketStall builder](https://github.com/RKMfC/Azadia/blob/92fb7367b5e6570a621ac1df27d4083c215083f3/index.html#L581-L590), replace a single produce basket's small spheres with a few slightly uneven flattened golden bread forms with a handful of shallow dimples. Keep all parts inside the current counter and batch existing materials; use procedural geometry, no new textures/downloads. One distinctive display and a short baker line suffice for the first version. Do not restrict flour delivery to this merchant or add a new quest/oven interior yet. If the visual reads well from the normal market approach, a modest kandur-inspired shop could become a later explorable destination. Test all three deliveries, market circulation, camera and draw calls unchanged except the intended small mesh cost.

Physical-phone launch, simultaneous touch movement/look, AZ-04/AZ-06 camera and terrain acceptance and same-device Balanced frame-time comparison remain open. No game files changed by QA.

## Review · 30 December 2026 · v0.37 “Flour Run”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `e151d3f`](https://github.com/RKMfC/Azadia/blob/e151d3f07f33dd0e4a2e94b979a9ff262ff647ab/index.html) byte-for-byte (blob `d6d4ce83`, SHA-256 `6fb5429f84be846beda3a473db5f48d2937c52db32af531678a45996658a9463`); both scripts passed Node syntax checks. Reviewed v0.36–v0.37. The mill worker recommendation shipped, followed by a small repeatable flour delivery linking two existing destinations. This is a good fit for peaceful exploration; no new external assets were required.

### Priority 1 · Flour Run interaction acceptance

Running the exact [dialogue selectors and handlers](https://github.com/RKMfC/Azadia/blob/e151d3f07f33dd0e4a2e94b979a9ff262ff647ab/index.html#L1277-L1311) with mock DOM and actor positions:
- 12 matching resident/name/chatter entries; worker at (−22.75, −53.8), Speak from (−23, −55.96).
- Opening and closing the offer without accepting leaves the state empty; pressing Carry twice sets one sack only, closes the dialog, and preserves the chosen map bearing. Mill Look and unrelated residents do not consume it.
- All three [stallholder positions](https://github.com/RKMfC/Azadia/blob/e151d3f07f33dd0e4a2e94b979a9ff262ff647ab/index.html#L1184-L1193) passed selection at approach points (−6.4, 26.35), (6.4, 26.35), (6.4, 32.35), outside sampled stall/fountain collision rectangles. Each receives one delivery and clears the HUD; reopening without a sack does not add another. Counts 1, 2, 3 as expected. Guardian remains completable.
- Physical walking and layout are unverified. Handset acceptance: track Mill on the map, approach worker, Speak/Close without accepting, reopen and Carry, Look/Close at the mill, then walk to Market and Speak to a stallholder. Choose Market bearing manually if desired. Repeat at a different stall; check HUD, touch controls, and dialogue scrolling in portrait and landscape. Keep bench Sit/Stand, Guardian quest, and map selection unchanged.

### Priority 2 · AZ-09: stale mill offer can be accepted after leaving

In the shipped [movement loop](https://github.com/RKMfC/Azadia/blob/e151d3f07f33dd0e4a2e94b979a9ff262ff647ab/index.html#L1338) players can continue moving while a dialog is open. Unlike ordinary dialogue, Carry flour now changes state. In an isolated test, opening the offer at (−23, −55.96), then changing position to (−10, −45) (15.49 units from worker; Speak radius 3.5) and tapping the still-open Carry button accepted a sack. This is a source-level edge case, not a verified handset repro.

Small fix in the existing accept onclick, after its current guard:

```js
if (nearestResident() !== i) { talk(); return; }
```

The exact harness with this candidate guard rejected the out-of-range offer and closed it, while all three normal deliveries, Look and Guardian tests still passed. Keep free walking and camera controls rather than turning every conversation into a modal. Acceptance: open the offer, walk out of interaction range, tap Carry; no sack, dialog closes; walk back and accept normally. If touch layout doesn't permit moving while the offer is open, verify keyboard and two-finger input before changing scope.

### Priority 3 · Small visual payoff for the existing delivery (optional)

After the errand is comfortable on phone, add a modest carried sack using the existing [mill sack design](https://github.com/RKMfC/Azadia/blob/e151d3f07f33dd0e4a2e94b979a9ff262ff647ab/index.html#L883-L889), one low-poly mesh attached to the player's rig, toggled only on carry/delivery. Start on the lower back/hip, avoiding head, cape and arm clipping; keep existing walk/run/sit and collisions unchanged. If clipping is distracting, keep only the existing HUD rather than adding a new rig or texture. Acceptance: visible at normal third-person distance while walking, running and turning; disappears once on delivery. No paid or downloaded assets needed; verify actual draw calls and frame time before expanding inventory.

Physical-device launch/touch, trellis and mill camera clearance, AZ-04/AZ-06, and the same-phone Balanced performance comparison remain open. No game files changed by QA.

## Review · 29 December 2026 · v0.35 “Mill Rest Stop”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `820f5e5`](https://github.com/RKMfC/Azadia/blob/820f5e52d68f78ec97de4b6c59974578faf2345f/index.html) byte-for-byte (blob `b797666`); both scripts passed Node syntax checks. Reviewed v0.33–v0.35, including reachable bearings, a regionally inspired working mill and a rest stop. Source/isolated checks are not a handset playthrough.

### Priority 1 · AZ-08 map arrival fixed in source; mill interaction acceptance

The shipped [bearing and action code](https://github.com/RKMfC/Azadia/blob/820f5e52d68f78ec97de4b6c59974578faf2345f/index.html#L1258-L1282) now separates markers and guidance points for Spring, Lake and Mill. Running the exact caption/selector/action functions with a mock drawing context, terrain and sampled mill/bench collision rectangles gave:

- Spring at (0, −25), Lake at (63, −2.5), Mill at (−30, −54.2): all display Nearby and clear the sampled obstacles/water exclusions. AZ-08 source-fixed; device acceptance remains open.
- At Mill Look (−30, −54.2), action displays Hillside Gharat and explains the horizontal runner/vertical shaft; Close clears the dialog.
- At (−34, −57.35), Sit selects Hillside Gharat, then Stand returns to z −57.35 at the same x, clearing the sampled rectangles.

**Handset route:** follow the lookout trail, select Mill on the map, approach the separate Look point, Look/Close, walk to the bench, Sit/Stand, then continue on the trail. Test in portrait and landscape; check camera clearance near both sides of the mill, normal joystick movement after dismissal and map select/deselect. Keep other destinations, especially Spring and Lake, working. The source harness did not execute a full movement route against every obstacle.

### Priority 2 · The working mill's visual and sound cues

The [mill build](https://github.com/RKMfC/Azadia/blob/820f5e52d68f78ec97de4b6c59974578faf2345f/index.html#L890-L943) gives the intake and tailrace downhill slopes in the direction of visible flow (terrain-derived drops about 0.61 and 0.86 scene units). Static geometry is batched; one rotor group turns, and a 12-instance shimmer updates only within 55 units. This is a targeted regional addition, not a generic waterwheel. Confirm the channel/runner can be seen from the actual Look point without walking into it.

The [mill sound function](https://github.com/RKMfC/Azadia/blob/820f5e52d68f78ec97de4b6c59974578faf2345f/index.html#L1292-L1307) ties a short strike to the passing paddle phase and uses distance attenuation. Bench centre is 8.94 units from mill centre, inside the 13-unit strike radius. Running the exact function against a mock audio context at bench distance created one strike, skipped a repeat in the same beat, skipped a call at 13.1 units and produced only one strike after a long time gap. Actual audibility, phase impression and sound mix are not verified. On a phone, enable sound, sit, listen for subtle rhythmic movement, then walk away and return; ensure no harsh transition, extra burst on resume or overwhelming sound. Don't raise gain without listening at the bench.

### Priority 3 · Next small playable link: a mill worker

A stationary mill worker on the east approach could connect the milling place with the existing market. Trial position (−22.75, −53.8), about 7.26 units from the Look point, leaves the existing Speak (3.5) and Look (2.1) circles separate. In isolation with a mock resident, the normal trail at (−23, −55.96) selects the worker and clears sampled mill/bench colliders, while Mill Look remains available at its existing point.

Reuse the villager/merchant interaction pattern, one short conversation about flour going to market, no new inventory, interior or unlock. Verify actual clearance and visibility on approach, Speak/Close and the original Look/Close and Sit/Stand route. Maintain matching talker/name/chatter indices and normal distance culling; avoid any extra mesh/texture download unless measured benefit justifies it.

Keep the physical-device touch/camera tests, trellis orbit, AZ-04/AZ-06 and same-phone Balanced performance comparison open. No game files changed by QA.

## Review · 28 December 2026 · v0.32 “Valley Bearings”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `3a6403c`](https://github.com/RKMfC/Azadia/blob/3a6403c60796ce8ca53d0fc428a290058a214c7b/index.html) byte-for-byte (blob `432799d`); both scripts passed Node syntax checks. Reviewed v0.31–v0.32. Isolated tests below do not establish handset rendering or a full playthrough.

### Priority 1 · AZ-08: unreachable map arrival for Spring and Lake

The new [landmark selector and bearing](https://github.com/RKMfC/Azadia/blob/3a6403c60796ce8ca53d0fc428a290058a214c7b/index.html#L1133-L1174) use the decorative landmark center as the arrival target. However, Nearby requires distance <4 while [walking clearance](https://github.com/RKMfC/Azadia/blob/3a6403c60796ce8ca53d0fc428a290058a214c7b/index.html#L1189) excludes the central Spring within 4.5 units and the Lake within at least 12 × sqrt(1.04) ≈ 12.24 units of its center. Therefore normal walking cannot reach either Nearby circle.

**Small shippable fix:** preserve the map's decorative labels, dots and tap targets. Resolve separate reachable guidance coordinates inside `drawBearing`, keeping the current six other targets unchanged. For example:

```js
const [mx,mz,label] = destination;
const [x,z] = label === 'Spring' ? [0,-25]
            : label === 'Lake' ? [63,-4] : [mx,mz];
```

Use x,z for the dashed line, arrival ring and caption; keep the selection and background labels at mx,mz. These guidance points are the existing Spring path approach and Lake Look point; no new movement or routing code is required. Actual arrival radius remains 4.

Running the exact caption function with a mock drawing context and the water clearance predicate (no additional obstacle rectangles in the harness) gave:

| Walking position | Before | With separate endpoint |
| --- | --- | --- |
| Spring path (0, −25) | Spring · 5 units | Spring · Nearby |
| Lake shore (65, −4.75) | Lake · 13 units | Lake · Nearby |
| Lake trail end (63, −2.5) | Lake · 15 units | Lake · Nearby |

All three passed the water-only clearance test. **Acceptance:** tap Spring/Lake on the map, follow their existing paths in portrait and landscape; Nearby becomes reachable without walking into water; Lake Look still works at the shore; tapping again clears tracking; other landmarks still work. Indicate that the dotted bearing is a direction, not turn-by-turn routing. No need to broaden the collision radius or add a pathfinding system.

### Previously recommended gardener · implemented and passes isolated interaction tests

[Cedar Gardener v0.31](https://github.com/RKMfC/Azadia/blob/3a6403c60796ce8ca53d0fc428a290058a214c7b/index.html#L1082-L1092) now occupies the suggested (18.1, −51.6) with stationary parameters. Running the actual resident construction lists, selector and action handler in isolation (mock humanoid positions, dialog and bench geometry) verified 11 talkers, 11 names, 11 chatter entries; approach at (17, −51.6) picked Cedar gardener, displayed the intended conversation, and Close cleared it. At the garden Stand point (17, −55.15), no resident selected, Cedar Courtyard bench selected, Sit moved to z −56.26 and Stand returned to −55.15. Physical walking, speech bubble projection, and camera orbit remain phone acceptance checks. Keep the new resident; no extra rig or assets needed.

### Next small destination · regional watermill (optional backlog)

A stone/clay-and-timber mill on a short side trail could give the valley a believable working landscape. The [2018 Gharats field study](https://nopr.niscpr.res.in/handle/123456789/44575) in the Shivalik hills of Jammu documents water-powered grain milling using local materials. Its [mechanism/building pages](https://nopr.niscpr.res.in/bitstream/123456789/44575/1/IJTK%2017%283%29%20569-575.pdf#page=4) describe a sloped wooden channel feeding a horizontal runner and vertical shaft that drives paired grinding stones. Create an original, modest mill shed on a believable flowing watercourse, not a giant European wheel in the still lake. Use existing procedural materials and one low-cost animation; one approach path and a Look or Speak point are enough for the first playable patch. Verify safe walking/dry land, camera clearance and a clear landmark before adding a second interior. This is a cultural reference only, not licensed art to redistribute; no paid assets.

Keep the trellis camera test, handset touch/camera, Balanced performance comparison and open AZ-04/AZ-06 acceptance checks on the backlog. QA changed only this report.

## Review · 27 December 2026 · v0.30 “Cedar Trellises”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `4709de5`](https://github.com/RKMfC/Azadia/blob/4709de5d8a67048bad38be2f7a4b292c066d0437/index.html) byte-for-byte (blob `19cb229`); both scripts passed Node syntax checks. Reviewed v0.28–v0.30: Cedar Courtyard, character silhouette improvements and trellises. Source checks and isolated executions are not handset rendering.

### Priority 1 · Cedar Courtyard camera: narrow trellis sightline to test

The [courtyard/trellis builder](https://github.com/RKMfC/Azadia/blob/4709de5d8a67048bad38be2f7a4b292c066d0437/index.html#L847-L901) batches the new static scenery and retains the existing bed colliders; posts stay inside those footprints. The garden bench Stand landing (17, −55.15) clears the bed, lantern and bench rectangles.

At (18.54, −55.08), a walkable source-level position west of the east trellis, a minimum pitch orbit (.16 radians) with camera to the east (yaw +π/2) gives an approximate sightline height of 1.514 at the post face x = 19.05; that post spans about 0.251–1.631. The [current camera boom](https://github.com/RKMfC/Azadia/blob/4709de5d8a67048bad38be2f7a4b292c066d0437/index.html#L1164-L1165) does not check the trellis. This is a predicted sightline obstruction, not a confirmed visual regression.

**Acceptance:** walk between both beds, slowly orbit at minimum and maximum pitch (including after Sit/Stand), and walk through the approach in portrait. If the post obscures the traveller, add an actual-height courtyard-local camera test, not an expanded walking collider. Don't change the global orbit based solely on the geometric prediction.

### Priority 2 · A small playable next step: one courtyard gardener

Keep progress incremental and playable. Try a stationary gardener near (18.1, −51.6), off the approach ribbon, facing the garden. This proposed location is clear of the courtyard's bed/lantern/bench footprints and is 3.72 units from the bench Stand landing, just beyond the existing 3.5-unit conversation radius. Verify the full walking route in game before committing the placement.

Reuse [resident construction, names, dialogue and culling](https://github.com/RKMfC/Azadia/blob/4709de5d8a67048bad38be2f7a4b292c066d0437/index.html#L1082-L1091), keeping the three indexed lists aligned, with one short line about tending the flowers. A stationary resident needs zero patrol radii and speed, no new quest or assets. **Pass:** approach from the tea house, Speak to gardener, Close to resume walking, reach garden bench, Sit/Stand, and return. Check speech bubble aligns with the new speaker and the current merchant names remain correct. The existing action precedence (near Chai, seat, then conversation) should remain unchanged.

### Priority 3 · Character detail and free asset prototype

The v0.29 sleeve/cloak work is a good example of shaping a silhouette rather than just enlarging textures. Re-ran the actual [humanoid builder](https://github.com/RKMfC/Azadia/blob/4709de5d8a67048bad38be2f7a4b292c066d0437/index.html#L963-L1060) using Three.js r170. Compared with v0.27, the traveller now has 34,556 triangles (down 2,616), a cap/beard resident 32,664 (down 2,904), scarf resident 31,216 (down 2,904), guardian 34,048 (down 2,904). Mesh counts remain respectively 34, 35, 34 and 37; head triangle counts are unchanged. This is an isolated geometry count, not measured FPS. Keep the small facial-geometry LOD trial in the prior review open, and check walk, run and seat silhouettes.

**Optional free character A/B:** [Quaternius Universal Base Characters](https://quaternius.com/packs/universalbasecharacters) and [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) both publish [CC0](https://creativecommons.org/publicdomain/zero/1.0/) terms allowing commercial use. Both have partial free editions, not every asset or animation is free. Creator reports an average of 13k triangles for the base pack; that is not a count of a downloaded model or the cost of clothing and skinning. Test one available regular-proportioned character with one compatible available in-place walk clip. Keep regional clothing, existing collision scale and current movement speed. Compare its normal third-person appearance and actual frame time against the v0.29 procedural traveller; do not replace the entire cast until it is demonstrably better. Free ZIP contents and actual runtime costs have not been independently verified. No purchases needed.

Keep same-phone Balanced performance comparison, AZ-06 rim, AZ-04 pavilion and physical device acceptance on the backlog. This is a report-only QA update; no game source was changed.

## Review · 26 December 2026 · v0.27 “Clearer Valley”

[Live HTML](https://rkmfc.github.io/Azadia/) matches [game commit `b2e2cc1`](https://github.com/RKMfC/Azadia/blob/b2e2cc1271cb05e961f3c4e4fcc87e54fdb2db02/index.html) byte-for-byte (blob `d650af0`); both scripts passed Node syntax checks. Reviewed v0.26–v0.27. Tests below are source and isolated execution checks, not measured Android rendering.

### Priority 1 · Mobile graphics regression risk: compare the sharper Balanced preset

[fitValley](https://github.com/RKMfC/Azadia/blob/b2e2cc1271cb05e961f3c4e4fcc87e54fdb2db02/index.html#L18-L29) now caps Balanced at 1.5 DPR rather than 1.35, and High at 2 rather than 1.8. At an illustrative 412 × 915 CSS viewport with DPR 3, both presets draw approximately 23% more pixels, before considering anisotropic filtering or larger maps. Five increased canvas resolutions add about 2.06 MiB of ideal RGBA8 mipmapped image storage, before CPU copies or implementation overhead. Low still uses DPR ≤1 but creates the larger textures.

**Acceptance:** compare v0.26 and v0.27 on the same phone and browser, default Balanced, same market→spring→lake route; three warmed runs, median and p95 frame time, draw calls and visible quality, plus cold launch. Preserve the sharper look if frame times hold; if not, revert the Balanced DPR cap independently of the art improvements and keep High optional. No handset slowdown is claimed from these estimates.

### Priority 2 · AZ-07: rear-wall Sit bypass fixed in source

The [seat selector and interaction handler](https://github.com/RKMfC/Azadia/blob/b2e2cc1271cb05e961f3c4e4fcc87e54fdb2db02/index.html#L1075-L1080) now check that the player is indoors before selecting the tea-house seat. Isolated execution: rear-wall point (10, −61) selected neither Sit nor Pour; interior (10, −58.4) still sat and stood at z −58.6; Northern Lookout Sit/Stand still worked. At the tea table (11, −56.8), Pour began, pressing again after one second did not restart it, and a press after three seconds did. Verify the physical doorway/cutaway on a phone, including leaving during a pour. If the cooldown feels like an unresponsive button, indicate the pour in progress rather than altering the timing. AZ-07 is source-fixed, phone acceptance pending.

### Priority 3 · Free character polish and scalable population

The existing [articulated humanoid builder](https://github.com/RKMfC/Azadia/blob/b2e2cc1271cb05e961f3c4e4fcc87e54fdb2db02/index.html#L907-L1003) already uses curved torso/hem geometry, articulated joints, clothing and material merging. More pixels alone will not improve the silhouette. The builder was run in isolation with Three.js r170, counting actual mesh triangles after its existing merge:

| Model | Meshes | Triangles | Head triangles |
| --- | ---: | ---: | ---: |
| Traveller | 34 | 37,172 | 17,544 |
| Cap/beard resident | 35 | 35,568 | 17,368 |
| Scarf resident | 34 | 34,120 | 15,260 |
| Guardian | 37 | 36,952 | 17,368 |

These are object geometry counts, not renderer draw calls or FPS; traveller and guardian also cast shadows. For a free, targeted LOD prototype, leave the head outline, hair, costume, joint pivots and animation alone. Use the already-created `characterGeo.small` sphere for white/iris/pupil/highlight and mouth pieces on a resident beyond conversational distance. A local test of that geometry substitution removed **4,680 triangles per tested character** while preserving mesh counts (traveller 32,492; cap resident 30,888; scarf resident 29,440; guardian 32,272). This is about 13% of each model, with no new assets. It does not reduce draw calls, and visual equivalence is not established. Do not apply globally to the close-up traveller without comparing screenshots.

For the main traveller's next visual pass, prioritize one stronger clothing silhouette (a longer curved wool tunic, fabric folds or tailored shoulders) instead of increasing all face tessellation. Test the same walk, run, Sit/Stand and camera distance. For future population growth, prototype one distant resident LOD, compare against the current model at normal third-person view and use hysteresis to avoid popping; measure on Balanced before adding a crowd. Keep the character improvements procedural and free until an external asset has a demonstrable quality/performance benefit.

Keep AZ-06 lookout rim, AZ-04 pavilion/eaves and physical-device touch/camera acceptance open. No game code or assets were changed by QA.

## Review · 25 December 2026 · v0.25 “Spring Pass Waymarker”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `aee795a`](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html) byte-for-byte (blob `91021d6`); both scripts passed syntax checks. Reviewed v0.23–v0.25, including the first enterable tea house. These are independent source and interaction tests, not handset rendering.

### Priority 1 · AZ-07: Sit can bypass the rear wall of Cedar Tea House

**Reproduction:** walk to (10, −61), behind the house. This point passes the tea-house collision test and is outside `insideTea`. The [seat selector and handler](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L1011-L1013) nonetheless select the indoor bench, moving the character to (10, −59.71) through the closed back wall at z = −60.5; Stand returns to (10, −58.6) at floor +0.015. This is an isolated execution of the actual interaction functions, not a visually confirmed phone repro. [Seat and wall footprints](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L782-L811).

**Smallest proposed fix:** inside the seat loop, skip the indoor bench unless the player is inside the room. Both the action label and handler already share the selector. For example, using the current label (or a dedicated seat flag for future interiors):

```js
if (s.label === 'Cedar Tea House' &&
    !insideTea(player.position.x, player.position.z)) continue;
```

A local, isolated trial of this condition prevented the rear-wall jump, still selected and seated the character from (10, −58.6) inside, and preserved the Northern Lookout bench Sit/Stand behavior. Neither game code nor behavior has been changed by QA. **Acceptance:** no Sit behind the closed wall; enter normally via the south doorway; Sit, Stand, orbit at high pitch, then leave. In portrait, check roof/front-wall cutaway continuity across the doorway. Avoid a global seat line-of-sight change that might regress other benches.

### Other release checks

- **Seven Lanterns (v0.23):** [source](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L469-L505) activates within 2.25 of the Sunstone (−72, 68). Seven pairs illuminate in 0.33-second offsets (last at 1.98 s), dim at elapsed 14 seconds, and Light restarts the sequence. Enter, light, wait for the last lamp then dim, relight; walk away and back. Check character grounding on the ruin slab in addition to animation.
- **Cedar Tea House (v0.24):** [interior and cutaway](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L744-L828) add a meaningful destination. Prioritize making entry and ordinary camera movement dependable before furnishing a second interior. No new licensed asset required for AZ-07.
- **Spring Pass Waymarker (v0.25):** [new sign](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L510-L534) is outside the narrow pool-side ribbon. The destinations share the east-bank trail and diverge near [the northern junction](https://github.com/RKMfC/Azadia/blob/aee795acf2ad6939b537f525509d99fcaf0ef29d/index.html#L744-L747) at (0, −52). First walk both routes without the map; if navigation is unclear, add one small direction marker at the actual split, not beside the pool.

Keep AZ-06 lookout rim, AZ-04 pavilion and eaves, Android cold launch, simultaneous touch and warmed frame-time tests open. Today's interaction fix is a small priority; continue building after it is tested.

---

## Previous review · 24 December 2026 · v0.22 “Spring Pass”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `23e22dc`](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html) byte-for-byte (blob `6afb716`); both scripts passed syntax checks. The new east-bank route is implemented in both the world and minimap. Independent geometry checks below ran against the exact trail builder and pinned Three.js r170, not a rendered handset.

### Priority 1 · Spring Pass: source geometry clears the pool

The [seven shared waypoints](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html#L469-L474) connect the village to Northern Lookout around the east bank. Executing the [trail builder](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html#L276-L277) with the actual width and variation generated 121 ribbon stations and 240 triangles. Nearest centre distance to the spring centre: **5.736 units**; nearest ribbon edge: **4.650**, just **0.150** outside the 4.5-unit walking exclusion. None of the sampled centres/edges hit the generated near-tree footprints or hero-tree box. [Movement exclusion](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html#L872) · [Map](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html#L846-L854).

**Playtest:** in portrait, approach from Spring Village without opening the map, follow the bend onto the north trail, then reverse it. The old straight spur remains a spring approach, so check whether first-time players mistake it for the lookout route. Repeat while orbiting at high pitch and with both touch controls. **Pass:** the route is discoverable both ways; feet stay dry, camera remains readable and neither direction snags. This source result does not verify the actual movement or visual clearance. Keep collision props off the narrow pool-side margin.

### Next visible patch · One fork marker, only if needed

If the playtest shows the bend is easy to miss, add one timber sign facing the village approach and pointing toward Northern Lookout, reusing the existing Eastern Lake waymarker style. Place it on dry ground **outside** the ribbon and test clearance in both directions; do not put a post between path and pool. If the bend is already obvious, leave the route alone and test the lookout platform rim instead: the [deck and bench](https://github.com/RKMfC/Azadia/blob/23e22dc6311d7562eeda555e0b90f80924fd2d39/index.html#L475-L479) and height blend are unchanged from v0.21. The prior source case at radius 4.45 east of the centre (approximately 0.29 above bare ground) is still open for AZ-06 visual confirmation. A low stone/earth apron is a possible single visible improvement if that floating is reproduced. No new asset dependencies.

Continue to keep AZ-04 pavilion/cottage camera, cold launch, simultaneous touch controls and warmed frame-time measurement open. No need to widen the map or add a new gameplay system for this handoff.

---

## Previous review · 23 December 2026 · v0.21 “Northern Lookout”

[Deployed HTML](https://rkmfc.github.io/Azadia/) matched [game commit `477bcf1`](https://github.com/RKMfC/Azadia/blob/477bcf149c06201a620bd10825c6d981ec668e26/index.html) byte-for-byte (blob `e256c0b`); both scripts passed syntax checks. First cache-busted request returned 503; the ordinary URL subsequently returned matching HTML. This alone does not establish a general outage. Tests below execute the source functions independently, not physical handset play.

### AZ-06 · Interior and Stand fixed in source; check the rim in play

- The [raised bench and deck](https://github.com/RKMfC/Azadia/blob/477bcf149c06201a620bd10825c6d981ec668e26/index.html#L469-L476) now use the same deck datum, and [walkingHeight](https://github.com/RKMfC/Azadia/blob/477bcf149c06201a620bd10825c6d981ec668e26/index.html#L525-L533) accounts for the lookout. Exact-function execution gives a top of 3.198 and player origin 3.213 at centre, and at the Stand point (−57, −56.65). Actual isolated [Sit/Stand handler](https://github.com/RKMfC/Azadia/blob/477bcf149c06201a620bd10825c6d981ec668e26/index.html#L855-L857) selected the bench, reset both velocity axes on each interaction, and returned to the intended deck height. The previous 0.335/0.346-unit penetration is resolved in these source tests.
- **Remaining edge check:** along the eastern approach (z = −55), at radius 4.45, the walking origin is 3.052 while terrain is 2.763. This is about **0.29 above bare terrain**, outside the cylinder's largest radius of 4.4. At radius 4.95, the origin is back to terrain +0.015. The smoothing is intentional, but the intervening band has no matching visible ramp. Walk slowly across it and look at the feet in profile. If the player visibly floats, add a low stone/earth apron whose profile follows the existing transition, or align the height blend with a revised visible rim. Don't undo the interior fix. Check entry/exit from two sides plus Sit/Stand and orbit. Pass: no obvious hovering, sinking or step snap.

### Next small playable patch · Connect the northern route visibly

The [cached minimap](https://github.com/RKMfC/Azadia/blob/477bcf149c06201a620bd10825c6d981ec668e26/index.html#L843-L851) now correctly shares `lookoutTrail`; it leaves a gap from (0, −25) to (0, −35) rather than drawing a false path through the spring's 4.5-unit no-walking radius. For the next visible improvement, walk this route from Spring Village as a first-time player. If the approach is unclear, add a small original timber direction sign or short dry side trail around the spring, using the existing trail and waymarker materials. Check the actual obstacle clearance and both travel directions before drawing a matching map segment. **Smaller fallback:** one dry-side marker only, no new system. Once the route is readable, the existing lookout can support a pleasant scenic rest without adding quests.

Mobile cold launch, two-finger camera/movement, pavilion near-post camera and warmed frame-time checks remain open. Keep test scope small; no new asset download is required.

---

## Previous review · 22 December 2026 · v0.20 “Lakeside Waymarker”

The [deployed HTML](https://rkmfc.github.io/Azadia/) matched [game commit `3e3bab3`](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html) byte-for-byte (blob `90cbe4a`); both scripts passed syntax checks. Reviewed v0.18–v0.20 together. These interaction and surface tests ran against source functions, not a rendered phone session.

### Next small playable patch · Make Northern Lookout a usable destination

1. **Fix the platform surface if the visual repro confirms it (AZ-06).** The [lookout platform](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L469-L474) has top height 3.198 at (−57, −55). The current walking origin is 2.863, or **0.335 units below** its top; after using Stand at (−57, −56.65), the difference is **0.346**. Near the east/west edges the difference approaches 0.40. The [walking-height helper](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L523-L529) handles the pavilion but not the lookout, and [Stand](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L852) uses bare ground. Walk up via the trail, then cross the platform in both directions and sit/stand. If feet sink or the transition is abrupt, extend the existing walking-height helper for the lookout (plateau at `lookoutY+.35`, short edge blend to surrounding terrain, keep pavilion behavior); use that helper on Stand as well. Check visually that the bench still fits its surface and character pose. **Pass:** feet remain on the stone and the approach and exit feel smooth without changing other terrain.
2. **Small visible improvement:** draw the existing northern route from (0, −35) through (0, −55), (−24, −56), (−43, −55) to (−56, −55) on the [cached map](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L838-L846). Keep the spring's blocked pool out of the indicated walking route; don't imply a straight crossing. Check a normal walk from the village to the lookout and back. No new content system or downloaded assets required. The map line alone is a useful fallback if platform work needs a longer test.

### Eastern Lake recommendations: implemented, awaiting handset play

- **Trail and Look (v0.18):** trail ends at (63, −2.5), 1.5 units from Look; centre (63, −4) passes the lake exclusion test (1.187 > 1.04). Executed the actual [Look/interaction functions](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L848-L853) in isolation: Look opened the shikara dialogue, Close stayed stable when the walker approached, then Speak appeared after closing and Look returned when the walker moved away. The walker passes within conversation radius during about 14% of its 26.18-second loop (closest 3.12 units). This is intentional priority, not a regression. Test one full loop in normal play, including leaving the Look radius.
- **Duck family (v0.19):** [two instanced batches](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L393-L440), four ducks and four wakes, eight matrix writes per active frame; skip them beyond 45 camera units. Observe the approach and departure from the lake in Balanced quality. Only change the distance gate if movement or visibility pops are actually distracting. No phone performance claim.
- **Waymarker (v0.20):** the [timber sign](https://github.com/RKMfC/Azadia/blob/3e3bab3fd80e3897c4f5fb924ef305356e920c50/index.html#L443-L465) faces +z on the dry-land approach. Its 256×96 canvas is generated locally. Check lettering at normal walking zoom in portrait, pass both post ends and orbit toward the lake. The lookout is now the better next destination than stacking more lake features.

Keep AZ-04 courtyard/pavilion camera checks and cold launch/two-finger controls on an actual phone open. Capture warmed median and p95 frame times before introducing heavier scenery. No new external asset needed for this patch.

---

## Previous review · 21 December 2026 · v0.17 “Eastern Lake Shikara”

The [live build](https://rkmfc.github.io/Azadia/) matched [game commit `493b9b9`](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html) byte-for-byte (blob `6f2aa76`); both scripts passed syntax checks. The live startup screen showed v0.17. In cloud Chrome, Three.js loaded but WebGL context creation failed with graphics disabled; Retry returned to the same readable error. This verifies the error path in that environment, not a new game regression or a successful handset launch.

### Next playable patch · Give the eastern shore one thing to discover

The [market-to-lake trail](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html#L276-L278) ends at (65, −5), inside the no-walking ellipse: its normalized value is 1.00 versus the required >1.04. Put one **Look** point near (63, −4), where the lake test is 1.19. Check the actual approach and sightline before fixing the position. Reuse the [action button and dialogue](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html#L772-L787); keep Close, Stand, Sit and nearby conversation ahead of Look. Show one line about the boat without adding boarding, camera control or quest state. **Pass:** walk there from the market without touching water, find Look only near the point, see the boat from the normal camera, and tap Close to resume walking. **Smaller fallback:** draw the existing trail on the cached minimap with an endpoint short of the water. [Current minimap](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html#L762-L770)

### Review results and priorities

- **v0.16 cottage: previous visual brief implemented.** The [courtyard-facing hood and timber lattice](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html#L193-L210) are on cottage index 7, anchored and batched with the rest of the facade. The rotated hood extends about +3.06 scene units, inside the +3.10 movement footprint on that side. That does not clear the camera: walk past both ends at high pitch, then check lattice readability at walking distance. Keep the existing AZ-04 pavilion near-post check open.
- **v0.17 boat: no overlap fix indicated by the source checks.** Isolated execution of [the boat builder](https://github.com/RKMfC/Azadia/blob/493b9b9cfbcd5f2039249e75d5b0bfafd92e51c6/index.html#L338-L391) counted one mesh and 748 triangles, with no extra texture download. The horizontal check against seeded lily centres and reed roots found no approximate hull overlap in the sampled yaw range. The rocking update stops past 75 units from the camera and resumes at the current time phase; do not tune it unless a visible jump is reproduced. Walk the real shore around (54, −6), (56, −6) and (63, −4); orbit from the normal third-person view in portrait and landscape. Check hull waterline, canopy silhouette and whether a near-shore rock hides the boat. Developer test-camera views are not a substitute.
- **Mobile QA remains open.** First verify cold launch, two-finger movement/look and camera clearance on a physical phone. For any performance tweak, keep the same device, Balanced quality and market-to-lake route; compare median and p95 frame times across three warmed runs. No new asset dependency is needed for the shore patch.

---

## Previous review · 20 December 2026 · v0.15.1 “Blossom Pavilion”

At today’s live check, the [deployed HTML](https://rkmfc.github.io/Azadia/) matched [game commit `991e195`](https://github.com/RKMfC/Azadia/blob/991e1959cb2370d87af9ee0b1327c3ad3dd10cf3/index.html) byte-for-byte. Current `main` has the same game blob `e3297c0`. Module syntax passed; phone play remains unverified.

### Next visible patch · One courtyard-facing cottage

Start with the existing tall cottage at **(−25, −18), house index 7**, in Darra’s Peace. On the courtyard-facing **+z** side, replace the open balcony rail with a shallow covered timber bay and a narrow lattice. Reuse the floor, braces and timber; a short slate hood can make the projection readable at walking distance. Keep the new front within `z + 3.10` (the existing footprint) and add the pieces before the terrain-height transform and static batching. No imported assets, interiors or new collision system. **Small fallback:** add only the lattice to this balcony. Compare the same courtyard view before and after, then walk past both ends to check the camera. [House builder](https://github.com/RKMfC/Azadia/blob/991e1959cb2370d87af9ee0b1327c3ad3dd10cf3/index.html#L161-L198) · [INTACH’s Kashmiri balcony and lattice reference](https://youngintach.org/files/architectural_monuments26.pdf#page=1) (visual reference only).

### AZ-04 · Centre improved; one near-post case still needs playtesting

- **Centre:** the developer’s software-WebGL test reports the player visible head to feet at the old maximum-pitch repro. Independent isolated execution of the updated functions produced a 2.75-unit horizontal boom and camera height about 2.03 units above the base for an elevated centre goal. The walking surface rises 0.18 units at centre to meet the slab.
- **East post:** at **(−28.473, −21.718)**, just outside the post’s player collider, point the camera toward **−x** (yaw `−π/2`) at low pitch. The isolated function reduced the horizontal boom to **0.05 units**. This is a source-level edge case, not a visually confirmed failure. Walk past the post while orbiting, then go through the arch and sit/stand. **Pass:** no abrupt snap, snag or floor dip; the player remains readable or fades predictably. If disruptive, test a nearby clear camera angle or fade the obstructing post briefly instead of forcing a minimum boom through it. [Floor and camera functions](https://github.com/RKMfC/Azadia/blob/991e1959cb2370d87af9ee0b1327c3ad3dd10cf3/index.html#L376-L404)

Keep the cottage-eaves, portrait/landscape movement and phone frame-time checks open. The near-post case need not block the small visual patch unless it disrupts actual play.

---

## Previous review · 19 December 2026 · v0.15 “Blossom Pavilion”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `301bb60`](https://github.com/RKMfC/Azadia/blob/301bb6098bd7108a9cdd833f0468fd14661d6dcd/index.html) and the `main` game blob `e04250d` byte-for-byte. The module passed a syntax check. Reviewed the v0.14 hamlet as included in v0.15. The checks below are source-level; the developer's software-WebGL views used a test camera. Real phone traversal and frame times remain unverified.

### Priority 1 · AZ-04: pavilion gives the roof-camera issue a repeatable case

At the pavilion centre `(x=-32, z=-23)`, set yaw to zero (camera toward +z) and pitch to its maximum, `0.9` rad. The footprint guard is bypassed for a player already inside. The calculated camera goal lies about **4.04 scene units** from the centre horizontally. The line from that goal to the player target crosses the outer dome profile at radius **2.52**, about **4.77 units above the pavilion terrain**. That is a numerical source reproduction of an occluded sightline, not a rendered clip. [Roof profile](https://github.com/RKMfC/Azadia/blob/301bb6098bd7108a9cdd833f0468fd14661d6dcd/index.html#L391-L410) · [Camera loop](https://github.com/RKMfC/Azadia/blob/301bb6098bd7108a9cdd833f0468fd14661d6dcd/index.html#L697)

**Playtest:** Walk to the centre, look down at maximum pitch and rotate through a full orbit. Repeat just inside and just outside an arch, then around cottage eaves and uphill terrain. Stand and sit at the bench; check feet against the floor while crossing the slab edge. At the centre, the slab top is 0.165 units above the terrain-based standing origin, so watch for buried feet before filing a separate visual bug. **Pass:** the player remains visible, the camera stays out of solid geometry, and the open arches still work as entrances. If reproduced, use a 3D roof/column proxy and swept near-plane clearance, pull in promptly on an obstruction, and ease out after it clears. Treat the slab's top as walkable only inside its footprint if the floor mismatch is visible.

### Priority 2 · Verify the new route and controls before tuning petals

- Walk from the village to Darra’s Peace with the minimap open. Check landmark placement, region label, entrance visibility, bench exit, and return route in portrait and landscape.
- **AZ-05 follow-up:** keep the slider isolation fix. Tab to Map or Sound, activate it with Space/Enter, then try W and an arrow key; repeat after a mouse click. Source suppresses those keys on focused buttons as well as the slider. If movement feels stuck, allow unclaimed movement keys on plain buttons or give the world an obvious focus target. Keep keyboard activation and don’t forcibly blur accessible controls.
- The pavilion’s original petals skip matrix writes beyond **32 camera units** and resume from absolute time. Inside that radius they still rewrite 36 matrices while facing away (2,304 bytes of raw matrix data per update). Check the distance transition and a turn-away on a phone. Profile the woodland and route changes before adding more culling. [Petal loop](https://github.com/RKMfC/Azadia/blob/301bb6098bd7108a9cdd833f0468fd14661d6dcd/index.html#L475-L492)

---

## Previous review · 18 December 2026 · v0.13 “Valley Woodlands”

[Live HTML](https://rkmfc.github.io/Azadia/) matched [game commit `04a65f1`](https://github.com/RKMfC/Azadia/blob/04a65f1b2c275224b3efd7c7d550bcebc4ef9b98/index.html) byte-for-byte and matched the current `main` game blob `3f8146e`. The JavaScript module passed a syntax check. This review distinguishes isolated tests from developer render measurements; there is still no physical-phone benchmark.

### Priority 1 · Retest controls and camera in real play

- **AZ-05 volume keys: fixed in source, browser retest pending.** The v0.12.1 fix is present in v0.13. The exact handler ignored keydown on the start overlay, volume control and an editable element, accepted the same arrow key in the world, and cleared it when keyup arrived with focus on the volume control. In browser play, verify that the slider still changes volume normally and that pressing and releasing arrows across a focus change cannot leave movement stuck. [Keyboard handler](https://github.com/RKMfC/Azadia/blob/04a65f1b2c275224b3efd7c7d550bcebc4ef9b98/index.html#L472)
- **AZ-01–03** retain their prior source results; normal launch, failure recovery, simultaneous touch, and grounded feet still need actual browser or phone play. **AZ-04** remains open; the house-footprint orbit check is unchanged. On a phone, combine the cottage-eaves and uphill camera test with a portrait/landscape switch and a brief background/resume. [Camera loop](https://github.com/RKMfC/Azadia/blob/04a65f1b2c275224b3efd7c7d550bcebc4ef9b98/index.html#L505)

### Priority 2 · Keep woodland culling only if it improves real frame times

The new [woodland culler](https://github.com/RKMfC/Azadia/blob/04a65f1b2c275224b3efd7c7d550bcebc4ef9b98/index.html#L166-L211) compacts the visible trunks, crowns and colours together. Using the exact generator and culler with Three.js r170 and a controlled seed, an isolated check covered 340 trees and 216 camera poses across narrow, typical landscape and wide aspect ratios. All tested meshes fit their culling spheres; all three packed streams matched the expected trees in stable order. Repeating the same pose did not request another upload, and a separate zero-visible/re-entry check restored all expected streams. This does not test browser GPU uploads, lighting, or whether trees visibly pop.

The [developer handoff](https://github.com/RKMfC/Azadia/blob/5a3ec0a21059b2d8c71fe5b5fb44fcb6c124108c/IMPLEMENTATION_NOTES.md) reports about **12% fewer submitted triangles at the village, 20% at the spring and 25% at the lake** in three fixed software-WebGL views versus v0.12.1. Those figures are not measured phone speedups. On the same phone and Balanced quality, compare three warmed runs of [v0.12.1](https://github.com/RKMfC/Azadia/blob/dcdaaca186132a04c19e7431cdc02a4c38d7160f/index.html) and v0.13 on market → spring → lake. Include a stationary sweep and rapid camera turns in portrait and landscape. Record median/p95 frame time, tree membership changes and update cost alongside draw calls/triangles. If p95 worsens on turns, try spatially grouped static instances before adding another per-frame optimization. Keep the off-screen fountain/glint/butterfly experiment separate so the result is attributable. [Android Chrome profiling](https://developer.chrome.com/docs/devtools/remote-debugging)

### Priority 3 · Polish the village-to-spring route next

Keep the minimap and use a single cottage with a projecting timber balcony and deep eaves as a recognizable turn-off on the walking route. The prior review has the regional references and optional CC0 texture. No new asset is required to test the silhouette or camera clearances.

---

## Previous review · 17 December 2026 · v0.12 “Northern Citadel”

The [deployed HTML](https://rkmfc.github.io/Azadia/) matched [game commit `858c390`](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html) and the current `main` game blob `8be9561`. The JavaScript module passed a syntax check. The results below are from isolated source tests, not rendered play or a physical phone. This section supersedes v0.4 issue status and performance counts; the baseline is preserved below.

### Priority 1 · Verify startup, touch and terrain before expanding

| Finding | v0.12 evidence | Remaining release test |
| --- | --- | --- |
| AZ-01 · Startup failure | The exact 25-second timeout handler showed readable text and enabled **Retry**. The game now has an import/renderer error path; it still relies on the pinned esm.sh download. [Boot](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L1-L3) · [Error path](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L460-L463) | In a browser, try normal launch, a blocked module download and unavailable WebGL. Verify that a retry after restoring connectivity works. |
| AZ-02 · Touch ownership | The exact handler ignored a second contact’s down, move and release; the owner could still move, and cancel/reset stopped it. Joystick and camera use independent instances of the handler. [Input](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L423-L426) | On a phone, move and look together, add/lift a third finger, then rotate and background/resume. Neither control should jump or stick. |
| AZ-03 · Feet sinking | At the old repro `(95, 95)`, ground is now about `4.247` and the movement code places the player origin about `4.262`. All four ±105 corners sample the same terrain function. This does not prove feet or animations look grounded. [Terrain](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L25) · [Movement](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L452) | Walk the four corners and lookout slopes. Look for buried feet, floating, abrupt height changes and blocked approaches. |
| AZ-04 · Camera clipping | Still open. The orbit now shortens against approximate house footprints and clamps its goal above ground. The eased camera position is not itself swept against actual roof or terrain geometry. [Camera](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L459) | Orbit beside eaves and on the uphill side of cottages at min/max pitch, then try the same on slopes. If clipping persists, sweep a small radius along the target-to-camera path; pull in immediately on impact and ease outward. |

### Priority 2 · New bug: volume keys also drive movement (AZ-05)

**Reproduced in the exact v0.12 handler.** An `ArrowRight` keydown from an `input[type=range]` sets the same gameplay flag as a world keydown; keyup clears it. In the browser, enter the game, turn Sound on, tab to volume and hold Left or Right. **Pass:** the slider changes volume without moving the player, arrows still work in gameplay, and keyup clears movement even if focus shifts. A small fix is to ignore gameplay keydown while the start overlay is present or the event comes from a form control or editable element; leave keyup and the existing reset hooks in place. [Slider](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L1) · [Keyboard handler](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L426)

```js
// Replace the existing gameplay keydown listener, not keyup.
window.addEventListener('keydown', (event) => {
  const target = event.target;
  if (document.getElementById('start') ||
      (target instanceof Element &&
       (target.closest('input, textarea, select, button') || target.isContentEditable))) return;
  keys[event.key.toLowerCase()] = true;
});
```

### Priority 2 · Measure off-screen effects on a phone

Near trees and meadow flowers were already batched in v0.5; do not use the v0.4 mesh count as a current baseline. In v0.12 the fountain, lake glints and butterflies still rewrite up to **134 instance matrices per frame** across three batches (54 + 44 + 36) even off screen. [Frame loop](https://github.com/RKMfC/Azadia/blob/858c390ef4172a180527a10a584d6690ffa6b34d/index.html#L453-L459)

Prototype conservative bounds covering the whole animation envelope. Split wide batches by area if one bound is nearly always visible. Gate matrix writes and uploads before rendering using visibility and distance; use different enter/exit distances to avoid toggling at the threshold. Keep absolute-time phase so an effect resumes naturally. Compare three warmed runs each of baseline and candidate, using the same handset, browser, Balanced quality and market → spring → lake route. Record median and p95 frame time, draw calls, plus any visible popping when turning the camera. Keep the change only if the gain survives run-to-run noise without degrading the scene. [Three.js instance bounds](https://threejs.org/docs/pages/InstancedMesh.html) · [Android Chrome profiling](https://developer.chrome.com/docs/devtools/remote-debugging)

### Priority 3 · Give one cottage a regional silhouette

On the village-to-spring route, prototype one cottage with a projecting timber **dub** balcony, a narrow lattice screen and deep eaves. Use the existing procedural timber/plaster first. Let the balcony and structure change the silhouette before adding texture detail; check that the player can walk by without the camera clipping. [INTACH’s Kashmiri house references](https://youngintach.org/files/architectural_monuments26.pdf#page=1) are for visual research, not art to redistribute. If the timber needs more grain, try only a small cropped colour map from [Poly Haven Weathered Planks](https://polyhaven.com/a/weathered_planks), [CC0, free for commercial use](https://polyhaven.com/license), rather than shipping the full PBR set.

---

## Archived baseline · v0.4

**Baseline: 16 December 2026 · v0.4 “Beyond the Village”.** The [deployed game](https://rkmfc.github.io/Azadia/) and [GitHub source](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html) matched byte-for-byte at commit `c1cdec9`. The next release should make movement and startup reliable, then polish one short route from the village to the spring before making the world bigger. That route gives the team a repeatable benchmark and a clear visual target.

## QA findings

**AZ-01 · High · Reproduced on the live page: Enter Azadia appears to do nothing when WebGL cannot start.** In cloud Chrome, Three.js loaded but WebGL context creation failed; the menu stayed on-screen with no explanation. The click handler is wired after initialization, so a module or renderer failure can strand players. Bind a loading/error screen before boot, catch initialization failures and offer a retry or useful compatibility message. Bundle the pinned engine with the game rather than requiring a third-party CDN. **Pass:** normal load reaches playable controls; blocked module or unavailable WebGL gives a readable message, not a dead button. [Boot code](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L2-L3) · [Start handler](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L37)

**AZ-02 · High · Reproduced in a local source harness: an extra finger hijacks movement or camera.** Holding the joystick up and placing a second finger on it changed direction; lifting the second finger stopped movement while the first was still held. An extra touch on the camera surface also changed the drag origin and caused a yaw jump. Give joystick and camera separate active pointer IDs; ignore unrelated events and clear only the owner on release, cancellation or lost capture. Reset on blur or rotation. **Pass:** move and look simultaneously; add and lift an extra finger on either control; the owning finger stays in control and nothing sticks after an interruption. [Input code](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L35-L36)

**AZ-03 · High · Reproduced in a local source harness: the player sinks at the map corners.** At world coordinates (95, 95), the rendered ground is ~3.87 units high but the player's feet stay at 0; collision still allows that position. Use the same surface-height sampling for render, character and camera, or constrain movement to the flat region as a temporary fix. **Pass:** reach all four corners without sinking, floating or exposing the underside of the terrain. [Ground generation](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L8) · [Movement](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L37)

**AZ-04 · Medium · Source finding, needs visual retest: the camera can enter a village roof.** The chase camera moves to an unchecked offset. With the player near (−9, −10.5) and yaw 0, the camera goal overlaps the roof of the house at (−9, −4). Sweep a small sphere from the player’s shoulder to the desired camera position against simple building colliders; pull in quickly and ease back out. **Pass:** circle every house and reverse against walls or eaves without losing the character or seeing inside roofs. [House geometry](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L13-L14) · [Camera loop](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L37)

**Test coverage:** The live menu loaded and exposed the startup failure in a browser with WebGL disabled. The local harness used the deployed source and real Three.js geometry, with rendering and input surfaces stubbed. No successful live traversal, real-device multitouch or phone FPS is claimed. The old v0.1 quarter-turn movement formula is already corrected in v0.4; keep a four-direction regression test rather than reopening it as a bug.

## Implementation sketch: pointer ownership

Each surface gets its own owner. The functions below stand for the existing joystick updater/reset or equivalent camera drag handlers; also clear all controls on window blur and listen for orientation/visibility changes.

```js
function bindOwnedPointer(el, start, move, stop) {
  let owner = null;
  el.addEventListener('pointerdown', (e) => {
    if (owner !== null) return;
    owner = e.pointerId;
    el.setPointerCapture(owner);
    start(e);
  });
  el.addEventListener('pointermove', (e) => {
    if (e.pointerId === owner) move(e);
  });
  function end(e) {
    if (e.pointerId !== owner) return;
    owner = null;
    stop();
  }
  for (const name of ['pointerup', 'pointercancel', 'lostpointercapture']) {
    el.addEventListener(name, end);
  }
  return () => {
    const id = owner;
    owner = null;
    if (id !== null && el.hasPointerCapture(id)) el.releasePointerCapture(id);
    stop();
  };
}
```

Call separately for the joystick and canvas. Connect the returned reset functions to the app’s existing global input reset; verify simultaneous touch on a real phone before marking AZ-02 resolved.

## Graphics and mobile performance

**Start by measuring one route.** On the Galaxy S26 Ultra (Chrome and Samsung Internet) and one mid-range Android, run spawn → village → spring → eastern lake, then spot-check the western ruins. Log cold load to usable controls, transferred bytes, median and 95th-percentile frame time, draw calls and triangles. Repeat warmed after 10 minutes; use the same route, orientation and quality setting for comparisons. Suggested starting gates, not measurements: 60 fps target on the S26 with p95 ≤20 ms, and 30 fps Low preset on mid-range with p95 ≤33.3 ms. [Chrome Android remote debugging](https://developer.chrome.com/docs/devtools/remote-debugging) · [Three.js renderer counters](https://threejs.org/docs/pages/WebGLRenderer.html#info)

**Make the current scene cheaper before importing detail.** Near trees and meadow flowers alone create 614 individual meshes before culling; this is not a measured draw-call count. Extend the existing far-tree/grass instancing to near trunks, crowns and blooms; reuse geometries and merge each house’s static trim by material. Split big foliage groups into spatial cells so off-screen cells can be culled, and swap far trees to simpler silhouettes. Independently A/B pixel-ratio caps of 1.0 vs 1.6 and shadows off/512/1024. Keep only character and prominent structures casting dynamic shadows on Low; bake static contact shadows. [Near trees and flowers](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L11-L19) · [Existing instancing](https://github.com/RKMfC/Azadia/blob/c1cdec9e7ecd9a179cdc916c760df3dd11f9d6f6/index.html#L22-L28) · [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html) · [LOD](https://threejs.org/docs/pages/LOD.html)

**Make the village unmistakably Azadia.** Build one original modular courtyard with a rough masonry base, a timber grid framing small infill panels upstairs, deep window openings and roof overhangs. Let a terrace and narrow water channel guide the player toward a broad-canopied tree and the spring. Use layered distant ridges, mottled ground and a few varied roof silhouettes to break up the blockiness. Keep the existing fog and sun; add inexpensive flowing water and baked depth before considering bloom or real-time reflections. For form and landscape, see [Kashmir field reconnaissance](https://www.iitk.ac.in/nicee/RP/2005_KashmirEQ_EERI.pdf#page=5) and [UNESCO’s Kashmir garden references](https://whc.unesco.org/en/tentativelists/5580/). Treat these as references, not licensed game assets.

## Free assets cleared for commercial use

These source listings specify **CC0**. No attribution is required under CC0; still log the creator, source URL, license, downloaded version and local edits. Keep only approved variants in the game. The references above are not included in that clearance.

- **Hero tree:** [tevy Plane Tree](https://tevy.dev/models/plane-tree). Start with its LOD2 GLB (~550 KB, 4,736 triangles) as a broad-canopied, chinar-like silhouette. It is tagged as London plane, so use it as a visual proxy, not a botanically accurate chinar.
- **Rocks and woodland:** [Poly Haven Rock Moss Set 01](https://polyhaven.com/a/rock_moss_set_01) for spring banks and damp stones; [Fir Sapling](https://polyhaven.com/a/fir_sapling) for conifer variants. Bake or simplify for phones rather than exporting the full scans; use [Kenney Nature Kit](https://kenney.nl/assets/nature-kit) for quick, lighter placeholders.
- **Buildings:** [Quaternius Modular Medieval Buildings](https://quaternius.com/packs/modularmedievalbuildings.html) for modular blockout only. Build the final timber grid, proportions and openings from regional references rather than shipping generic European silhouettes. Use [Poly Haven Wood Inlaid Stone Wall](https://polyhaven.com/a/wood_inlaid_stone_wall) and [Rough Wood](https://polyhaven.com/a/rough_wood) as materials, not finished architecture.
- **Character animation:** [Quaternius Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html), CC0; the free tier is a subset, not all 120+ clips. Check its actual files, select only the in-place idle and locomotion clips available, retarget onto one humanoid rig, export them with the character, and blend from measured player speed. Keep movement controller-driven rather than adding root-motion drift.
- **Import rule:** Export only the meshes you need to self-hosted GLB, with shared 512–1024 px material atlases for the first pass. Once there is enough asset weight to justify it, compare [KTX2/Basis](https://threejs.org/docs/pages/KTX2Loader.html) against the simpler export on phones for transfer size, startup and GPU memory.

## Next release checklist

1. Fix AZ-01 through AZ-03 and retest camera collisions. Test portrait, landscape, two-finger play, background/resume and speaking to the guardian.
2. Capture the baseline and compare foliage batching, resolution and shadows one change at a time. Keep the simplest settings that pass on both phones.
3. Build and test a single village-to-spring route with one detailed house, one landmark tree and one stream or terrace. Expand the sandbox only after this route both looks good and plays smoothly.
4. When a new build goes live, match its HTML to a pinned commit, update the finding statuses only after retest, and record device/browser results and any new asset licenses here. The live site and repository remain read-only unless the Creative Director approves changes.
