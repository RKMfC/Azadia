# Azadia Development Report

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
