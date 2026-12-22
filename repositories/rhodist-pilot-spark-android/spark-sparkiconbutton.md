---
name: SparkIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 78.2
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - focus management
  - input defaults
  - semantic elements
  - simple functions
  - small files
  - state coverage
  - text overflow handling
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkIconButton"]{0.7059, 1.0000, 0.9500, 0.6875, 0.8923, 0.0000, 0.8042, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: loading. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **File size.** The component is 1495 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["AnimatedContent"] --> c["SparkIconButton"]
  p1["TooltipBox"] --> c
  c --> u0["IconButtonContrast"]
  c --> u1["IconButtonFilled"]
  c --> u2["IconButtonGhost"]
  c --> u3["IconButtonOutlined"]
  c --> u4["IconButtonTinted"]
  c --> u5["RouteToRebrandedIconButton"]
```

**Components built on SparkIconButton**

- [IconButtonContrast](spark-iconbuttoncontrast.md)
- [IconButtonFilled](spark-iconbuttonfilled.md)
- [IconButtonGhost](spark-iconbuttonghost.md)
- [IconButtonOutlined](spark-iconbuttonoutlined.md)
- [IconButtonTinted](spark-iconbuttontinted.md)
- [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md)

## Similarity

```mermaid
quadrantChart
    title SparkIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    RouteToRebrandedIconButton: [0.39, 0.56]
    IconButtonBellShakeScenario: [0.38, 0.22]
    IconButtonContrast: [0.38, 0.74]
    IconButtonFilled: [0.38, 0.73]
    IconButtonGhost: [0.38, 0.74]
    IconButtonOutlined: [0.38, 0.73]
    IconButtonTinted: [0.38, 0.73]
    Popover: [0.38, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) | spark-catalog | Jetpack Compose | 61.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonFilled](spark-iconbuttonfilled.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonGhost](spark-iconbuttonghost.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonTinted](spark-iconbuttontinted.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [Popover](spark-popover.md) | spark | Jetpack Compose | 83.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
