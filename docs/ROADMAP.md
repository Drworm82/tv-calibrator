# Development roadmap

**Status:** planning. Items below are targets, not completed features.

## Phase 0 — Project foundation

- [x] Create the private GitHub repository.
- [x] Document product goals and constraints.
- [x] Document the initial architecture.
- [x] Define the first technical milestone.
- [ ] Create the Android Studio project and confirm it builds.
- [ ] Add build instructions and supported Android baseline.
- [ ] Add a minimal contribution and issue-reporting guide.

## Phase 1 — Camera proof of concept

Goal: prove that the app can continuously display and analyze camera frames on ordinary Android phones.

- [ ] Request and handle camera permission.
- [ ] Show rear-camera live preview using CameraX.
- [ ] Bind camera use cases to the Android lifecycle.
- [ ] Add a basic ImageAnalysis pipeline.
- [ ] Release every analyzed frame correctly.
- [ ] Show camera and frame-processing status.
- [ ] Inspect available camera capabilities without requiring advanced features.
- [ ] Test on Samsung Galaxy A55.
- [ ] Test on at least one lower-end Android phone.

**Exit criteria:** stable preview and frame delivery without repeated stalls or crashes on the test devices.

## Phase 2 — TV screen framing

- [ ] Add instructions for phone placement and room lighting.
- [ ] Allow the user to mark the four TV screen corners.
- [ ] Keep analysis inside the selected screen region.
- [ ] Detect obvious movement, glare, and unstable framing.
- [ ] Provide a clear retry path when framing is unsuitable.

Automatic screen-boundary detection is optional for this phase; manual corner selection is an acceptable first implementation.

## Phase 3 — Test-pattern session

- [ ] Define a versioned pattern catalog.
- [ ] Add a small local pattern set.
- [ ] Add a guided pattern sequence.
- [ ] Recognize a small initial set of patterns.
- [ ] Let the user confirm the displayed pattern if automatic recognition is uncertain.
- [ ] Document limitations of external/streaming pattern sources.

Initial patterns:
- [ ] Black and near-black.
- [ ] White and near-white.
- [ ] Grayscale.
- [ ] Primary and secondary colors.
- [ ] Sharpness / edge pattern.

## Phase 4 — Reliable relative observations

- [ ] Measure frame stability.
- [ ] Compare relative brightness across selected regions.
- [ ] Detect obvious clipping indicators where supported.
- [ ] Detect obvious color imbalance only when the observation is sufficiently stable.
- [ ] Track confidence and reasons for uncertainty.
- [ ] Compare before/after observations within the same session.

No absolute color accuracy claims in this phase.

## Phase 5 — Guided TV adjustments

- [ ] Add plain-language explanations for common TV controls.
- [ ] Guide black-level and white-level visual checks.
- [ ] Guide sharpness and overscan checks.
- [ ] Guide picture mode and color-temperature selection.
- [ ] Explain when a test is visual rather than camera-measured.
- [ ] Keep user decisions reversible and explain how to restore prior settings.

## Phase 6 — Compatibility and refinement

- [ ] Test different Android versions and manufacturers.
- [ ] Test different TV technologies and picture modes.
- [ ] Improve accessibility and localization.
- [ ] Optimize processing for lower-end devices.
- [ ] Add exportable, privacy-preserving diagnostic reports only if useful.
- [ ] Publish limitations and reproducible test procedures.

## Later / optional research

These are explicitly out of scope for the first usable version:

- RAW/DNG-based analysis.
- Camera-specific radiometric or spectral characterization.
- External colorimeter integration.
- Advanced color correction matrices.
- Cloud accounts, synchronization, or remote processing.
- Machine-learning-based analysis that is not needed for the core workflow.

Any advanced capability must remain optional and must not make the basic guided experience unavailable on modest phones.
