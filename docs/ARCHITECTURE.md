# Initial architecture

**Status:** proposed design, not implemented code.

## 1. Guiding constraints

- Android native application, Kotlin.
- CameraX first; Camera2 interop only when a concrete capability requires it.
- Offline-first operation.
- Local image processing by default.
- Calibration guidance must not depend directly on camera APIs.
- Baseline functionality must not require RAW, manual exposure, or a high-end phone.
- Every automated conclusion should carry a confidence or reliability state.

## 2. High-level modules

### App / Session UI
Owns navigation, session state, instructions, and user-facing results.

### Camera
Owns camera permission, camera selection, preview lifecycle, and frame delivery.

Initial direction:
- CameraX Preview for the live view.
- CameraX ImageAnalysis for frames supplied to analysis.
- Camera2 interop only for inspecting or requesting supported camera capabilities.

The camera layer must expose capability information without making unsupported controls mandatory.

### Screen detection
Finds the TV screen boundary or lets the user mark its corners manually. The first implementation may use manual marking if automatic detection proves unreliable.

### Pattern recognition
Identifies the current test pattern using robust, explainable visual features. It must tolerate a pattern being unavailable or altered by the display/source chain.

### Image analysis
Calculates observations from selected regions. Initial work should focus on stability, relative brightness relationships, clipping indicators, and obvious color casts—not absolute colorimetry.

### Calibration engine
A pure Kotlin module that receives structured observations and returns:
- supported findings,
- confidence/reliability,
- suggested user checks or adjustments,
- reasons why a conclusion may be unreliable.

It must not access CameraX classes or Android UI objects.

### Pattern catalog
Stores pattern definitions, identifiers, expected regions, instructions, and known limitations. Prefer local assets for the controlled test mode.

## 3. Data flow

1. A session selects a test.
2. The pattern catalog provides the expected pattern definition and instructions.
3. The user displays the pattern on the TV.
4. CameraX supplies frames.
5. Screen detection identifies the screen region.
6. Pattern recognition confirms whether the expected pattern is visible.
7. Image analysis evaluates the relevant regions and frame stability.
8. The calibration engine produces a cautious result.
9. The UI explains the result and lets the user repeat or compare.

If pattern recognition fails, the app should ask the user to confirm the pattern or switch to a visual instruction. It must not silently analyze the wrong pattern.

## 4. Camera constraints and reliability

A smartphone camera does not directly measure the TV's emitted signal. The observed frame is affected by both the display and the camera pipeline, including:

- automatic exposure and white balance,
- tone mapping, HDR behavior, and image processing,
- focus, noise reduction, and sharpening,
- reflections and ambient light,
- camera angle and screen viewing angle,
- display local dimming and picture processing,
- compression or color conversion in external pattern sources.

The app should:
- detect large frame-to-frame changes before using a sample;
- use a stable region away from screen edges when possible;
- guide the user to reduce reflections and avoid oblique angles;
- report when automatic camera behavior prevents a reliable conclusion;
- prefer relative comparisons over unsupported absolute measurements.

## 5. Pattern source strategy

### Local patterns
Preferred for controlled tests. The app should eventually provide a way to display patterns on the TV through a local web page or locally accessible assets, without requiring a cloud account.

### External sources
Streaming platforms may be convenient, but compression, HDR/SDR conversion, playback settings, and TV processing can change the signal. External patterns must be treated as a less controlled mode.

## 6. Initial package direction

The exact package names can be finalized when the Android project is created. A possible separation is:

- `app`: application entry point and UI.
- `camera`: CameraX integration and capability inspection.
- `screen`: TV boundary selection/detection.
- `patterns`: pattern catalog and recognition.
- `analysis`: frame sampling and image statistics.
- `calibration`: platform-independent interpretation and guidance.

Start as a small, single-module Android application if that makes the first milestone faster. Split into Gradle modules only when boundaries are stable and the split provides a real benefit.

## 7. First implementation milestone

Build only the smallest end-to-end camera experiment:

1. Create a compilable Android Studio project.
2. Request camera permission.
3. Show a rear-camera preview.
4. Bind preview and image analysis to the Android lifecycle.
5. Display basic camera/session status.
6. Confirm that frames arrive and are released correctly.
7. Test on the Samsung Galaxy A55.
8. Record compatibility limitations and test on a lower-end Android phone.

Do not add color correction, complex pattern recognition, RAW capture, backend services, or machine learning before this milestone works.

## 8. References

- [CameraX architecture — Android Developers](https://developer.android.com/media/camera/camerax/architecture)
- [CameraX preview — Android Developers](https://developer.android.com/media/camera/camerax/preview)
- [CameraX image analysis — Android Developers](https://developer.android.com/media/camera/camerax/analyze)

These are implementation references, not a commitment to a particular dependency version. Check current Android documentation when creating the Gradle project.
