# Changelog

## 0.9.2 - 2026-12-25

- Default new illustration briefs to `raster_generation`. Choose `hybrid` for an editable derivative. Existing SVG maintenance and methodology builds remain available through their own commands.
- Add `--cartoon` to record the requested style and prompt for clear contours, flat fills and limited shading.
- Record requested and returned PNG dimensions. With `--require-exact-size`, keep a valid image on mismatch and fail both generation status and raster QA without retrying.
- Check execution evidence and the saved image hash. Accept a foreground alpha of 254 when the transparent background and clear margins pass.
- Use `--already-composed` to preview a finished figure without adding a second copy of the illustration. The default still places the asset in an empty slot.
- Check version agreement across the Skill, manifest and Claude plugin. Tests use offline fixtures and include no private artwork.

## 0.9.1 - 2026-11-25

- Add a figure-slot integration contract that separates generated illustration pixels from exact labels, anchors, and editable leader routes.
- Record connector geometry in a reusable placement plan and require review of the fully assembled figure at publication size and thumbnail scale.
- Add restrained route-selection and refusal-handling guidance; preserve the active image route and never retry a refusal as a bypass.
- Carry the image-model-first requirement for new or revised illustration artwork into the public entrypoint.
- No image request or private project asset was added to this release; package and documentation checks cover the new template.

## 0.9.0 - 2026-11-23

- Fix the native CI Python 3.9 runner failure by pinning Ubuntu 22.04 and updating Actions to Node 24-compatible releases.
- Add a structured raster art-direction plan with per-candidate composition, rendering language, silhouette, lighting/material, signature detail, and design intent.
- Require pairwise-distinct direction cards before aesthetic exploration prompts are written; each candidate remains one explicit image request through the existing backend.
- Require the visual review to compare every planned candidate pair and add a surface/light craft criterion alongside hierarchy, silhouette, palette, composition, and destination fit.
- Document transferable methods from design and scientific-illustration skills without importing their backends, webpage conventions, or abstract-graphic-abstract layouts.
- No image request was executed for this update; aesthetic judgement remains attributed and subjective.

## 0.8.0 - 2026-11-23

- Document the Mac/Linux server path for installing or updating the complete Skill package and its local scripts.
- Explain how the image adapter reuses the server's active Codex relay profile and matching credential, with a no-generation route/model probe and no credential copying.
- Connect the existing generation, transparency QA, aesthetic review, and PDF embedding tools into one reproducible asset-to-multipage-PDF workflow.
- No provider, endpoint, credential, private figure, or paid image-generation result is added. This revision did not run on a remote server or issue an image-generation request.

## 0.7.0 - 2026-11-09

- Close the review-to-delivery loop with optional local PDF assembly: place the approved transparent PNG and exact native label in a copy of the original figure.
- Reopen the serialized result and verify all original text/vector drawings, page geometry and pixels outside declared overlay/label regions before writing deliverables. Save source/output fingerprints, alpha and effective-resolution evidence.
- Refuse rotated target pages, invalid rectangles, opaque or invisible assets, nonempty outputs and unsupported text rather than guessing or overwriting.
- Preserve the original vector figure; the inserted PNG remains raster. Inspect the final actual slot and whole figure independently of structural checks.
- Add six synthetic PDF regressions and run them in CI with the optional pinned dependency. Real private-figure replay remains outside the distributable package.
- Document reproducible local value/color refinement with honest provenance when a new image request fails; no provider fallback is added.

## 0.6.1 - 2026-11-09

- Fix candidate and placement previews stretching non-square scientific objects. Preserve aspect ratio, center within the canvas/slot and record actual rendered bounds.
- Apply aesthetic gates to the explicit background/composition: opaque images do not claim alpha; process chains and icon composites do not require a single isolated anchor. Transparent scene requirements remain enforced.
- Reject missing, null or non-boolean exact-text declarations rather than silently accepting an incomplete manifest.
- Add actual-CLI regressions for aspect fitting and contract applicability; no provider/API changes.

## 0.6.0 - 2026-11-09

- Publish the previously validated generated-raster workflow alongside editable native SVG, with scene-centered composition and explicit behavior contracts.
- Separate genuinely different design exploration from selected-base refinement; bind the base file and assess each requested edit at the actual destination size.
- Add standalone single-image review for visual appeal, craft and scientific/destination fit. Keep is a valid outcome; record localized actions and strengths without claiming objective beauty.
- Preserve source/preview hashes and reject pending or incomplete review records. Keep alpha and generation evidence separate from attributed visual judgments.
- Support the already-configured image source's restricted User-Agent compatibility header without changing credentials, model or billing route.
- Real local person/instrument reviews exposed and fixed a non-square audit-preview distortion. Public examples retain their original artwork.

## Unreleased — visual selection

User feedback showed that technically valid images could remain unattractive. Appearance-focused requests now compare real candidates in the destination slot, permit expressive art styles, and record a separately attributed visual review. Added review-record validation, hash binding, preview generation, and regression checks. Agent opinions are not presented as human acceptance or scientific certification.

## 0.5.1 - 2026-10-19

