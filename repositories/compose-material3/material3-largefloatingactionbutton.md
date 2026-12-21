---
name: LargeFloatingActionButton
repository: compose/material3
source: commonMain/androidx/compose/material3/FloatingActionButton.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.85
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - loading state handling
  - no dead code
  - small files
  - tree shakability
very similar components:
  - BaseAction
  - Button · @fixture/feature-react-composition
  - Button · docs
  - Button · playground-vue
  - ExtendedFloatingActionButton
  - ExternalOverlayTrigger
  - IconButton
  - SaveButton
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# LargeFloatingActionButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LargeFloatingActionButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["LargeFloatingActionButton"]{1.0000, 1.0000, 0.8889, 0.5714, 0.5477, 0.6811, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 6 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Dead code.** Remove the 18 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **File size.** The component is 548 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title LargeFloatingActionButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LargeFloatingActionButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.36]
    Button · docs: [0.81, 0.23]
    Button · playground-vue: [0.81, 0.15]
    Button · fixture/feature-react-composition: [0.81, 0.30]
    ExtendedFloatingActionButton: [0.81, 0.57]
    ExternalOverlayTrigger: [0.81, 0.24]
    IconButton: [0.81, 0.45]
    SaveButton: [0.81, 0.22]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) | @repo/storybook | React | 70.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [SaveButton](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-savebutton.md) | @fixture/feature-rendered-by-tag | Vue | 69.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
