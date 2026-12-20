---
title: Versões
description: Histórico de versões do KinesiaMotion para Android.
---

A versão atual é a **0.19.0**. Repositório: [kinesia-motion-android](https://github.com/elmaedesistemas/kinesia-motion-android). Fixe uma versão exata no Gradle e consulte esta página antes de atualizar.

| Versão | Data | Mudanças |
| --- | --- | --- |
| `0.19.0` | 2026-12-20 | **Sincinesias e fechamento do olho** no módulo facial: `FaceRep.synkinesis` (`FaceSynkinesis`, `FaceRegion`, `FaceMovement.watches`), `FaceRep.eyeClosure` (`FaceEyeClosure`) e `summary(reps)`. Mesmas regras do iOS. |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, com vista lateral: `TimedUpAndGoTest` (`process`, `start`, `stop`, eventos `Ready`, `StoodUp`, `Finished`), `TimedUpAndGoResult` com `atFallRisk` (12 s ou mais, `TimedUpAndGoNorms.FALL_RISK_CUTOFF`) e `WalkingAid`. Mesmas regras do iOS. |
| `0.17.0` | 2026-12-19 | **A melhor repetição como pontos do corpo**, para vê-la num avatar 3D: `RepMotion` (`RepMotion.JOINTS`, `Space.WORLD` ou `Space.IMAGE`), `encoded()` e `RepMotion.decode` com o mesmo JSON do iOS; `MotionSession.bestMotion` e `recordsMotion`. Sem vídeo nem pontos do rosto. Igual ao iOS 0.17.0. |
| `0.16.0` | 2026-12-17 | **Inversão e eversão do tornozelo, deitado** (dezesseis exercícios no total): `ankleInversionLying` e `ankleEversionLying` medem o antepé contra a linha dos joelhos, com o telefone aos pés. Pontos de hálux e dedo mínimo do RTMPose-s; `CameraPoseProvider(feet = true)` o roda com ONNX Runtime 1.32.0 (o modelo é baixado na compilação). `Measure.Lift`, `RTMPoseFoot`, `needsFootDetector`. Um `when` sobre todos os `Joint` precisa dos novos casos. Igual ao iOS 0.16.0. |
| `0.15.0` | 2026-12-16 | **Tornozelo deitado** (catorze exercícios no total): `ankleDorsiflexionLying` e `anklePlantarflexionLying` medem a planta contra a perna, com 0° = pé a 90° da perna, como com goniômetro. Novos pontos de calcanhar e ponta em `Joint` e `LandmarkRef`; `Measure.Closing` / `Measure.Opening` medem quanto dois segmentos se afastam do ângulo reto. Um `when` sobre todos os `Joint` precisa dos novos casos. Ainda sem validação contra um goniômetro. |
| `0.14.0` | 2026-12-11 | **Avaliação de movimento com pontuação:** `MovementTest` (agachamento, agachamento unipodal e avanço) conta repetições e mede profundidade, joelho para dentro, queda do quadril e tronco; `MovementScoring` dá partes de 0 a 100, o total, `overall` e `sideGap`. Cortes provisórios. Igual ao iOS 0.14.0. |
| `0.13.0` | 2026-12-11 | **Lado a exercitar nos exercícios faciais:** `FaceEngine.countedSide` começa, termina e conta cada repetição pelo movimento desse lado; `null` = qualquer lado (como antes). Igual ao iOS 0.13.0. |
| `0.12.0` | 2026-12-11 | **Tentativas guiadas no teste facial:** `FaceEngine.guide` (`FaceGuide`, 4 s mover e 3 s relaxar) mede cada tentativa por tempo, sem limiares, e guarda o movimento de cada lado mesmo quando é 0 ou menos. `FaceRep.isStill` marca tentativas sem movimento; evento `AttemptStarted`. Igual ao iOS 0.12.0. |
| `0.11.0` | 2026-12-11 | **Correções de um teste no celular:** regras de forma que ignoram articulações incertas, até 35° de cotovelo no ombro, `Rep.viewIssue` (`TURN_SIDEWAYS`, `FACE_CAMERA`) e `SetupCheck` só com o membro medido. Igual ao iOS 0.11.0. |
| `0.10.0` | 2026-12-09 | **Teste de levantar da cadeira em 30 s (CDC STEADI):** `ChairStandTest`, `ChairStandResult`, `ChairStandNorms` e `ReferenceSex`. Mesmos limiares do iOS 0.10.0. |
| `0.9.0` | 2026-12-07 | `FaceFrame.mesh` (os 478 pontos, para desenhar a máscara) e `FaceFrame.imageSize`; `FaceMesh` no kinesia-motion-camera com as conexões do MediaPipe. |
| `0.8.0` | 2026-12-06 | **O resto da folha facial de paralisia de Bell:** `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` e `lipPress`. Igual ao iOS 0.9.0. |
| `0.7.0` | 2026-12-06 | `CameraFaceProvider` preenche `FaceFrame.isHandOverFace` com o Hand Landmarker do MediaPipe (modelo `hand_landmarker.task` no AAR; `handModelAssetPath = null` o desliga). |
| `0.6.0` | 2026-12-06 | Correções com um vídeo de paciente: `lipPucker` contra a linha média, `noseWrinkle` contra a linha dos olhos, repetições com a mão (`FaceRep.assisted`) e `Face.axes(frame)`. Igual ao iOS 0.8.0. |
| `0.5.0` | 2026-12-05 | **Movimentos faciais** (paralisia de Bell): `FaceFrame`, `FaceProvider`, `FaceLibrary`, `FaceEngine` e `CameraFaceProvider` com o Face Landmarker do MediaPipe. Igual ao iOS 0.7.0. |
| `0.4.1` | 2026-12-05 | Correção: uma repetição só conta se as articulações foram vistas; caso contrário, `Rep.lostTracking`. Igual ao iOS 0.6.1. |
| `0.4.0` | 2026-11-12 | **Quatro exercícios novos** (doze no total): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` e `trunkLateralFlexion`. Igual ao iOS 0.6.0. |
| `0.3.0` | 2026-11-06 | **Escolher 2D ou 3D:** `MotionSession(space = …)` e `RepEngine.space` (`IMAGE`, `WORLD` ou automático). |
| `0.2.0` | 2026-11-06 | **Medição 3D:** `Pose.world` (`Point3`), `MeasureSpace`, `imageValue`/`worldValue`; `BlazePose.pose(worldLandmarks = …)`; `CameraPoseProvider` e `VideoPoseProvider` com `world = true`. Veja [Medição 3D](/pt/android/guias/medicion-3d/). |
| `0.1.0` | 2026-10-25 | **Primeira versão.** `kinesia-motion`: o motor em Kotlin puro, com 8 exercícios, repetições, sustentações, técnica, posicionamento e medição inicial. `kinesia-motion-camera`: `CameraPoseProvider` (CameraX) e `VideoPoseProvider`, sobre o MediaPipe Pose Landmarker. O módulo de câmera ainda não foi validado em dispositivos. |
