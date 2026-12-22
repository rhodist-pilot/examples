---
name: ConfiguredButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/ButtonsConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 66.16
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - spacing tokens
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ConfiguredButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredButton"]{1.0000, 0.5382, 0.8571, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style, buttonText, onClick, isLoading, size, intent, isEnabled, icon, iconSide, modifier. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isLoading / isEnabled. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ButtonContrast"] --> c["ConfiguredButton"]
  p1["ButtonFilled"] --> c
  p2["ButtonGhost"] --> c
  p3["ButtonOutlined"] --> c
  p4["ButtonTinted"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.68, 0.80]
    ButtonContrast: [0.66, 0.91]
    ButtonFilled: [0.66, 0.95]
    ButtonGhost: [0.66, 0.94]
    ButtonIntentScenario: [0.66, 0.41]
    ButtonLoadingScenario: [0.66, 0.41]
    ButtonOutlined: [0.66, 0.79]
    ButtonStaticScenario: [0.66, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
