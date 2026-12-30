---
name: ExternalOverlayTrigger
repository: rhodist-pilot/primitives
source: apps/storybook/stories/external-overlay.tsx
framework: React
written or installed: written
owner: none
score: 70.06
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - labels from page
  - ssr compatibility
  - style overrides
  - test existence
  - usage guidance
very similar components:
  - BaseAction
  - Button · @fixture/feature-react-composition
  - Button · docs
  - Button · playground-vue
  - ExtendedFloatingActionButton
  - IconButton
  - LargeFloatingActionButton
  - SaveButton
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ExternalOverlayTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExternalOverlayTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ExternalOverlayTrigger"]{0.8125, 1.0000, 0.8000, 0.4375, 0.0000, 0.4286, 1.0000, 1.0000, 1.0000, 1.0000, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ExternalOverlayTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExternalOverlayTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.62]
    Button · docs: [0.81, 0.49]
    Button · playground-vue: [0.81, 0.41]
    Button · fixture/feature-react-composition: [0.81, 0.56]
    ExtendedFloatingActionButton: [0.81, 0.83]
    IconButton: [0.81, 0.72]
    LargeFloatingActionButton: [0.81, 0.76]
    SaveButton: [0.81, 0.48]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](../compose-material3/material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [LargeFloatingActionButton](../compose-material3/material3-largefloatingactionbutton.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [SaveButton](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-savebutton.md) | @fixture/feature-rendered-by-tag | Vue | 69.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
