---
name: ChipDashed
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipDashed.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.39
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - input naming
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AppButton
  - FilledIconButton
  - IconButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ChipDashed

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipDashed
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ChipDashed"]{1.0000, 1.0000, 0.8750, 0.5694, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: leadingIcon, trailingIcon. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: leadingIcon (slot), trailingIcon (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipDashed
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipDashed: [0.93, 0.50] radius: 8, color: #1a7f37
    FilledIconButton: [0.85, 0.46]
    IconButton: [0.85, 0.46]
    AppButton: [0.77, 0.10]
    Action: [0.66, 0.31]
    Submit: [0.66, 0.31]
    ButtonContainerView: [0.66, 0.35]
    ChipOutlined: [0.66, 0.43]
    ChipTinted: [0.66, 0.43]
```

The most similar is FilledIconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilledIconButton](spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | — |
| [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | — |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only AppButton can appear only sometimes, and has text in a button. |
| [Action](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-action.md) | @fixture/feature-rendered-by-tag | Angular | 77.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only this one has a button that can be pressed. |
| [Submit](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-submit.md) | @fixture/feature-rendered-by-tag | Angular | 77.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only this one has a button that can be pressed. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can show content, and has room for content in a button. |
| [ChipOutlined](spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can show content, and has room for content in a button. |
| [ChipTinted](spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can show content, and has room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
