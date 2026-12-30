---
name: Button
repository: rhodist-pilot/known-components
source: feature-react-composition/src/Button/Button.tsx
framework: React
written or installed: written
owner: none
score: 73.89
findings:
  - color tokens
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - usage examples
very similar components:
  - BaseAction
  - Button · docs
  - Button · playground-vue
  - ExtendedFloatingActionButton
  - ExternalOverlayTrigger
  - IconButton
  - LargeFloatingActionButton
  - SaveButton
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 0.8336, 0.9167, 0.4524, 0.0000, 0.9286, 1.0000, 1.0000, 0.6667, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: className, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 8 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["Button"] --> u0["Dialog"]
  c --> u1["Toggle"]
```

**Components built on Button**

- [Dialog](fixture-feature-react-composition-dialog.md)
- [Toggle](fixture-feature-react-composition-toggle.md)

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · fixture/feature-react-composition: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.55]
    Button · docs: [0.81, 0.43]
    Button · playground-vue: [0.81, 0.35]
    ExtendedFloatingActionButton: [0.81, 0.77]
    ExternalOverlayTrigger: [0.81, 0.44]
    IconButton: [0.81, 0.65]
    LargeFloatingActionButton: [0.81, 0.70]
    SaveButton: [0.81, 0.42]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) | @repo/storybook | React | 70.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](../compose-material3/material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [LargeFloatingActionButton](../compose-material3/material3-largefloatingactionbutton.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [SaveButton](fixture-feature-rendered-by-tag-savebutton.md) | @fixture/feature-rendered-by-tag | Vue | 69.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
