---
title: Releases
description: KinesiaMotion for Android release history.
---

The current release is **0.19.0**. Repository: [kinesia-motion-android](https://github.com/elmaedesistemas/kinesia-motion-android). Pin an exact version in Gradle and check this page before updating.

| Version | Date | Changes |
| --- | --- | --- |
| `0.19.0` | 2026-12-20 | **Synkinesis and eye closure** in the face module: `FaceRep.synkinesis` (`FaceSynkinesis`, `FaceRegion`, `FaceMovement.watches`), `FaceRep.eyeClosure` (`FaceEyeClosure`) and `summary(reps)`. Same rules as iOS. |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, seen from the side: `TimedUpAndGoTest` (`process`, `start`, `stop`, events `Ready`, `StoodUp`, `Finished`), `TimedUpAndGoResult` with `atFallRisk` (12 s or more, `TimedUpAndGoNorms.FALL_RISK_CUTOFF`) and `WalkingAid`. Same rules as iOS. |
| `0.17.0` | 2026-12-19 | **The best repetition as body points**, to play it back on a 3D avatar: `RepMotion` (`RepMotion.JOINTS`, `Space.WORLD` or `Space.IMAGE`), `encoded()` and `RepMotion.decode` with the same JSON as iOS; `MotionSession.bestMotion` and `recordsMotion`. No video and no face points. Same as iOS 0.17.0. |
| `0.16.0` | 2026-12-17 | **Ankle inversion and eversion, lying down** (sixteen exercises in all): `ankleInversionLying` and `ankleEversionLying` measure the forefoot against the line of the knees, with the phone at the feet. Big and small toe points from RTMPose-s; `CameraPoseProvider(feet = true)` runs it with ONNX Runtime 1.32.0 (the model downloads at build time). `Measure.Lift`, `RTMPoseFoot`, `needsFootDetector`. A `when` over every `Joint` needs the new cases. Same as iOS 0.16.0. |
| `0.15.0` | 2026-12-16 | **Ankle lying down** (fourteen exercises in all): `ankleDorsiflexionLying` and `anklePlantarflexionLying` measure the sole against the shin, 0° when square, as with a goniometer. New heel and toe points in `Joint` and `LandmarkRef`; `Measure.Closing` / `Measure.Opening` read how far two segments are from a right angle. A `when` over every `Joint` needs the new cases. Not validated against a goniometer yet. |
| `0.14.0` | 2026-12-11 | **Scored movement assessment:** `MovementTest` (squat, single-leg squat and lunge) counts reps and measures depth, knee toward the midline, pelvic drop and trunk; `MovementScoring` gives 0–100 parts, the total, `overall` and `sideGap`. Provisional marks. Same as iOS 0.14.0. |
| `0.13.0` | 2026-12-11 | **Side to train in the facial exercises:** `FaceEngine.countedSide` starts, ends and counts each rep by that side's movement; `null` = either side (as before). Same as iOS 0.13.0. |
| `0.12.0` | 2026-12-11 | **Guided attempts in the facial test:** `FaceEngine.guide` (`FaceGuide`, move 4 s, relax 3 s) measures each attempt by time, without thresholds, and keeps each side's movement even when it is 0 or below. `FaceRep.isStill` marks still attempts; `AttemptStarted` event. Same as iOS 0.12.0. |
| `0.11.0` | 2026-12-11 | **Fixes from a phone test:** form rules skip unsure joints, shoulder takes up to 35° of elbow bend, `Rep.viewIssue` (`TURN_SIDEWAYS`, `FACE_CAMERA`) and `SetupCheck` on the measured limb only. Same as iOS 0.11.0. |
| `0.10.0` | 2026-12-09 | **30-second chair stand test (CDC STEADI):** `ChairStandTest`, `ChairStandResult`, `ChairStandNorms` and `ReferenceSex`. Same thresholds as iOS 0.10.0. |
| `0.9.0` | 2026-12-07 | `FaceFrame.mesh` (all 478 points, to draw the mask) and `FaceFrame.imageSize`; `FaceMesh` in kinesia-motion-camera with MediaPipe's connections. |
| `0.8.0` | 2026-12-06 | **The rest of the Bell's palsy home sheet:** `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` and `lipPress`. Same as iOS 0.9.0. |
| `0.7.0` | 2026-12-06 | `CameraFaceProvider` fills `FaceFrame.isHandOverFace` with MediaPipe's Hand Landmarker (`hand_landmarker.task` model in the AAR; `handModelAssetPath = null` turns it off). |
| `0.6.0` | 2026-12-06 | Fixes from a patient video: `lipPucker` against the midline, `noseWrinkle` against the eye line, hand-assisted reps (`FaceRep.assisted`) and `Face.axes(frame)`. Same as iOS 0.8.0. |
| `0.5.0` | 2026-12-05 | **Facial movements** (Bell's palsy): `FaceFrame`, `FaceProvider`, `FaceLibrary`, `FaceEngine`, and `CameraFaceProvider` with MediaPipe's Face Landmarker. Same as iOS 0.7.0. |
| `0.4.1` | 2026-12-05 | Fix: a rep counts only if its joints were in view; otherwise `Rep.lostTracking`. Same as iOS 0.6.1. |
| `0.4.0` | 2026-11-12 | **Four new exercises** (twelve in all): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` and `trunkLateralFlexion`. Same as iOS 0.6.0. |
| `0.3.0` | 2026-11-06 | **Choose 2D or 3D:** `MotionSession(space = …)` and `RepEngine.space` (`IMAGE`, `WORLD` or automatic). |
| `0.2.0` | 2026-11-06 | **3D measurement:** `Pose.world` (`Point3`), `MeasureSpace`, `imageValue`/`worldValue`; `BlazePose.pose(worldLandmarks = …)`; `CameraPoseProvider` and `VideoPoseProvider` with `world = true`. See [3D measurement](/en/android/guias/medicion-3d/). |
| `0.1.0` | 2026-10-25 | **First release.** `kinesia-motion`: the engine in pure Kotlin, with 8 exercises, reps, holds, form, placement and baseline measurement. `kinesia-motion-camera`: `CameraPoseProvider` (CameraX) and `VideoPoseProvider`, on MediaPipe Pose Landmarker. The camera module hasn't been validated on devices yet. |
