---
title: Catálogo de ejercicios
description: Los ejercicios que vienen en ExerciseLibrary, con su medición, umbrales y reglas de forma.
---

`ExerciseLibrary` trae 14 ejercicios listos para usar.

```swift
ExerciseLibrary.all                           // todos
ExerciseLibrary.definition(id: "knee.flexion.standing")
ExerciseLibrary.definitions(for: .shoulder)   // por región
```

## Resumen

| Ejercicio | `id` | Vista | Tipo | Objetivo |
| --- | --- | --- | --- | --- |
| Flexión de codo | `elbow.flexion` | lado | reps 30 → 90 | 120° |
| Flexión de rodilla de pie | `knee.flexion.standing` | lado | reps 20 → 60 | 110° |
| Flexión de hombro | `shoulder.flexion` | lado | reps 30 → 90 | 160° |
| Abducción de hombro | `shoulder.abduction` | frente | reps 30 → 90 | 160° |
| Flexión de cadera de pie | `hip.flexion.standing` | lado | reps 20 → 50 | 90° |
| Abducción de cadera de pie | `hip.abduction.standing` | frente | reps 10 → 20 | 40° |
| Dorsiflexión de tobillo en zancada | `ankle.dorsiflexion.lunge` | lado | sostenido > 15° · 3 s | 35° |
| Inclinación lateral de cuello | `neck.lateralFlexion` | frente | reps 10 → 20 | 40° |
| Extensión de hombro | `shoulder.extension` | lado | reps 15 → 30 | 50° |
| Extensión de cadera de pie | `hip.extension.standing` | lado | reps 8 → 15 | 20° |
| Flexión de tronco | `trunk.flexion` | lado | reps 20 → 45 | 70° |
| Inclinación lateral de tronco | `trunk.lateralFlexion` | frente | reps 10 → 20 | 30° |
| Dorsiflexión de tobillo acostado | `ankle.dorsiflexion.lying` | lado | reps 2 → 6 | 20° |
| Plantiflexión de tobillo acostado | `ankle.plantarflexion.lying` | lado | reps 10 → 20 | 45° |
| Inversión de tobillo acostado | `ankle.inversion.lying` | frente | reps 5 → 12 | 35° |
| Eversión de tobillo acostado | `ankle.eversion.lying` | frente | reps 3 → 8 | 15° |

«reps 30 → 90» significa `.reps(low: 30, high: 90)`: ver [Repeticiones y sostenidos](/conceptos/repeticiones/).

## Codo

### Flexión de codo · `elbowFlexion`

De pie, de perfil. El brazo queda pegado al cuerpo para que el hombro no haga el trabajo.

- **Mide:** `.flexion(a: "shoulder", vertex: "elbow", b: "wrist")`
- **Reglas:** `keepUpperArmStill`: brazo contra la vertical en 0…30°.

## Rodilla

### Flexión de rodilla de pie · `kneeFlexionStanding`

Talón al glúteo, de perfil. El muslo queda vertical y el tronco recto, para que no sea una sentadilla ni una inclinación.

- **Mide:** `.flexion(a: "hip", vertex: "knee", b: "ankle")`
- **Reglas:** `keepThighStill` (muslo 0…25°), `keepTrunkUpright` (tronco 0…20°).

## Hombro

### Flexión de hombro · `shoulderFlexion`

Brazo hacia adelante y arriba, de perfil. Codo estirado; el tronco no se echa atrás para ganar altura.

- **Mide:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Reglas:** `keepElbowStraight` (flexión de codo 0…25°), `keepTrunkUpright` (0…15°).

### Abducción de hombro · `shoulderAbduction`

Brazo hacia el lado y arriba, de frente. Codo estirado, sin encoger el hombro ni inclinarse al otro lado.

- **Mide:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Reglas:** `keepElbowStraight` (0…25°), `keepShouldersLevel` (inclinación entre hombros 0…15°), `keepTrunkUpright` (0…15°).

### Extensión de hombro · `shoulderExtension`

Brazo estirado hacia atrás, de perfil. Codo estirado; el tronco no se inclina hacia adelante para sumar grados.

- **Mide:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Reglas:** `keepElbowStraight` (0…25°), `keepTrunkUpright` (0…15°).

:::note
Las extensiones leen el mismo ángulo que la flexión correspondiente, que no tiene dirección. Tu app debe decirle al paciente hacia dónde moverse.
:::

## Cadera

### Flexión de cadera de pie · `hipFlexionStanding`

Marcha con rodilla doblada, de perfil. El tronco queda recto para que echarse atrás no sume grados.

- **Mide:** `.fromVertical(from: "hip", to: "knee")`
- **Reglas:** `keepTrunkUpright` (0…15°).

### Abducción de cadera de pie · `hipAbductionStanding`

