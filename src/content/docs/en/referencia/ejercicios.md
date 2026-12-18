---
title: Exercise catalog
description: The exercises in ExerciseLibrary, with their measure, thresholds and form rules.
---

`ExerciseLibrary` ships 14 ready-to-use exercises.

```swift
ExerciseLibrary.all                           // all of them
ExerciseLibrary.definition(id: "knee.flexion.standing")
ExerciseLibrary.definitions(for: .shoulder)   // by region
```

## Summary

| Exercise | `id` | View | Kind | Target |
| --- | --- | --- | --- | --- |
| Elbow flexion | `elbow.flexion` | side | reps 30 → 90 | 120° |
| Standing knee flexion | `knee.flexion.standing` | side | reps 20 → 60 | 110° |
| Shoulder flexion | `shoulder.flexion` | side | reps 30 → 90 | 160° |
| Shoulder abduction | `shoulder.abduction` | front | reps 30 → 90 | 160° |
| Standing hip flexion | `hip.flexion.standing` | side | reps 20 → 50 | 90° |
| Standing hip abduction | `hip.abduction.standing` | front | reps 10 → 20 | 40° |
| Ankle dorsiflexion lunge | `ankle.dorsiflexion.lunge` | side | hold > 15° · 3 s | 35° |
| Neck lateral flexion | `neck.lateralFlexion` | front | reps 10 → 20 | 40° |
| Shoulder extension | `shoulder.extension` | side | reps 15 → 30 | 50° |
| Standing hip extension | `hip.extension.standing` | side | reps 8 → 15 | 20° |
| Trunk flexion | `trunk.flexion` | side | reps 20 → 45 | 70° |
| Trunk lateral flexion | `trunk.lateralFlexion` | front | reps 10 → 20 | 30° |
| Ankle dorsiflexion lying down | `ankle.dorsiflexion.lying` | side | reps 2 → 6 | 20° |
| Ankle plantarflexion lying down | `ankle.plantarflexion.lying` | side | reps 10 → 20 | 45° |
| Ankle inversion lying down | `ankle.inversion.lying` | front | reps 5 → 12 | 35° |
| Ankle eversion lying down | `ankle.eversion.lying` | front | reps 3 → 8 | 15° |

"reps 30 → 90" means `.reps(low: 30, high: 90)`: see [Reps and holds](/en/conceptos/repeticiones/).

## Elbow

### Elbow flexion · `elbowFlexion`

Standing, seen from the side. The upper arm stays by the body so the shoulder can't do the work.

- **Measures:** `.flexion(a: "shoulder", vertex: "elbow", b: "wrist")`
- **Rules:** `keepUpperArmStill`: upper arm from vertical within 0…30°.

## Knee

### Standing knee flexion · `kneeFlexionStanding`

Heel to glute, seen from the side. The thigh stays vertical and the trunk upright, so it isn't a squat or a lean.

- **Measures:** `.flexion(a: "hip", vertex: "knee", b: "ankle")`
- **Rules:** `keepThighStill` (thigh 0…25°), `keepTrunkUpright` (trunk 0…20°).

## Shoulder

### Shoulder flexion · `shoulderFlexion`

Arm forward and up, seen from the side. Elbow straight; the trunk doesn't lean back to fake height.

- **Measures:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Rules:** `keepElbowStraight` (elbow flexion 0…25°), `keepTrunkUpright` (0…15°).

### Shoulder abduction · `shoulderAbduction`

Arm out to the side and up, seen from the front. Elbow straight, no shrugging and no leaning to the other side.

- **Measures:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Rules:** `keepElbowStraight` (0…25°), `keepShouldersLevel` (tilt between shoulders 0…15°), `keepTrunkUpright` (0…15°).

### Shoulder extension · `shoulderExtension`

Straight arm back, seen from the side. Elbow straight; the trunk doesn't lean forward to add degrees.

- **Measures:** `.fromVertical(from: "shoulder", to: "elbow")`
- **Rules:** `keepElbowStraight` (0…25°), `keepTrunkUpright` (0…15°).

:::note
Extensions read the same angle as the matching flexion, which has no direction. Your app must tell the patient which way to move.
:::

## Hip

### Standing hip flexion · `hipFlexionStanding`

Marching with a bent knee, seen from the side. The trunk stays upright so leaning back doesn't add degrees.

