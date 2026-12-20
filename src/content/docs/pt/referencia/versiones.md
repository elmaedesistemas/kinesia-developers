---
title: Versões
description: Histórico de versões do KinesiaMotion para iOS.
next: false
---

A versão estável atual é a **0.18.0**. Repositório: [kinesia-motion-ios](https://github.com/elmaedesistemas/kinesia-motion-ios). Fixe uma versão exata no seu `Package.swift` e consulte esta página antes de atualizar.

| Versão | Data | Mudanças |
| --- | --- | --- |
| `0.18.0` | 2026-12-20 | **Timed Up and Go (CDC STEADI)**, com vista lateral como o teste da cadeira: `TimedUpAndGoTest` fica pronto quando a pessoa senta parada, `start` no «já» inicia o relógio e termina sozinho quando ela senta de novo após pelo menos 2 s de pé (pode sair da imagem ao caminhar) ou aos 120 s; `stop` termina à mão. `TimedUpAndGoResult` dá o tempo total, o de levantar e o de sentar, e `atFallRisk` (12 s ou mais, `TimedUpAndGoNorms`). `WalkingAid` (nenhuma, bengala, andador). |
| `0.17.0` | 2026-12-19 | **A melhor repetição como pontos do corpo**, para vê-la num avatar 3D: `RepMotion` guarda 18 articulações por quadro (`RepMotion.joints`) com o tempo e o valor medido, em 3D (`.world`, metros) ou na imagem (`.image`, alturas de imagem com y para cima) quando o telefone não deu 3D. `encoded()` escreve um JSON compacto (10–40 KB), igual ao do Android. `MotionSession.bestMotion` guarda a repetição limpa com o maior pico; `recordsMotion = false` não guarda nada. Sem vídeo nem pontos do rosto. |
| `0.16.0` | 2026-12-17 | **Inversão e eversão do tornozelo, deitado** (dezesseis exercícios no total): `ankleInversionLying` e `ankleEversionLying` medem o antepé (dedo mínimo → hálux) contra a linha dos joelhos, com o telefone aos pés; 0° = antepé no nível dos joelhos. Novos pontos de hálux e dedo mínimo em `Joint` e `LandmarkRef`, do RTMPose-s (Halpe, 26 pontos); `RTMPoseFoot` recorta as pernas e decodifica a saída, o app roda o modelo. `Measure.lift`; `ExerciseDefinition.needsFootDetector`. Um `switch` sobre todos os `Joint` precisa dos novos casos. Metas provisórias; ainda não validado contra um goniômetro. |
| `0.15.0` | 2026-12-16 | **Tornozelo deitado** (catorze exercícios no total): `ankleDorsiflexionLying` e `anklePlantarflexionLying` medem a planta contra a perna, com 0° = pé a 90° da perna, como com goniômetro. Novos pontos de calcanhar e ponta em `Joint` e `LandmarkRef`; `Measure.closing` / `Measure.opening` medem quanto dois segmentos se afastam do ângulo reto. Um `switch` sobre todos os `Joint` precisa dos novos casos. Ainda sem validação contra um goniômetro. |
| `0.14.0` | 2026-12-11 | **Avaliação de movimento com pontuação:** `MovementTest` (agachamento e agachamento unipodal de frente, avanço de lado) aprende a postura em pé, conta as repetições e guarda o pior momento de cada uma: profundidade, joelho para dentro, queda do quadril e inclinação do tronco. `MovementScoring` dá partes de 0 a 100, um total ponderado, `overall` e o `sideGap` entre as pernas. Os cortes são provisórios. |
| `0.13.0` | 2026-12-11 | **Lado a exercitar nos exercícios faciais:** `FaceEngine.countedSide` começa, termina e conta cada repetição pelo movimento desse lado, assim o lado saudável se movendo sozinho não conta. `nil` = qualquer lado (como antes). As tentativas guiadas o ignoram. |
| `0.12.0` | 2026-12-11 | **Tentativas guiadas no teste facial:** `FaceEngine.guide` (`FaceGuide`) mede cada tentativa por tempo, sem limiares, e guarda o movimento de cada lado mesmo quando é 0 ou menos. `FaceRep.isStill` marca as tentativas em que nenhum lado se moveu; evento `.attemptStarted`. |
| `0.11.0` | 2026-12-11 | **Correções de um teste no celular:** as regras de forma ignoram quadros em que o detector não tem certeza das articulações (`RepEngine.clearConfidence`); o ombro aceita até 35° de cotovelo dobrado; `Rep.viewIssue` rejeita repetições feitas na orientação errada (`RepEngine.viewIssue`, `wrongViewTolerance`); `SetupCheck` julga distância e bordas só com o membro medido. |
| `0.10.0` | 2026-12-09 | **Teste de levantar da cadeira em 30 s (CDC STEADI):** `ChairStandTest` conta levantadas completas em vista lateral (coxa e joelho); `ChairStandResult`; `ChairStandNorms` e `ReferenceSex` com os cortes do CDC por idade (60–94) e sexo. |
| `0.9.0` | 2026-12-06 | **O resto da folha facial de paralisia de Bell:** movimentos `browDown`, `upperLipRaise`, `closedSmile`, `lowerLipDown`, `pout` e `lipPress` (limiares provisórios). `FaceLibrary.all` lista os 11 movimentos na ordem da sessão. |
| `0.8.0` | 2026-12-06 | Correções com um vídeo de paciente: `lipPucker` mede contra a linha média (`towardMidline`) e `noseWrinkle` contra a linha dos olhos (`towardEyeLine`), com limiares mais altos. `FaceFrame.isHandOverFace`, `FaceRep.assisted` e `.handOverFaceChanged` para repetições com ajuda da mão. `Face.axes(in:)`. |
| `0.7.0` | 2026-12-05 | **Movimentos faciais** (paralisia de Bell): `FaceFrame`, `FaceProvider`, `FaceLibrary` com os cinco movimentos de Sunnybrook e `FaceEngine`, que aprende o repouso, mede cada lado e informa um `FaceRep` com a simetria e o lado mais fraco. Ignora quadros com a cabeça virada. |
| `0.6.1` | 2026-12-05 | Correção: uma repetição só conta se as articulações foram vistas (`minimumFramesPerRep`, `maximumGap`, `minimumClearShare`, `clearConfidence`). Caso contrário, é rejeitada com `Rep.lostTracking`. |
| `0.6.0` | 2026-11-12 | **Quatro exercícios novos** (doze no total): `shoulderExtension`, `hipExtensionStanding`, `trunkFlexion` e `trunkLateralFlexion`. O `kinesia-validate` os aceita. |
| `0.5.4` | 2026-11-07 | Correção: as articulações 3D pegam o lado do nome do Vision, e com 3D a câmera captura em 720p para não perder a pessoa. |
| `0.5.3` | 2026-11-06 | Correção: o 3D roda sobre a imagem sem espelho (o modelo 3D do Vision falha com a câmera frontal espelhada) e se desliga sozinho se falhar seguido. |
| `0.5.2` | 2026-11-06 | Correção: o modelo 3D do Vision falhava em cada quadro da câmera; agora recebe imagens BGRA. |
| `0.5.1` | 2026-11-06 | Correção: com a câmera frontal, os pontos 3D do braço ativo eram descartados e a medida continuava em 2D. O console do Xcode indica se os pontos 3D chegam (categoria `vision3d`). |
| `0.5.0` | 2026-11-06 | **Escolher 2D ou 3D:** `MotionSession(space:)` e `RepEngine.space` (`.image`, `.world` ou automático). |
| `0.4.0` | 2026-11-06 | **Medição 3D:** `Pose.world`, `MeasureSpace`, `imageValue`/`worldValue`; `VisionPoseProvider` e `VideoPoseProvider` com `world: true`; `kinesia-validate` compara 2D e 3D. Veja [Medição 3D](/pt/guias/medicion-3d/). |
| `0.3.0` | 2026-10-25 | **`kinesia-validate`**: ferramenta para comparar os ângulos com um goniômetro a partir de vídeos e um CSV. Sem mudanças na API. |
| `0.2.0` | 2026-10-24 | **`VideoPoseProvider`**: poses a partir de um vídeo (`.mov`, `.mp4`) com o mesmo detector da câmera, em iOS e macOS; `readAll()` devolve todas as poses. |
| `0.1.0` | 2026-10-24 | **Primeira versão estável.** Mesmo código da `0.1.0-alpha.9`, com `CHANGELOG.md`. A precisão frente ao goniômetro (meta ±5°) é validada no piloto. |
| `0.1.0-alpha.9` | 2026-10-17 | **Qualidade da medição:** `SetupCheck` e `SetupIssue`, evento `.setupChanged`; métricas por repetição (`riseDuration`, `returnDuration`, `peakVelocity`, `confidence`) e `peakSpread`; confiança no snapshot. |
| `0.1.0-alpha.8` | 2026-10-17 | `Pose` traz confiança por articulação. Correção: `RecordedPoseProvider` em tempo real esperava o triplo. |
| `0.1.0-alpha.7` | 2026-10-17 | Exercícios de sustentação (`.hold`, `.holdStarted`, `holdProgress`). Novos no catálogo: ombro, quadril, tornozelo e pescoço. |
| `0.1.0-alpha.6` | 2026-10-17 | O SDK passa a se chamar **KinesiaMotion** (antes KinetiaMotion). |
| `0.1.0-alpha.5` | 2026-10-04 | `Pose.imageSize` e `MotionSession.peaks`. |
| `0.1.0-alpha.3` / `alpha.4` | 2026-10-04 | Módulo de câmera com `VisionPoseProvider`. |
| `0.1.0-alpha.2` | 2026-10-04 | Medição inicial (`startBaseline`). |
| `0.1.0-alpha.1` | 2026-10-04 | Primeira versão: geometria, medições, exercícios, `RepEngine` e `MotionSession` com snapshot, eventos e visibilidade. |
