---
name: SaveButton
repository: rhodist-pilot/known-components
source: feature-rendered-by-tag/src/SaveButton.vue
framework: Vue
written or installed: written
owner: none
score: 69.11
findings:
  - changelog
  - component description
  - edge case coverage
  - input defaults
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BaseAction
  - Button · @fixture/feature-react-composition
  - Button · docs
  - Button · playground-vue
  - ExtendedFloatingActionButton
  - ExternalOverlayTrigger
  - IconButton
  - LargeFloatingActionButton
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SaveButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SaveButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SaveButton"]{1.0000, 0.8000, 0.4286, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["base-action"] --> c["SaveButton"]
```

## Similarity

```mermaid
quadrantChart
    title SaveButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SaveButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.63]
    Button · docs: [0.81, 0.51]
    Button · playground-vue: [0.81, 0.43]
    Button · fixture/feature-react-composition: [0.81, 0.58]
    ExtendedFloatingActionButton: [0.81, 0.85]
    ExternalOverlayTrigger: [0.81, 0.52]
    IconButton: [0.81, 0.73]
    LargeFloatingActionButton: [0.81, 0.78]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) | @repo/storybook | React | 70.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](../compose-material3/material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [LargeFloatingActionButton](../compose-material3/material3-largefloatingactionbutton.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
