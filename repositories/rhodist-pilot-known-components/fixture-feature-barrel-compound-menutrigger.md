---
name: MenuTrigger
repository: rhodist-pilot/known-components
source: feature-barrel-compound/src/Menu/MenuTrigger.tsx
framework: React
written or installed: written
owner: none
score: 75.74
findings:
  - component description
  - edge case coverage
  - element access
  - labels from page
  - null tolerance
  - style overrides
  - test existence
  - usage examples
very similar components: none
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MenuTrigger"]{0.8421, 1.0000, 0.8333, 0.6875, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title MenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionTrigger: [0.62, 0.63]
    Collapsible.Trigger: [0.62, 0.57]
    CollapsibleTrigger: [0.62, 0.69]
    BaseAction: [0.55, 0.52]
    Button · docs: [0.55, 0.40]
    Button · playground-vue: [0.55, 0.32]
    Button · fixture/feature-react-composition: [0.55, 0.47]
    ExtendedFloatingActionButton: [0.55, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionTrigger](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can open and close, show content and be pressed. | Only this one has room for content in a button. Only AccordionTrigger has a button that can control another part. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can open and close, show content and be pressed. | Only this one has room for content in a button. Only Collapsible.Trigger has a button that can control another part. |
| [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can open and close, show content and be pressed. | Only this one has room for content in a button. Only CollapsibleTrigger has a button that can control another part. |
| [BaseAction](fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can open and close. |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can open and close. |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can open and close. |
| [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can open and close. |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can open and close. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
