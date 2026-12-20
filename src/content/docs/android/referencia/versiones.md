---
title: Versiones
description: Historial de versiones de KinesiaMotion para Android.
---

La versión actual es **0.19.0**. Repositorio: [kinesia-motion-android](https://github.com/elmaedesistemas/kinesia-motion-android). Fija una versión exacta en Gradle y revisa esta página antes de actualizar.

| Versión | Fecha | Cambios |
| --- | --- | --- |
| `0.19.0` | 2026-12-20 | **Sincinesias y cierre del ojo** en el módulo facial: `FaceRep.synkinesis` (`FaceSynkinesis`, `FaceRegion`, `FaceMovement.watches`), `FaceRep.eyeClosure` (`FaceEyeClosure`) y `summary(reps)`. Mismas reglas que iOS. |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, con vista lateral: `TimedUpAndGoTest` (`process`, `start`, `stop`, eventos `Ready`, `StoodUp`, `Finished`), `TimedUpAndGoResult` con `atFallRisk` (12 s o más, `TimedUpAndGoNorms.FALL_RISK_CUTOFF`) y `WalkingAid`. Mismas reglas que iOS. |
| `0.17.0` | 2026-12-19 | **La mejor repetición como puntos del cuerpo**, para verla en un avatar 3D: `RepMotion` (`RepMotion.JOINTS`, `Space.WORLD` o `Space.IMAGE`), `encoded()` y `RepMotion.decode` con el mismo JSON que iOS; `MotionSession.bestMotion` y `recordsMotion`. Sin video ni puntos de la cara. Igual que iOS 0.17.0. |
| `0.16.0` | 2026-12-17 | **Inversión y eversión de tobillo, acostado** (dieciséis ejercicios en total): `ankleInversionLying` y `ankleEversionLying` miden el antepié contra la línea de las rodillas, con el teléfono a los pies. Puntos de dedo gordo y dedo pequeño de RTMPose-s; `CameraPoseProvider(feet = true)` lo corre con ONNX Runtime 1.32.0 (el modelo se descarga al compilar). `Measure.Lift`, `RTMPoseFoot`, `needsFootDetector`. Un `when` sobre todos los `Joint` necesita los casos nuevos. Igual que iOS 0.16.0. |
| `0.15.0` | 2026-12-16 | **Tobillo acostado** (catorce ejercicios en total): `ankleDorsiflexionLying` y `anklePlantarflexionLying` miden la planta contra la pierna, con 0° = pie a 90° de la pierna, como con goniómetro. Puntos nuevos de talón y punta en `Joint` y `LandmarkRef`; `Measure.Closing` / `Measure.Opening` mide cuánto se alejan dos segmentos del ángulo recto. Un `when` sobre todos los `Joint` necesita los casos nuevos. Sin validar aún contra un goniómetro. |
| `0.14.0` | 2026-12-11 | **Evaluación de movimiento con puntaje:** `MovementTest` (sentadilla, sentadilla a una pierna y zancada) cuenta repeticiones y mide profundidad, rodilla hacia adentro, caída de la cadera y tronco; `MovementScoring` da partes de 0 a 100, el total, `overall` y `sideGap`. Cortes provisionales. Igual que iOS 0.14.0. |
| `0.13.0` | 2026-12-11 | **Lado a ejercitar en los ejercicios faciales:** `FaceEngine.countedSide` cuenta, empieza y termina cada repetición con el movimiento de ese lado; `null` = cualquier lado (como antes). Igual que iOS 0.13.0. |
| `0.12.0` | 2026-12-11 | **Intentos guiados en la prueba facial:** `FaceEngine.guide` (`FaceGuide`, 4 s mover y 3 s relajar) mide cada intento por tiempo, sin umbrales, y guarda el movimiento de cada lado aunque sea 0 o menos. `FaceRep.isStill` marca intentos sin movimiento; evento `AttemptStarted`. Igual que iOS 0.12.0. |
| `0.11.0` | 2026-12-11 | **Arreglos de una prueba en teléfono:** reglas de forma que ignoran articulaciones dudosas, hasta 35° de codo en hombro, `Rep.viewIssue` (`TURN_SIDEWAYS`, `FACE_CAMERA`) y `SetupCheck` solo con la extremidad medida. Igual que iOS 0.11.0. |
| `0.10.0` | 2026-12-09 | **Prueba de levantarse de la silla 30 s (CDC STEADI):** `ChairStandTest`, `ChairStandResult`, `ChairStandNorms` y `ReferenceSex`. Mismos umbrales que iOS 0.10.0. |
| `0.9.0` | 2026-12-07 | `FaceFrame.mesh` (los 478 puntos, para dibujar la máscara) y `FaceFrame.imageSize`; `FaceMesh` en kinesia-motion-camera con las conexiones de MediaPipe. |
| `0.8.0` | 2026-12-06 | **Resto de la hoja facial de parálisis de Bell:** `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` y `lipPress`. Igual que iOS 0.9.0. |
| `0.7.0` | 2026-12-06 | `CameraFaceProvider` llena `FaceFrame.isHandOverFace` con el Hand Landmarker de MediaPipe (modelo `hand_landmarker.task` dentro del AAR; `handModelAssetPath = null` lo apaga). |
| `0.6.0` | 2026-12-06 | Correcciones con un video de paciente: `lipPucker` contra la línea media, `noseWrinkle` contra la línea de los ojos, repeticiones con la mano (`FaceRep.assisted`) y `Face.axes(frame)`. Igual que iOS 0.8.0. |
| `0.5.0` | 2026-12-05 | **Movimientos faciales** (parálisis de Bell): `FaceFrame`, `FaceProvider`, `FaceLibrary`, `FaceEngine`, y `CameraFaceProvider` con el Face Landmarker de MediaPipe. Igual que iOS 0.7.0. |
| `0.4.1` | 2026-12-05 | Corrección: una repetición cuenta solo si las articulaciones se vieron; si no, `Rep.lostTracking`. Igual que iOS 0.6.1. |
| `0.4.0` | 2026-11-12 | **Cuatro ejercicios nuevos** (doce en total): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` y `trunkLateralFlexion`. Igual que iOS 0.6.0. |
| `0.3.0` | 2026-11-06 | **Elegir 2D o 3D:** `MotionSession(space = …)` y `RepEngine.space` (`IMAGE`, `WORLD` o automático). |
| `0.2.0` | 2026-11-06 | **Medición 3D:** `Pose.world` (`Point3`), `MeasureSpace`, `imageValue`/`worldValue`; `BlazePose.pose(worldLandmarks = …)`; `CameraPoseProvider` y `VideoPoseProvider` con `world = true`. Ver [Medición 3D](/android/guias/medicion-3d/). |
| `0.1.0` | 2026-10-25 | **Primera versión.** `kinesia-motion`: el motor en Kotlin puro, con 8 ejercicios, repeticiones, sostenidos, técnica, ubicación y medición inicial. `kinesia-motion-camera`: `CameraPoseProvider` (CameraX) y `VideoPoseProvider`, sobre MediaPipe Pose Landmarker. El módulo de cámara aún no se ha validado en dispositivos. |
