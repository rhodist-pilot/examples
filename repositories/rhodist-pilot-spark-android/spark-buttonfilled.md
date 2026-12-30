---
name: ButtonFilled
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonFilled.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 93.34
findings:
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseSparkButton
  - ButtonContrast
  - ButtonGhost
  - ButtonIntentScenario
  - ButtonLoadingScenario
  - ButtonOutlined
  - ButtonStaticScenario
  - ButtonTinted
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ButtonFilled

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonFilled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ButtonFilled"]{1.0000, 1.0000, 0.9107, 0.9125, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: content. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseSparkButton"] --> c["ButtonFilled"]
  p1["RouteToRebrandedButton"] --> c
  c --> u0["ButtonIntentScenario"]
  c --> u1["ButtonLoadingScenario"]
  c --> u2["ButtonStaticScenario"]
  c --> u3["ButtonToggle"]
  c --> u4["ConfiguredButton"]
```

**Components built on ButtonFilled**

- [ButtonIntentScenario](spark-catalog-buttonintentscenario.md)
- [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md)
- [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md)
- [ButtonToggle](spark-catalog-buttontoggle.md)
- [ConfiguredButton](spark-catalog-configuredbutton.md)

## Similarity

```mermaid
quadrantChart
    title ButtonFilled
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonFilled: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.84, 0.35]
    ButtonContrast: [0.82, 0.46]
    ButtonGhost: [0.82, 0.49]
    ButtonIntentScenario: [0.82, 0.03]
    ButtonLoadingScenario: [0.82, 0.03]
    ButtonOutlined: [0.82, 0.34]
    ButtonStaticScenario: [0.82, 0.03]
    ButtonTinted: [0.82, 0.46]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonTinted](spark-buttontinted.md) | spark | Jetpack Compose | 91.0 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
