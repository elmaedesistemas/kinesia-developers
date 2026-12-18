---
title: Catálogo de exercícios
description: Os exercícios do ExerciseLibrary, com sua medição, limiares e regras de forma.
---

`ExerciseLibrary` traz 14 exercícios prontos para usar.

```swift
ExerciseLibrary.all                           // todos
ExerciseLibrary.definition(id: "knee.flexion.standing")
ExerciseLibrary.definitions(for: .shoulder)   // por região
```

## Resumo

| Exercício | `id` | Vista | Tipo | Meta |
| --- | --- | --- | --- | --- |
| Flexão de cotovelo | `elbow.flexion` | lado | reps 30 → 90 | 120° |
| Flexão de joelho em pé | `knee.flexion.standing` | lado | reps 20 → 60 | 110° |
| Flexão de ombro | `shoulder.flexion` | lado | reps 30 → 90 | 160° |
| Abdução de ombro | `shoulder.abduction` | frente | reps 30 → 90 | 160° |
| Flexão de quadril em pé | `hip.flexion.standing` | lado | reps 20 → 50 | 90° |
| Abdução de quadril em pé | `hip.abduction.standing` | frente | reps 10 → 20 | 40° |
| Dorsiflexão de tornozelo em afundo | `ankle.dorsiflexion.lunge` | lado | sustentação > 15° · 3 s | 35° |
| Inclinação lateral do pescoço | `neck.lateralFlexion` | frente | reps 10 → 20 | 40° |
| Extensão de ombro | `shoulder.extension` | lado | reps 15 → 30 | 50° |
| Extensão de quadril em pé | `hip.extension.standing` | lado | reps 8 → 15 | 20° |
| Flexão de tronco | `trunk.flexion` | lado | reps 20 → 45 | 70° |
| Inclinação lateral do tronco | `trunk.lateralFlexion` | frente | reps 10 → 20 | 30° |
| Dorsiflexão de tornozelo deitado | `ankle.dorsiflexion.lying` | lado | reps 2 → 6 | 20° |
| Flexão plantar de tornozelo deitado | `ankle.plantarflexion.lying` | lado | reps 10 → 20 | 45° |
| Inversão de tornozelo deitado | `ankle.inversion.lying` | frente | reps 5 → 12 | 35° |
| Eversão de tornozelo deitado | `ankle.eversion.lying` | frente | reps 3 → 8 | 15° |

«reps 30 → 90» significa `.reps(low: 30, high: 90)`: veja [Repetições e sustentações](/pt/conceptos/repeticiones/).

## Cotovelo

### Flexão de cotovelo · `elbowFlexion`

Em pé, de perfil. O braço fica junto ao corpo para que o ombro não faça o trabalho.

- **Mede:** `.flexion(a: "shoulder", vertex: "elbow", b: "wrist")`
- **Regras:** `keepUpperArmStill`: braço em relação à vertical em 0…30°.

## Joelho

### Flexão de joelho em pé · `kneeFlexionStanding`

Calcanhar ao glúteo, de perfil. A coxa fica vertical e o tronco reto, para que não vire um agachamento nem uma inclinação.

- **Mede:** `.flexion(a: "hip", vertex: "knee", b: "ankle")`
- **Regras:** `keepThighStill` (coxa 0…25°), `keepTrunkUpright` (tronco 0…20°).

## Ombro

### Flexão de ombro · `shoulderFlexion`

Braço para frente e para cima, de perfil. Cotovelo esticado; o tronco não se inclina para trás para ganhar altura.

- **Mede:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Regras:** `keepElbowStraight` (flexão de cotovelo 0…25°), `keepTrunkUpright` (0…15°).

### Abdução de ombro · `shoulderAbduction`

Braço para o lado e para cima, de frente. Cotovelo esticado, sem encolher o ombro nem inclinar para o outro lado.

- **Mede:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Regras:** `keepElbowStraight` (0…25°), `keepShouldersLevel` (inclinação entre ombros 0…15°), `keepTrunkUpright` (0…15°).

### Extensão de ombro · `shoulderExtension`

Braço esticado para trás, de perfil. Cotovelo esticado; o tronco não se inclina para frente para somar graus.

- **Mede:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Regras:** `keepElbowStraight` (0…25°), `keepTrunkUpright` (0…15°).

:::note
As extensões leem o mesmo ângulo que a flexão correspondente, que não tem direção. Seu app deve dizer ao paciente para onde se mover.
:::

## Quadril

### Flexão de quadril em pé · `hipFlexionStanding`

Marcha com joelho dobrado, de perfil. O tronco fica reto para que inclinar para trás não some graus.

- **Mede:** `.fromVertical(from: "hip", to: "knee")`
- **Regras:** `keepTrunkUpright` (0…15°).

