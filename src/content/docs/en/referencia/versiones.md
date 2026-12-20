---
title: Releases
description: KinesiaMotion release history for iOS.
next: false
---

The current stable release is **0.19.0**. Repository: [kinesia-motion-ios](https://github.com/elmaedesistemas/kinesia-motion-ios). Pin an exact version in your `Package.swift` and check this page before updating.

| Version | Date | Changes |
| --- | --- | --- |
| `0.19.0` | 2026-12-20 | **Synkinesis and eye closure** in the face module: `FaceRep.synkinesis` (`FaceSynkinesis`) measures, near each movement's peak, how much the eye closed (during the nose and mouth movements) or the mouth corner moved (during the brow and eye ones) on each side, graded 0–3 like the Sunnybrook scale, only on the side that didn't move more in the movement itself; blinks don't count. `FaceRep.eyeClosure` (`FaceEyeClosure`) gives how far each eye closed (0–100%) and `incomplete`. `summary(of:)` sums up each movement. Provisional cutoffs. |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, seen from the side like the chair stand test: `TimedUpAndGoTest` is ready once the person sits still, `start` on "go" starts the clock, and it ends by itself when they sit down again after at least 2 s standing (they may leave the frame while walking) or after 120 s; `stop` ends it by hand. `TimedUpAndGoResult` gives the total, rise and sit times, and `atFallRisk` (12 s or more, `TimedUpAndGoNorms`). `WalkingAid` (none, cane, walker). |
| `0.17.0` | 2026-12-19 | **The best repetition as body points**, to play it back on a 3D avatar: `RepMotion` keeps 18 joints per frame (`RepMotion.joints`) with the time and the measured value, in 3D (`.world`, meters) or in the image (`.image`, image heights with y up) when the phone gave no 3D. `encoded()` writes compact JSON (10–40 KB), the same as Android. `MotionSession.bestMotion` keeps the clean rep with the highest peak; `recordsMotion = false` keeps nothing. No video and no face points. |
| `0.16.0` | 2026-12-17 | **Ankle inversion and eversion, lying down** (sixteen exercises in all): `ankleInversionLying` and `ankleEversionLying` measure the forefoot (small toe → big toe) against the line of the knees, with the phone at the feet; 0° = forefoot level with the knees. New big and small toe points in `Joint` and `LandmarkRef`, from RTMPose-s (Halpe, 26 points); `RTMPoseFoot` crops the legs and decodes its output, the app runs the model. `Measure.lift`; `ExerciseDefinition.needsFootDetector`. A `switch` over every `Joint` needs the new cases. Provisional targets; not validated against a goniometer yet. |
| `0.15.0` | 2026-12-16 | **Ankle lying down** (fourteen exercises in all): `ankleDorsiflexionLying` and `anklePlantarflexionLying` measure the sole against the shin, 0° when square, as with a goniometer. New heel and toe points in `Joint` and `LandmarkRef`; `Measure.closing` / `Measure.opening` read how far two segments are from a right angle. A `switch` over every `Joint` needs the new cases. Not validated against a goniometer yet. |
| `0.14.0` | 2026-12-11 | **Scored movement assessment:** `MovementTest` (squat and single-leg squat from the front, lunge from the side) learns the standing posture, counts the reps and keeps each rep's worst moment: depth, knee toward the midline, pelvic drop and trunk lean. `MovementScoring` gives 0–100 parts, a weighted total, `overall` and the `sideGap` between legs. The marks are provisional. |
| `0.13.0` | 2026-12-11 | **Side to train in the facial exercises:** `FaceEngine.countedSide` starts, ends and counts each rep by that side's movement, so the healthy side moving alone doesn't count. `nil` = either side (as before). Guided attempts ignore it. |
| `0.12.0` | 2026-12-11 | **Guided attempts in the facial test:** `FaceEngine.guide` (`FaceGuide`) measures each attempt by time, without thresholds, and keeps each side's movement even when it is 0 or below. `FaceRep.isStill` marks attempts where neither side moved; `.attemptStarted` event. |
| `0.11.0` | 2026-12-11 | **Fixes from a phone test:** form rules skip frames where the detector isn't sure of their joints (`RepEngine.clearConfidence`); shoulder takes up to 35° of elbow bend; `Rep.viewIssue` rejects reps done facing the wrong way (`RepEngine.viewIssue`, `wrongViewTolerance`); `SetupCheck` judges distance and edges on the measured limb only. |
| `0.10.0` | 2026-12-09 | **30-second chair stand test (CDC STEADI):** `ChairStandTest` counts full stands in side view (thigh and knee); `ChairStandResult`; `ChairStandNorms` and `ReferenceSex` with CDC cutoffs by age (60–94) and sex. |
| `0.9.0` | 2026-12-06 | **The rest of the Bell's palsy home sheet:** `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` and `lipPress` movements (provisional thresholds). `FaceLibrary.all` lists the 11 movements in session order. |
| `0.8.0` | 2026-12-06 | Fixes from a patient video: `lipPucker` reads against the midline (`towardMidline`) and `noseWrinkle` against the eye line (`towardEyeLine`), with higher thresholds. `FaceFrame.isHandOverFace`, `FaceRep.assisted` and `.handOverFaceChanged` for hand-assisted reps. `Face.axes(in:)`. |
| `0.7.0` | 2026-12-05 | **Facial movements** (Bell's palsy): `FaceFrame`, `FaceProvider`, `FaceLibrary` with the five Sunnybrook movements, and `FaceEngine`, which learns rest, measures each side and reports a `FaceRep` with the symmetry and the weaker side. Skips frames with the head turned. |
| `0.6.1` | 2026-12-05 | Fix: a rep counts only if its joints were in view (`minimumFramesPerRep`, `maximumGap`, `minimumClearShare`, `clearConfidence`). Otherwise it is rejected with `Rep.lostTracking`. |
| `0.6.0` | 2026-11-12 | **Four new exercises** (twelve in all): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` and `trunkLateralFlexion`. `kinesia-validate` accepts them. |
| `0.5.4` | 2026-11-07 | Fix: 3D joints take their side from Vision's names, and with 3D the camera captures at 720p so the person isn't lost. |
| `0.5.3` | 2026-11-06 | Fix: 3D runs on the un-mirrored image (Vision's 3D model fails on the mirrored front camera) and switches itself off if it keeps failing. |
| `0.5.2` | 2026-11-06 | Fix: Vision's 3D body pose failed on every camera frame; it now gets BGRA frames. |
| `0.5.1` | 2026-11-06 | Fix: with the front camera, the active arm's 3D points were dropped and the measure stayed in 2D. The Xcode console says whether 3D points arrive (category `vision3d`). |
| `0.5.0` | 2026-11-06 | **Choose 2D or 3D:** `MotionSession(space:)` and `RepEngine.space` (`.image`, `.world` or automatic). |
| `0.4.0` | 2026-11-06 | **3D measurement:** `Pose.world`, `MeasureSpace`, `imageValue`/`worldValue`; `VisionPoseProvider` and `VideoPoseProvider` with `world: true`; `kinesia-validate` compares 2D and 3D. See [3D measurement](/en/guias/medicion-3d/). |
| `0.3.0` | 2026-10-25 | **`kinesia-validate`**: a tool to compare angles with a goniometer from videos and a CSV. No API changes. |
| `0.2.0` | 2026-10-24 | **`VideoPoseProvider`**: poses from a video file (`.mov`, `.mp4`) with the same detector as the camera, on iOS and macOS; `readAll()` returns every pose. |
| `0.1.0` | 2026-10-24 | **First stable release.** Same code as `0.1.0-alpha.9`, plus `CHANGELOG.md`. Accuracy against a goniometer (target ±5°) is validated in the pilot. |
| `0.1.0-alpha.9` | 2026-10-17 | **Measurement quality:** `SetupCheck` and `SetupIssue`, `.setupChanged` event; per-rep metrics (`riseDuration`, `returnDuration`, `peakVelocity`, `confidence`) and `peakSpread`; confidence in the snapshot. |
| `0.1.0-alpha.8` | 2026-10-17 | `Pose` carries per-joint confidence. Fix: real-time `RecordedPoseProvider` waited three times too long. |
| `0.1.0-alpha.7` | 2026-10-17 | Hold exercises (`.hold`, `.holdStarted`, `holdProgress`). New in the catalog: shoulder, hip, ankle and neck. |
| `0.1.0-alpha.6` | 2026-10-17 | The SDK is renamed **KinesiaMotion** (formerly KinetiaMotion). |
| `0.1.0-alpha.5` | 2026-10-04 | `Pose.imageSize` and `MotionSession.peaks`. |
| `0.1.0-alpha.3` / `alpha.4` | 2026-10-04 | Camera module with `VisionPoseProvider`. |
| `0.1.0-alpha.2` | 2026-10-04 | Baseline measurement (`startBaseline`). |
| `0.1.0-alpha.1` | 2026-10-04 | First release: geometry, measures, exercises, `RepEngine` and `MotionSession` with snapshot, events and visibility. |
