---
name: ExtendedFloatingActionButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/FloatingActionButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.88
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input naming
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseAction
  - Button · @fixture/feature-react-composition
  - Button · docs
  - Button · playground-vue
  - ExternalOverlayTrigger
  - IconButton
  - LargeFloatingActionButton
  - SaveButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ExtendedFloatingActionButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExtendedFloatingActionButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ExtendedFloatingActionButton"]{1.0000, 1.0000, 0.9167, 0.6250, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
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
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ExtendedFloatingActionButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExtendedFloatingActionButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.29]
    Button · docs: [0.81, 0.16]
    Button · playground-vue: [0.81, 0.08]
    Button · fixture/feature-react-composition: [0.81, 0.23]
    ExternalOverlayTrigger: [0.81, 0.17]
    IconButton: [0.81, 0.39]
    LargeFloatingActionButton: [0.81, 0.43]
    SaveButton: [0.81, 0.15]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) | @repo/storybook | React | 70.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](../compose-material3/material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [LargeFloatingActionButton](../compose-material3/material3-largefloatingactionbutton.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [SaveButton](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-savebutton.md) | @fixture/feature-rendered-by-tag | Vue | 69.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
