---
name: Popover
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/popover/Popover.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.57
findings:
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - rtl layout awareness
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Popover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Popover"]{1.0000, 1.0000, 0.8571, 0.7292, 0.8923, 0.3334, 1.0000, 1.0000, 0.3333, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Internationalization

- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, positionProvider, intent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: popover (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["IconButtonGhost"] --> c["Popover"]
  p1["TooltipBox"] --> c
  c --> u0["ConfiguredPopover"]
```

**Components built on Popover**

- [ConfiguredPopover](spark-catalog-configuredpopover.md)

## Similarity

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    RouteToRebrandedIconButton: [0.38, 0.47]
    SparkIconButton: [0.38, 0.41]
    IconButtonBellShakeScenario: [0.38, 0.13]
    IconButtonContrast: [0.38, 0.65]
    IconButtonFilled: [0.38, 0.64]
    IconButtonGhost: [0.38, 0.65]
    IconButtonOutlined: [0.38, 0.64]
    IconButtonTinted: [0.38, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [SparkIconButton](spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) | spark-catalog | Jetpack Compose | 61.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonFilled](spark-iconbuttonfilled.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonGhost](spark-iconbuttonghost.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonTinted](spark-iconbuttontinted.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
