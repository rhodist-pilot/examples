---
name: ButtonOutlined
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonOutlined.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.85
findings:
  - edge case coverage
  - few hardcoded values
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - shadow tokens
  - theme compatibility
  - tree shakability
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
  - ButtonStaticScenario
  - ButtonTinted
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ButtonOutlined

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonOutlined
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ButtonOutlined"]{1.0000, 0.3200, 0.8984, 0.8296, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Design Token Compliance

- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: atEnd, content. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BaseSparkButton"] --> c["ButtonOutlined"]
  p1["RouteToRebrandedButton"] --> c
  c --> u0["ButtonToggle"]
  c --> u1["ConfiguredButton"]
```

**Components built on ButtonOutlined**

- [ButtonToggle](spark-catalog-buttontoggle.md)
- [ConfiguredButton](spark-catalog-configuredbutton.md)

## Similarity

```mermaid
quadrantChart
    title ButtonOutlined
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonOutlined: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.84, 0.50]
    ButtonContrast: [0.82, 0.62]
    ButtonFilled: [0.82, 0.66]
    ButtonGhost: [0.82, 0.65]
    ButtonIntentScenario: [0.82, 0.11]
    ButtonLoadingScenario: [0.82, 0.11]
    ButtonStaticScenario: [0.82, 0.11]
    ButtonTinted: [0.82, 0.62]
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
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonTinted](spark-buttontinted.md) | spark | Jetpack Compose | 91.0 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