### Abdução de quadril em pé · `hipAbductionStanding`

Perna para o lado, de frente. Joelho esticado, quadril nivelado (sem subir a pelve) e tronco reto.

- **Mede:** `.fromVertical(from: "hip", to: "ankle")`
- **Regras:** `keepKneeStraight` (0…20°), `keepHipsLevel` (0…10°), `keepTrunkUpright` (0…15°).

### Extensão de quadril em pé · `hipExtensionStanding`

Perna esticada para trás, de perfil, apoiado numa cadeira. Joelho esticado e tronco reto: inclinar para frente é como a coluna finge a extensão.

- **Mede:** `.fromVertical(from: "hip", to: "ankle")`
- **Regras:** `keepKneeStraight` (0…20°), `keepTrunkUpright` (0…15°).

## Tornozelo

### Dorsiflexão em afundo · `ankleDorsiflexionLunge`

Afundo com apoio, de perfil, sustentando no fim da amplitude.

- **Mede:** `.fromVertical(from: "knee", to: "ankle")`, a inclinação da tíbia.
- **Tipo:** sustentação, acima de 15° por 3 s.
- **Regras:** `keepTrunkUpright` (0…30°).

:::caution[O calcanhar deve ficar no chão]
No afundo mede-se a inclinação da tíbia, que acompanha a dorsiflexão só enquanto o calcanhar está apoiado. Seu app deve pedir isso ao paciente.
:::

### Dorsiflexão deitado · `ankleDorsiflexionLying`

De barriga para cima, a ponta do pé em direção à canela. 0° é o pé a 90° da perna, como com goniômetro. Só a perna e o pé precisam aparecer.

- **Mede:** `.closing(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`, a planta (calcanhar à ponta) contra a perna.

### Flexão plantar deitado · `anklePlantarflexionLying`

As mesmas linhas e o mesmo 0°, no outro sentido: a ponta do pé se afasta.

- **Mede:** `.opening(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`.

:::note
Precisa de um detector com calcanhar e ponta do pé. O MediaPipe fornece; o Apple Vision não. Ainda não foi validado contra um goniômetro.
:::

### Inversão deitado · `ankleInversionLying`

De costas com os joelhos estendidos e o telefone aos pés, olhando as plantas. Mede o antepé (dedo mínimo → hálux) contra a linha dos joelhos: sobe quando a planta gira para dentro. 0° = antepé no nível dos joelhos. Um telefone um pouco inclinado não muda a medida.

- **Mede:** `.lift(from: "smallToe", to: "bigToe", level: "knee", levelTo: "opposite.knee")`.

### Eversão deitado · `ankleEversionLying`

A mesma linha e o mesmo 0°, para o outro lado: a planta gira para fora.

- **Mede:** `.lift(from: "bigToe", to: "smallToe", level: "knee", levelTo: "opposite.knee")`.

:::note
Precisam do hálux e do dedo mínimo, que vêm do RTMPose-s (Halpe, 26 pontos), não do MediaPipe nem do Apple Vision: `needsFootDetector` é `true`. O SDK recorta as pernas e decodifica a saída com `RTMPoseFoot`; o app roda o modelo (Core ML no app Kinesia). Metas provisórias; ainda não validado contra um goniômetro.
:::

## Pescoço

### Inclinação lateral · `neckLateralFlexion`

Orelha em direção ao ombro, sentado ou em pé, de frente. Os ombros ficam nivelados para que a orelha desça e o ombro não suba.

- **Mede:** `.tilt(a: "ear", b: "opposite.ear")`
- **Regras:** `keepShouldersLevel` (0…10°).

:::note
A inclinação não tem direção: o mesmo valor sai para a esquerda ou para a direita. Faça uma série por lado.
:::

## Tronco

### Flexão de tronco · `trunkFlexion`

Inclinar em direção ao chão, em pé e de perfil. Joelhos esticados, para que dobrá-los não ganhe profundidade. Região `back`.

- **Mede:** `.fromVertical(from: "shoulder", to: "hip")`, a inclinação do tronco.
- **Regras:** `keepKneeStraight` (0…20°).

:::caution[Soma lombar e quadril]
A pose 2D não tem pontos da coluna, então mede-se a inclinação do tronco (ombro sobre quadril), que soma a flexão lombar e a de quadril, como um inclinômetro na altura dos ombros.
:::

### Inclinação lateral do tronco · `trunkLateralFlexion`

A mão desliza pela coxa, em pé e de frente. Quadril nivelado, para que a pelve não se desloque. Região `back`.

- **Mede:** `.fromVertical(from: "neck", to: "root")`, a linha média (entre os ombros e entre os quadris) contra a vertical.
- **Regras:** `keepHipsLevel` (0…10°).

:::note
A inclinação não tem direção: faça uma série por lado.
:::
