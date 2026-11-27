# TV Calibrator

**A free Android assistant for guided TV picture setup, using a smartphone camera and test patterns.**

TV Calibrator aims to make better television picture settings accessible to everyday users. It will guide people through practical tests and explain which TV controls to adjust, without requiring a professional colorimeter or an expensive phone.

> **Project status: early planning**
>
> This repository currently documents the project direction and development plan. The Android application is not implemented yet. Camera-based results will be treated as estimates, not certified measurements.

## Goals

- Help users configure common TV picture settings through guided, understandable tests.
- Work with ordinary Android phones, including devices with limited camera controls.
- Provide useful visual guidance even when a phone cannot lock exposure or white balance.
- Keep essential functionality free, offline-first, and processed locally.
- Be transparent about uncertainty and the limits of smartphone cameras.
- Keep the calibration logic independent from the camera implementation.

## What it is — and what it is not

TV Calibrator is intended to be a **practical setup assistant**, not a professional display-measurement instrument.

A phone camera observes light after it has passed through the TV, the room, and the camera's own processing pipeline. Therefore, camera-derived results can be affected by automatic exposure, white balance, tone mapping, reflections, viewing angle, display processing, and the test-pattern source.

The app must not present approximate camera observations as laboratory-grade measurements. When the available evidence is insufficient, it should say so and offer a visual alternative.

## Planned user experience

1. The user chooses a guided TV setup session.
2. The app explains how to position the phone and prepare the room.
3. The TV displays a sequence of test patterns.
4. The phone camera provides a live view and, where possible, analyzes selected screen regions.
5. The app identifies the current pattern and checks whether the observation is stable enough to interpret.
6. The app explains possible adjustments and lets the user compare before and after.

The app should support both:
- **Local test patterns**, preferred when a controlled signal is important.
- **External pattern sources**, such as streaming video, with clear warnings about compression and signal-path limitations.

## Planned test patterns

- Black level and near-black visibility (PLUGE-style patterns).
- White level and highlight clipping.
- Grayscale and intermediate gray levels.
- Primary and secondary color fields.
- Gradients, banding, and posterization.
- Sharpness, resolution, and edge enhancement.
- Screen uniformity checks.

Not every test will be suitable for automatic camera analysis. Some will remain guided visual tests.

## Technical direction

The initial target is native Android development using **Kotlin** and **CameraX**.

Planned responsibilities:

- **Camera preview:** show the TV in the phone camera view.
- **Screen region detection:** locate the television screen and define a stable analysis region.
- **Pattern recognition:** identify which test pattern is currently displayed.
- **Image analysis:** calculate relative observations and confidence indicators.
- **Calibration guidance:** translate supported observations into clear, cautious adjustment instructions.
- **Test pattern delivery:** provide local patterns and instructions for external sources.

CameraX is the starting point for camera preview and image analysis. Camera2 interop may be used only where device capability inspection or advanced controls are necessary. Devices without manual camera controls must remain supported.

## Product principles

1. **Accessibility first:** no RAW capture, manual exposure, or expensive hardware as a baseline requirement.
2. **Honest results:** distinguish visual guidance, relative camera observations, and instrument-based measurements.
3. **Offline-first:** core tests and analysis should run on the device.
4. **Privacy by default:** camera frames should be processed locally; no account or cloud service is required for core use.
5. **No false precision:** do not recommend a numerical correction when the camera data cannot support it.
6. **Incremental development:** validate a small working flow before adding advanced color-science features.

## Development roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md) for the staged plan and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the initial technical design.

The first technical milestone is deliberately narrow:

- Open the rear camera with a live preview.
- Detect or let the user mark the TV screen region.
- Display a basic test-pattern sequence.
- Recognize a small set of patterns.
- Check frame stability and report when analysis is unreliable.

No automatic color correction or absolute color measurement is promised in this milestone.

## Current scope exclusions

The first version will not depend on:

- RAW/DNG capture.
- A specific phone model or camera sensor.
- A backend, user account, or cloud processing.
- Machine-learning models that require network access.
- External colorimeters or spectroradiometers.
- Spectral characterization of every supported phone.

These may be investigated later as optional enhancements, not prerequisites.

## Contributing

The project is in an early planning stage. Design discussions, reproducible test cases, documentation improvements, and compatibility reports will be useful as implementation begins.

Please do not assume that a proposed feature is already implemented. Check the roadmap and repository issues for current status.

## License

No license has been added yet. Until a license is selected and committed, the repository is not granting general permission to reuse, modify, or redistribute its code.

The project owner is evaluating a noncommercial license. Do not assume that public visibility means commercial reuse is permitted.

---

## Resumen en español

TV Calibrator busca ayudar a personas comunes a configurar la imagen de sus televisores mediante pruebas guiadas y, cuando sea posible, el análisis orientativo de la cámara de un teléfono Android.

No pretende sustituir un colorímetro ni ofrecer mediciones certificadas. Debe funcionar también en teléfonos modestos, sin exigir RAW ni controles manuales. La prioridad es ofrecer instrucciones útiles, reconocer cuándo los datos no son fiables y mantener el procesamiento local.

El proyecto está en etapa inicial de planificación. Consulta la hoja de ruta y la arquitectura para conocer los siguientes pasos.
