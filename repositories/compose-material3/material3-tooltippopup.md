---
name: TooltipPopup
repository: compose/material3
source: commonMain/androidx/compose/material3/internal/BasicTooltip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 76.4
findings:
  - component description
  - controlled uncontrolled support
  - element access
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TooltipPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TooltipPopup"]{1.0000, 1.0000, 0.7143, 0.0000, 0.4286, 0.9650, 1.0000, 0.7500, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: positionProvider, state, onDismissRequest, scope, focusable, forceKeyboardFocusable, content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 336 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Popup"] --> c["TooltipPopup"]
  c --> u0["BasicTooltipBox"]
```

**Components built on TooltipPopup**

- [BasicTooltipBox](material3-basictooltipbox.md)

## Similarity

```mermaid
quadrantChart
    title TooltipPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipPopup · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipPopup · foundation: [0.29, 0.47]
    BasicTooltipBox · foundation: [0.28, 0.65]
    BasicTooltipBox · material3: [0.28, 0.62]
    BasicTooltipBoxAndroid: [0.28, 0.69]
    Label: [0.28, 0.65]
    NavigationMenu: [0.21, 0.51]
    SelectGroup: [0.21, 0.40]
    Toast: [0.19, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipPopup · foundation](../compose-foundation/foundation-tooltippopup.md) | foundation | Jetpack Compose | 74.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Not found in either: what it is for. |
| [BasicTooltipBox · foundation](../compose-foundation/foundation-basictooltipbox.md) | foundation | Jetpack Compose | 85.1 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBox · foundation can appear only sometimes. Not found in either: what it is for. |
| [BasicTooltipBox · material3](material3-basictooltipbox.md) | material3 | Jetpack Compose | 83.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBox · material3 can appear only sometimes. Not found in either: what it is for. |
| [BasicTooltipBoxAndroid](../compose-foundation/foundation-basictooltipboxandroid.md) | foundation | Jetpack Compose | 87.9 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only BasicTooltipBoxAndroid can appear only sometimes. Not found in either: what it is for. |
| [Label](material3-label.md) | material3 | Jetpack Compose | 85.5 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only Label can appear only sometimes. Not found in either: what it is for. |
| [NavigationMenu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 76.9 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can announce changes. Not found in this one: what it is for. |
| [SelectGroup](../rhodist-pilot-primitives/radix-ui-react-select-selectgroup.md) | @radix-ui/react-select | React | 70.3 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can announce changes. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both can announce changes, carry a label and show content. | Only this one can appear elsewhere on the page. Only Toast has a button that can be pressed, and has a button in a status and text in a status. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
