---
title: Versiones
description: Historial de versiones de KinesiaMotion para iOS.
next: false
---

La versión estable actual es **0.18.0**. Repositorio: [kinesia-motion-ios](https://github.com/elmaedesistemas/kinesia-motion-ios). Fija una versión exacta en tu `Package.swift` y revisa esta página antes de actualizar.

| Versión | Fecha | Cambios |
| --- | --- | --- |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, con vista lateral como la prueba de la silla: `TimedUpAndGoTest` está lista cuando la persona se sienta quieta, `start` en el «ya» arranca el reloj y termina sola al sentarse de nuevo tras al menos 2 s de pie (puede salir de la imagen al caminar) o a los 120 s; `stop` la termina a mano. `TimedUpAndGoResult` da el tiempo total, el de levantarse y el de sentarse, y `atFallRisk` (12 s o más, `TimedUpAndGoNorms`). `WalkingAid` (ninguna, bastón, andadera). |
| `0.17.0` | 2026-12-19 | **La mejor repetición como puntos del cuerpo**, para verla en un avatar 3D: `RepMotion` guarda 18 articulaciones por cuadro (`RepMotion.joints`) con el tiempo y el valor medido, en 3D (`.world`, metros) o en la imagen (`.image`, alturas de imagen con y hacia arriba) si el teléfono no dio 3D. `encoded()` escribe un JSON compacto (10–40 KB) igual al de Android. `MotionSession.bestMotion` guarda la repetición limpia con el pico más alto; `recordsMotion = false` no guarda nada. Sin video ni puntos de la cara. |
| `0.16.0` | 2026-12-17 | **Inversión y eversión de tobillo, acostado** (dieciséis ejercicios en total): `ankleInversionLying` y `ankleEversionLying` miden el antepié (dedo pequeño → dedo gordo) contra la línea de las rodillas, con el teléfono a los pies; 0° = antepié al nivel de las rodillas. Puntos nuevos de dedo gordo y dedo pequeño en `Joint` y `LandmarkRef`, que da RTMPose-s (Halpe, 26 puntos); `RTMPoseFoot` recorta las piernas y decodifica su salida, la app corre el modelo. `Measure.lift`; `ExerciseDefinition.needsFootDetector`. Un `switch` sobre todos los `Joint` necesita los casos nuevos. Metas provisionales; sin validar aún contra un goniómetro. |
| `0.15.0` | 2026-12-16 | **Tobillo acostado** (catorce ejercicios en total): `ankleDorsiflexionLying` y `anklePlantarflexionLying` miden la planta contra la pierna, con 0° = pie a 90° de la pierna, como con goniómetro. Puntos nuevos de talón y punta en `Joint` y `LandmarkRef`; `Measure.closing` / `Measure.opening` mide cuánto se alejan dos segmentos del ángulo recto. Un `switch` sobre todos los `Joint` necesita los casos nuevos. Sin validar aún contra un goniómetro. |
| `0.14.0` | 2026-12-11 | **Evaluación de movimiento con puntaje:** `MovementTest` (sentadilla y sentadilla a una pierna de frente, zancada de lado) aprende la postura de pie, cuenta las repeticiones y guarda el peor momento de cada una: profundidad, rodilla hacia adentro, caída de la cadera e inclinación del tronco. `MovementScoring` da partes de 0 a 100, un total ponderado, `overall` y `sideGap` entre piernas. Los cortes son provisionales. |
| `0.13.0` | 2026-12-11 | **Lado a ejercitar en los ejercicios faciales:** `FaceEngine.countedSide` cuenta, empieza y termina cada repetición con el movimiento de ese lado, así el lado sano moviéndose solo no cuenta. `nil` = cualquier lado (como antes). Los intentos guiados lo ignoran. |
| `0.12.0` | 2026-12-11 | **Intentos guiados en la prueba facial:** `FaceEngine.guide` (`FaceGuide`) mide cada intento por tiempo, sin umbrales, y guarda el movimiento de cada lado aunque sea 0 o menos. `FaceRep.isStill` marca los intentos donde ningún lado se movió; evento `.attemptStarted`. |
| `0.11.0` | 2026-12-11 | **Arreglos de una prueba en teléfono:** las reglas de forma ignoran fotogramas donde el detector duda de sus articulaciones (`RepEngine.clearConfidence`); hombro acepta hasta 35° de codo doblado; `Rep.viewIssue` rechaza repeticiones hechas en la orientación equivocada (`RepEngine.viewIssue`, `wrongViewTolerance`); `SetupCheck` juzga distancia y bordes solo con la extremidad medida. |
| `0.10.0` | 2026-12-09 | **Prueba de levantarse de la silla 30 s (CDC STEADI):** `ChairStandTest` cuenta levantadas completas con vista lateral (muslo y rodilla); `ChairStandResult`; `ChairStandNorms` y `ReferenceSex` con los cortes del CDC por edad (60–94) y sexo. |
| `0.9.0` | 2026-12-06 | **Resto de la hoja facial de parálisis de Bell:** movimientos `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` y `lipPress` (umbrales provisionales). `FaceLibrary.all` lista los 11 movimientos en orden de sesión. |
| `0.8.0` | 2026-12-06 | Correcciones con un video de paciente: `lipPucker` mide contra la línea media (`towardMidline`) y `noseWrinkle` contra la línea de los ojos (`towardEyeLine`), con umbrales más altos. `FaceFrame.isHandOverFace`, `FaceRep.assisted` y `.handOverFaceChanged` para repeticiones con ayuda de la mano. `Face.axes(in:)`. |
| `0.7.0` | 2026-12-05 | **Movimientos faciales** (parálisis de Bell): `FaceFrame`, `FaceProvider`, `FaceLibrary` con los cinco movimientos de Sunnybrook y `FaceEngine`, que aprende el reposo, mide cada lado y reporta `FaceRep` con la simetría y el lado más débil. Salta fotogramas con la cabeza girada. |
| `0.6.1` | 2026-12-05 | Corrección: una repetición cuenta solo si las articulaciones se vieron (`minimumFramesPerRep`, `maximumGap`, `minimumClearShare`, `clearConfidence`). Si no, se rechaza con `Rep.lostTracking`. |
| `0.6.0` | 2026-11-12 | **Cuatro ejercicios nuevos** (doce en total): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` y `trunkLateralFlexion`. `kinesia-validate` los acepta. |
| `0.5.4` | 2026-11-07 | Corrección: las articulaciones 3D toman su lado del nombre de Vision, y con 3D la cámara captura a 720p para no perder a la persona. |
| `0.5.3` | 2026-11-06 | Corrección: el 3D corre sobre la imagen sin espejo (el modelo 3D de Vision falla con la cámara frontal en espejo) y se apaga solo si falla seguido. |
| `0.5.2` | 2026-11-06 | Corrección: el modelo 3D de Vision fallaba en cada fotograma de la cámara; ahora recibe imágenes BGRA. |
| `0.5.1` | 2026-11-06 | Corrección: con la cámara frontal, los puntos 3D del brazo activo se descartaban y la medida seguía en 2D. La consola de Xcode indica si llegan los puntos 3D (categoría `vision3d`). |
| `0.5.0` | 2026-11-06 | **Elegir 2D o 3D:** `MotionSession(space:)` y `RepEngine.space` (`.image`, `.world` o automático). |
| `0.4.0` | 2026-11-06 | **Medición 3D:** `Pose.world`, `MeasureSpace`, `imageValue`/`worldValue`; `VisionPoseProvider` y `VideoPoseProvider` con `world: true`; `kinesia-validate` compara 2D y 3D. Ver [Medición 3D](/guias/medicion-3d/). |
| `0.3.0` | 2026-10-25 | **`kinesia-validate`**: herramienta para comparar los ángulos con un goniómetro a partir de videos y un CSV. Sin cambios en la API. |
| `0.2.0` | 2026-10-24 | **`VideoPoseProvider`**: poses desde un video (`.mov`, `.mp4`) con el mismo detector que la cámara, en iOS y macOS; `readAll()` devuelve todas las poses. |
| `0.1.0` | 2026-10-24 | **Primera versión estable.** Mismo código que `0.1.0-alpha.9`, con `CHANGELOG.md`. La precisión frente al goniómetro (meta ±5°) se valida en el piloto. |
| `0.1.0-alpha.9` | 2026-10-17 | **Calidad de la medición:** `SetupCheck` y `SetupIssue`, evento `.setupChanged`; métricas por repetición (`riseDuration`, `returnDuration`, `peakVelocity`, `confidence`) y `peakSpread`; confianza en el snapshot. |
| `0.1.0-alpha.8` | 2026-10-17 | `Pose` trae confianza por articulación. Corrección: `RecordedPoseProvider` en tiempo real esperaba el triple. |
| `0.1.0-alpha.7` | 2026-10-17 | Ejercicios de sostenido (`.hold`, `.holdStarted`, `holdProgress`). Nuevos en el catálogo: hombro, cadera, tobillo y cuello. |
| `0.1.0-alpha.6` | 2026-10-17 | El SDK pasa a llamarse **KinesiaMotion** (antes KinetiaMotion). |
| `0.1.0-alpha.5` | 2026-10-04 | `Pose.imageSize` y `MotionSession.peaks`. |
| `0.1.0-alpha.3` / `alpha.4` | 2026-10-04 | Módulo de cámara con `VisionPoseProvider`. |
| `0.1.0-alpha.2` | 2026-10-04 | Medición inicial (`startBaseline`). |
| `0.1.0-alpha.1` | 2026-10-04 | Primera versión: geometría, mediciones, ejercicios, `RepEngine` y `MotionSession` con snapshot, eventos y visibilidad. |
