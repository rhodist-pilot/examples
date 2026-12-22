---
name: TooltipPopup
repository: compose/foundation
source: commonMain/androidx/compose/foundation/BasicTooltip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.66
findings:
  - component description
  - element access
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - style overrides
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TooltipPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TooltipPopup"]{1.0000, 1.0000, 0.6000, 0.0000, 0.5714, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: positionProvider, state, scope, focusable, content. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Popup"] --> c["TooltipPopup"]
  c --> u0["BasicTooltipBox"]
```

**Components built on TooltipPopup**

- [BasicTooltipBox](foundation-basictooltipbox.md)

## Similarity

```mermaid
quadrantChart
    title TooltipPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipPopup · foundation: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipPopup · material3: [0.29, 0.53]
    BasicTooltipBox · foundation: [0.28, 0.67]
    BasicTooltipBox · material3: [0.28, 0.65]
    BasicTooltipBoxAndroid: [0.28, 0.72]
    Label: [0.28, 0.68]
    NavigationMenu: [0.21, 0.56]
    SelectGroup: [0.21, 0.44]
    Toast: [0.19, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipPopup · material3](../compose-material3/material3-tooltippopup.md) | material3 | Jetpack Compose | 76.4 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Not found in either: what it is for. |
| [BasicTooltipBox · foundation](foundation-basictooltipbox.md) | foundation | Jetpack Compose | 85.1 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBox · foundation can appear only sometimes. Not found in either: what it is for. |
| [BasicTooltipBox · material3](../compose-material3/material3-basictooltipbox.md) | material3 | Jetpack Compose | 83.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBox · material3 can appear only sometimes. Not found in either: what it is for. |
| [BasicTooltipBoxAndroid](foundation-basictooltipboxandroid.md) | foundation | Jetpack Compose | 87.9 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBoxAndroid can appear only sometimes. Not found in either: what it is for. |
| [Label](../compose-material3/material3-label.md) | material3 | Jetpack Compose | 85.5 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only Label can appear only sometimes. Not found in either: what it is for. |
| [NavigationMenu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can announce changes. Not found in this one: what it is for. |
| [SelectGroup](../rhodist-pilot-primitives/radix-ui-react-select-selectgroup.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can announce changes. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both can announce changes, carry a label and show content. | Only this one can appear elsewhere on the page. Only Toast has a button that can be pressed, and has a button in a status and text in a status. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