- Prepare the first public GitHub distribution with a source install command, pinned direct Python dependencies and a clone-to-first-render walkthrough.
- Add a reproducible reference/destination color example using only original bundled vectors, plus a native-output CI workflow.
- Include optional Claude Code marketplace metadata and retain explicit cross-runtime evidence limits.
- Keep the README method preview readable in dark themes with a separate reproducible white display background; individual SVG/PNG files retain transparency.
- Remove the locally used relay hostname from public historical reports; retain operation outcomes and note the redaction.
- Preserve existing native vectors, image routing, method tools and scientific examples.

## 0.5.0 - 2026-10-19

- Separate reference-author inspiration, manuscript colors, the actual target figure, and explicit semantic rules in a shared color-context workflow.
- Add local literal SVG/raster color inspection and checks for source snapshots, role decisions, locked colors, tagged paints, inline-style overrides, and declared numerical contrast.
- Record exact versus approximate or derived colors and inspect both isolated assets and placement proofs.
- Add focused failure tests for the new helper; preserve existing image routing, vector tools, and accepted fixtures.

## 0.4.2 - 2026-10-19

- Preserve the full requested assembly and track each output in multi-asset revisions, including insets, markers, and authorized callouts.
- Use manuscript palette context and element-to-color meanings; distinguish author-supplied rules, exact vector colors, screenshot estimates, and derived tones.
- Honor requested typography-to-icon balance while retaining an explicit final-size assumption and a placement review.
- Documentation and template refinement only; scripts, image routing, and accepted examples are unchanged.

## 0.4.1 - 2026-10-19

- Refine methodology guidance for fitting an existing figure slot: estimate its aspect, reuse its heading, calculate final label size, and inspect a separate placement proof.
- Clarify that arbitrary authored SVGs need their own print-size review; the semantic checker does not enforce rendered font sizes.
- Explain how a compact dependency overview can abbreviate operations while retaining input provenance and distinguishing illustrative score shading from evidence.
- Document the actual `colors` palette-file schema and verify new custom palettes through a separate recolor round trip.
- Documentation and template update only; vector scripts, image routing, and accepted fixtures are unchanged. Private working examples stay outside the distributable package.

## 0.4.0 - 2026-10-19

- Build a native methodology base SVG and actual alpha PNG directly from an explicit semantic layout, with palette roles, editable labels, and typed connector symbols.
- Enforce declared node/label budgets and minimum print size. Refuse unsupported layouts and implicit overwrite; commit completed local artifacts only after successful checks.
- Verify local source-extract hashes and locator/quotation containment. Keep metadata-only checks distinct from verified text and scientific interpretation.
- Give converging edges separate ports and reject outside routes that would pass through another node.
- Add a real primary-paper example from selected DESeq2 passages, with attribution, a source map, and reproducible output. Preserve the original model's raw-count input semantics.
- Preserve official/relay routing and existing accepted fixtures. No new paid image generation was used for this update.

## 0.3.0 - 2026-10-19

- Add methodology mode alongside isolated illustrations: supplied papers or preliminary ideas become bounded principle/process schematics.
- Resolve figure purpose, scope, content budget, physical size, editable labels, branches, and controls before drawing.
- Map substantive nodes and typed relationships to inspected evidence or an explicit proposed idea; distinguish adaptations and unresolved details.
- Add a local semantic/source consistency checker, meaningful failure tests, an optional user brief template, and a transparent proposed-workflow fixture.
- Keep exact text and relations in native SVG; use image exploration only when requested or useful for complex illustrative components.
- Preserve existing vector fixtures and official/relay image routing. No new paid generation is required for this update.

## 0.2.0 - 2026-10-19

- Select the active Codex official or configured relay image source. A failed OAuth-only check no longer stands in for relay diagnosis.
- Add a self-contained Images adapter with config/profile parsing, in-memory credentials, model probing, one-request execution, and verified PNG output. Credentials are bound to the selected origin; OAuth tokens never go to relays.
- Separate configuration, model-list access, actual generation, and alpha-transparency evidence. One relay generation succeeded; official live execution and relay edits remain untested.
- Prefer native SVG when it already meets the brief; use image exploration for complex form or an explicit generation request.
- Show the actual individual transparent PNG in the handoff; display boards are optional.

## 0.1.1 - 2026-10-19

Local preview refinement requested for an English skill and name.

- Rename the display surface to **Daxuan Scientific Assets**; keep the invocation `daxuan-science-assets` stable.
- Translate instructions, README, references, metadata, example briefs, prompts, and active reports into English.
- Match the user's conversation language instead of imposing Chinese.
- Show an executable first preview and reproduce the English gallery/animation from real SVG fixtures.
- Keep native SVGs, individual PNGs, palette values, group IDs, CLI interfaces, and provider behavior unchanged.
- Record frozen-baseline preservation checks and independent editorial findings separately from model performance.

Live image generation, editor application imports, and human blind review remain unverified. No public release was made.

## 0.1.0 - 2026-10-19

Initial local implementation: native SVG contract, palette-role recoloring, structure and alpha checks, three original vector examples, and optional Codex reference adapter.