- **Measures:** `.fromVertical(from: "hip", to: "knee")`
- **Rules:** `keepTrunkUpright` (0…15°).

### Standing hip abduction · `hipAbductionStanding`

Leg out to the side, seen from the front. Knee straight, hips level (no hiking the pelvis) and trunk upright.

- **Measures:** `.fromVertical(from: "hip", to: "ankle")`
- **Rules:** `keepKneeStraight` (0…20°), `keepHipsLevel` (0…10°), `keepTrunkUpright` (0…15°).

### Standing hip extension · `hipExtensionStanding`

Straight leg back, seen from the side, holding a chair. Knee straight and trunk upright: leaning forward is how the back fakes hip extension.

- **Measures:** `.fromVertical(from: "hip", to: "ankle")`
- **Rules:** `keepKneeStraight` (0…20°), `keepTrunkUpright` (0…15°).

## Ankle

### Dorsiflexion lunge · `ankleDorsiflexionLunge`

Weight-bearing lunge, seen from the side, held at the end of the range.

- **Measures:** `.fromVertical(from: "knee", to: "ankle")`, the shin's tilt.
- **Kind:** hold, above 15° for 3 s.
- **Rules:** `keepTrunkUpright` (0…30°).

:::caution[The heel must stay on the floor]
The lunge measures the shin's tilt, which tracks dorsiflexion only while the heel stays down. Your app must ask the patient for that.
:::

### Dorsiflexion lying down · `ankleDorsiflexionLying`

On the back, toes toward the shin. 0° is the foot square to the shin, as with a goniometer. Only the shin and foot have to be in view.

- **Measures:** `.closing(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`, the sole (heel to toe) against the shin.

### Plantarflexion lying down · `anklePlantarflexionLying`

The same lines and the same 0°, the other way: toes away from the shin.

- **Measures:** `.opening(from: "ankle", to: "knee", otherFrom: "heel", otherTo: "toe")`.

:::note
Needs a detector with heel and toe points. MediaPipe gives them; Apple Vision doesn't. Not validated against a goniometer yet.
:::

### Inversion lying down · `ankleInversionLying`

On the back with the knees straight and the phone at the feet, looking at the soles. Measures the forefoot (small toe → big toe) against the line of the knees: it rises when the sole turns inward. 0° = forefoot level with the knees. A slightly rolled phone doesn't change it.

- **Measures:** `.lift(from: "smallToe", to: "bigToe", level: "knee", levelTo: "opposite.knee")`.

### Eversion lying down · `ankleEversionLying`

The same line and the same 0°, the other way: the sole turns outward.

- **Measures:** `.lift(from: "bigToe", to: "smallToe", level: "knee", levelTo: "opposite.knee")`.

:::note
They need the big and small toe, which come from RTMPose-s (Halpe, 26 points), not MediaPipe or Apple Vision: `needsFootDetector` is `true`. The SDK crops the legs and decodes the output with `RTMPoseFoot`; the app runs the model (Core ML in the Kinesia app). Provisional targets; not validated against a goniometer yet.
:::

## Neck

### Lateral flexion · `neckLateralFlexion`

Ear toward shoulder, seated or standing, seen from the front. Shoulders stay level so the ear comes down instead of the shoulder going up.

- **Measures:** `.tilt(a: "ear", b: "opposite.ear")`
- **Rules:** `keepShouldersLevel` (0…10°).

:::note
The tilt has no direction: the same value comes out to the left or right. Do one set per side.
:::

## Trunk

### Trunk flexion · `trunkFlexion`

Bend toward the floor, standing, seen from the side. Knees straight, so bending them doesn't buy depth. Region `back`.

- **Measures:** `.fromVertical(from: "shoulder", to: "hip")`, the trunk's lean.
- **Rules:** `keepKneeStraight` (0…20°).

:::caution[Lumbar plus hip]
2D pose has no spine points, so the trunk's lean is measured (shoulder over hip), which adds lumbar and hip flexion, like an inclinometer at the shoulders.
:::

### Trunk lateral flexion · `trunkLateralFlexion`

The hand slides down the thigh, standing, seen from the front. Hips level, so the pelvis doesn't shift. Region `back`.

- **Measures:** `.fromVertical(from: "neck", to: "root")`, the midline (between the shoulders to between the hips) against vertical.
- **Rules:** `keepHipsLevel` (0…10°).

:::note
The tilt has no direction: do one set per side.
:::
