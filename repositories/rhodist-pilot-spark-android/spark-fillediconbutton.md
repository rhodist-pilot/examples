---
name: FilledIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 86.94
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input naming
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AppButton
  - ChipDashed
  - IconButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FilledIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilledIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FilledIconButton"]{1.0000, 1.0000, 0.9167, 0.3571, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

## Similarity

```mermaid
quadrantChart
    title FilledIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilledIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipDashed: [0.85, 0.54]
    IconButton: [0.85, 0.50]
    AppButton: [0.77, 0.14]
    Action: [0.66, 0.35]
    Submit: [0.66, 0.35]
    ButtonContainerView: [0.66, 0.39]
    ChipOutlined: [0.66, 0.47]
    ChipTinted: [0.66, 0.47]
```

The most similar is ChipDashed. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipDashed](spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | — |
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
