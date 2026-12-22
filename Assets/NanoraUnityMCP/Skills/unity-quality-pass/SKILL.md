---
name: unity-quality-pass
description: "Take something people will look at or play in Unity (a scene, level, effect, character, cinematic or small game) from \"it works\" to \"a professional would be impressed\": study references, get a rough version working end to end, then spend most of the time rendering, zooming in, comparing with the references, checking consecutive frames and playing it, followed by a fresh critique pass and a sharp final capture. Use when quality matters more than speed, or the user asks for polish, a showcase, or a one-shot build without supervision."
---

# Unity Quality Pass

Aim for the level where someone who does this for a living would be impressed.
Take the time this needs. If the user will not be around, make the creative calls yourself
and write each one down with its reason instead of stopping to ask.

The user will notice small details: one tree, the water in the background, a shadow that
pops. A successful tool call, a compiled build or a single good-looking screenshot is not
the finish line.

## 1. Study references of the real thing

- Collect references for what you are making: photos or footage of the real thing, or
  well-regarded examples of the genre. Save them (or their links) under
  `Build/Reports/quality/<run>/refs/`.
- Write down 5–10 observable traits that make the references read as real or polished
  (scale, silhouette, material response, light direction and falloff, motion timing,
  camera height, density of detail). These are your comparison checklist.

## 2. Get a rough version working end to end

Build the whole thing crudely before polishing any part: every element present, camera,
lights, and — if it is interactive — the full play loop from start to end. Polishing one
corner first hides problems in the parts you have not built.

Use quick previews while you work (lower resolution, lower quality level, short
captures). Keep enough time for the final render in step 6.

## 3. Look, compare, fix the worst — repeat (most of the time goes here)

Each pass:

1. **Render it.** `capture_screenshot` of the Game View from fixed camera positions that you
   reuse every pass, so passes are comparable. Open every image you capture.
2. **Zoom in.** Crop the regions that carry the look (faces, hands, edges where objects
   meet the ground, water, foliage, distant background) and compare them side by side with
   the references, trait by trait from step 1.
3. **Check consecutive frames for flicker and strange motion.** In Play Mode use
   `manage_playmode` (`pause`, then `step`) and capture after each step, 10–20 frames in a
   row. Look for flicker (z-fighting, shadow acne, shimmering edges, LOD or culling pops,
   temporal AA ghosting) and odd motion (jitter, sliding feet, snapping, interpenetration).
   One still frame cannot show these.
4. **If it is interactive, play it the way the user would.** Drive it with
   `simulate_input` (see `/unity-e2e-test`): normal play, fast repeated input, running into
   walls and corners, the camera against geometry, pausing and resuming.
5. **Fix whatever looks worst, then look again.** One worst problem per change, so you can
   see what the change did. Keep a short log per pass: what was worst, what you changed,
   and the before / after image paths.

If something still looks off after a few tweaks, it is fine to throw it out and rebuild it
instead of patching it again.

Read the effective state as well as the image when a fix does not show up: the renderer,
material, Volume or quality level that is actually used (see `/unity-verify-applied`).

## 4. Treat "done" as the first draft

When you think you are done, that is the first draft.

- Start a **fresh subagent** that has not seen your work or your reasoning. Give it only the
  references, the captured frames (stills, zoomed crops and the consecutive-frame strips) and
  one line about what the piece is. Ask it to critique the frames like a picky expert in the
  field: a ranked list of problems, each with the frame and region. Do not give it your own
  opinion of the result; that anchors the review.
- Then take another full pass through step 3 using that list. You make the fixes yourself;
  the subagent only reviews.

## 5. Keep the pieces honest

- Do not install packages, assets or tools without asking (they can carry licences or cost).
- Restore test-owned state: stop Play Mode only if this run started it.
- Save the scene and assets you changed, and confirm the saved result with
  `/unity-verify-applied`.

## 6. Final render and report

- Make a sharp final capture at full resolution and quality (higher resolution, anti-aliasing
  and the target quality level). Leave time for it.
- Look over the final version too, the same way as in step 3. A final render can show
  problems the previews hid.
- Report: what you made, the creative calls you took, the evidence (image paths), **what is
  still weak**, and **what you could not check** (for example audio, a platform you could not
  run, input devices you could not simulate). Never turn an unchecked item into a success.