Pierna hacia el lado, de frente. Rodilla estirada, cadera nivelada (sin subir la pelvis) y tronco recto.

- **Mide:** `.fromVertical(from: "hip", to: "ankle")`
- **Reglas:** `keepKneeStraight` (0…20°), `keepHipsLevel` (0…10°), `keepTrunkUpright` (0…15°).

### Extensión de cadera de pie · `hipExtensionStanding`

Pierna estirada hacia atrás, de perfil, apoyado en una silla. Rodilla estirada y tronco recto: inclinarse hacia adelante es como la espalda finge la extensión.

- **Mide:** `.fromVertical(from: "hip", to: "ankle")`
- **Reglas:** `keepKneeStraight` (0…20°), `keepTrunkUpright` (0…15°).

## Tobillo

### Dorsiflexión en zancada · `ankleDorsiflexionLunge`

Zancada con apoyo, de perfil, sosteniendo al final del rango.

- **Mide:** `.fromVertical(from: "knee", to: "ankle")`, la inclinación de la tibia.
- **Tipo:** sostenido, más de 15° durante 3 s.
- **Reglas:** `keepTrunkUpright` (0…30°).

:::caution[El talón debe quedar en el suelo]
En zancada se mide la inclinación de la tibia, que sigue a la dorsiflexión solo mientras el talón está apoyado. Tu app debe pedírselo al paciente.
:::

### Dorsiflexión acostado · `ankleDorsiflexionLying`

Boca arriba, la punta del pie hacia la espinilla. 0° es el pie a 90° de la pierna, como con goniómetro. Solo la pierna y el pie tienen que verse.

- **Mide:** `.closing(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`, la planta (talón a punta) contra la pierna.

### Plantiflexión acostado · `anklePlantarflexionLying`

Las mismas líneas y el mismo 0°, hacia el otro lado: la punta del pie se aleja.

- **Mide:** `.opening(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`.

:::note
Necesita un detector con talón y punta del pie. MediaPipe los da; Apple Vision no. Todavía no se ha validado contra un goniómetro.
:::

### Inversión acostado · `ankleInversionLying`

Boca arriba con las rodillas estiradas y el teléfono a los pies, mirando las plantas. Mide el antepié (dedo pequeño → dedo gordo) contra la línea de las rodillas: sube cuando la planta gira hacia adentro. 0° = antepié al nivel de las rodillas. No cambia si el teléfono está algo inclinado.

- **Mide:** `.lift(from: "smallToe", to: "bigToe", level: "knee", levelTo: "opposite.knee")`.

### Eversión acostado · `ankleEversionLying`

La misma línea y el mismo 0°, hacia el otro lado: la planta gira hacia afuera.

- **Mide:** `.lift(from: "bigToe", to: "smallToe", level: "knee", levelTo: "opposite.knee")`.

:::note
Necesitan el dedo gordo y el dedo pequeño, que da RTMPose-s (Halpe, 26 puntos) y no MediaPipe ni Apple Vision: `needsFootDetector` es `true`. El SDK recorta las piernas y decodifica la salida con `RTMPoseFoot`; la app corre el modelo (Core ML en la app de Kinesia). Metas provisionales; todavía no se ha validado contra un goniómetro.
:::

## Cuello

### Inclinación lateral · `neckLateralFlexion`

Oreja hacia el hombro, sentado o de pie, de frente. Los hombros quedan nivelados para que baje la oreja y no suba el hombro.

- **Mide:** `.tilt(a: "ear", b: "opposite.ear")`
- **Reglas:** `keepShouldersLevel` (0…10°).

:::note
La inclinación no tiene dirección: el mismo valor sale hacia la izquierda o la derecha. Haz una serie por lado.
:::

## Tronco

### Flexión de tronco · `trunkFlexion`

Inclinarse hacia el suelo, de pie y de perfil. Rodillas estiradas, para que doblarlas no compre profundidad. Región `back`.

- **Mide:** `.fromVertical(from: "shoulder", to: "hip")`, la inclinación del tronco.
- **Reglas:** `keepKneeStraight` (0…20°).

:::caution[Suma lumbar y cadera]
La pose 2D no tiene puntos de la columna, así que se mide la inclinación del tronco (hombro sobre cadera), que suma la flexión lumbar y la de cadera, como un inclinómetro a la altura de los hombros.
:::

### Inclinación lateral de tronco · `trunkLateralFlexion`

La mano se desliza por el muslo, de pie y de frente. Cadera nivelada, para que la pelvis no se desplace. Región `back`.

- **Mide:** `.fromVertical(from: "neck", to: "root")`, la línea media (entre hombros y entre caderas) contra la vertical.
- **Reglas:** `keepHipsLevel` (0…10°).

:::note
La inclinación no tiene dirección: haz una serie por lado.
:::
