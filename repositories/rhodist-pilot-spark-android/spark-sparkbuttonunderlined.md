---
name: SparkButtonUnderlined
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonUnderlined.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.39
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - shadow tokens
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseSparkButton
  - SparkButtonAi
  - SparkButtonBoost
  - SparkButtonContrast
  - SparkButtonDanger
  - SparkButtonGhost
  - SparkButtonPrimary
  - SparkButtonSecondary
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkButtonUnderlined

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkButtonUnderlined
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkButtonUnderlined"]{1.0000, 0.7433, 0.9107, 0.5750, 0.8923, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: atEnd, content. _Effort: small._

#### Design Token Compliance

- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSparkButton"] --> c["SparkButtonUnderlined"]
  c --> u0["RouteToRebrandedButton"]
```

**Components built on SparkButtonUnderlined**

- [RouteToRebrandedButton](spark-routetorebrandedbutton.md)

## Similarity

```mermaid
quadrantChart
    title SparkButtonUnderlined
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkButtonUnderlined: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.85, 0.50]
    SparkButtonAi: [0.82, 0.56]
    SparkButtonBoost: [0.82, 0.53]
    SparkButtonContrast: [0.82, 0.61]
    SparkButtonDanger: [0.82, 0.48]
    SparkButtonGhost: [0.82, 0.61]
    SparkButtonPrimary: [0.82, 0.59]
    SparkButtonSecondary: [0.82, 0.59]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonAi](spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
