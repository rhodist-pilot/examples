---
name: RouteToRebrandedButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonStyleMapper.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.6
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseSparkButton
  - ButtonContrast
  - ButtonFilled
  - ButtonGhost
  - ButtonIntentScenario
  - ButtonLoadingScenario
  - ButtonOutlined
  - ButtonStaticScenario
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RouteToRebrandedButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RouteToRebrandedButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RouteToRebrandedButton"]{1.0000, 1.0000, 0.8964, 0.0714, 0.8923, 0.0000, 0.9375, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: variant, onClick, modifier, size, enabled, icon, iconSide, isLoading, interactionSource, atEnd, content. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkButtonUnderlined"] --> c["RouteToRebrandedButton"]
  c --> u0["ButtonContrast"]
  c --> u1["ButtonFilled"]
  c --> u2["ButtonGhost"]
  c --> u3["ButtonOutlined"]
  c --> u4["ButtonTinted"]
```

**Components built on RouteToRebrandedButton**

- [ButtonContrast](spark-buttoncontrast.md)
- [ButtonFilled](spark-buttonfilled.md)
- [ButtonGhost](spark-buttonghost.md)
- [ButtonOutlined](spark-buttonoutlined.md)
- [ButtonTinted](spark-buttontinted.md)

## Similarity

```mermaid
quadrantChart
    title RouteToRebrandedButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RouteToRebrandedButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.84, 0.54]
    ButtonContrast: [0.82, 0.65]
    ButtonFilled: [0.82, 0.70]
    ButtonGhost: [0.82, 0.69]
    ButtonIntentScenario: [0.82, 0.15]
    ButtonLoadingScenario: [0.82, 0.15]
    ButtonOutlined: [0.82, 0.54]
    ButtonStaticScenario: [0.82, 0.15]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
