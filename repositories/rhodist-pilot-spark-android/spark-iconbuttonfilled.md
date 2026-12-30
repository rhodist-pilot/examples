---
name: IconButtonFilled
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 91.74
findings:
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# IconButtonFilled

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButtonFilled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconButtonFilled"]{1.0000, 1.0000, 0.9821, 0.8125, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RouteToRebrandedIconButton"] --> c["IconButtonFilled"]
  p1["SparkIconButton"] --> c
  c --> u0["ConfiguredIconButton"]
  c --> u1["ConfiguredPopover"]
  c --> u2["IconButtonBellShakeScenario"]
  c --> u3["SliderSample"]
```

**Components built on IconButtonFilled**

- [ConfiguredIconButton](spark-catalog-configurediconbutton.md)
- [ConfiguredPopover](spark-catalog-configuredpopover.md)
- [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md)
- [SliderSample](spark-catalog-slidersample.md)

## Similarity

```mermaid
quadrantChart
    title IconButtonFilled
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButtonFilled: [0.93, 0.50] radius: 8, color: #1a7f37
    RouteToRebrandedIconButton: [0.38, 0.33]
    SparkIconButton: [0.38, 0.27]
    IconButtonBellShakeScenario: [0.38, 0.03]
    IconButtonContrast: [0.38, 0.51]
    IconButtonGhost: [0.38, 0.51]
    IconButtonOutlined: [0.38, 0.50]
    IconButtonTinted: [0.38, 0.50]
    Popover: [0.38, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [SparkIconButton](spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) | spark-catalog | Jetpack Compose | 61.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonGhost](spark-iconbuttonghost.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonTinted](spark-iconbuttontinted.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [Popover](spark-popover.md) | spark | Jetpack Compose | 83.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
