---
name: BasicTooltipBox
repository: compose/material3
source: commonMain/androidx/compose/material3/internal/BasicTooltip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 83.69
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# BasicTooltipBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BasicTooltipBox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["BasicTooltipBox"]{1.0000, 0.8542, 0.5079, 0.4286, 0.9650, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismissRequest. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: tooltip (slot), content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 336 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DisposableEffect"] --> c["BasicTooltipBox"]
  p1["TooltipPopup"] --> c
  p2["WrappedAnchor"] --> c
  c --> u0["Label"]
```

**Components built on BasicTooltipBox**

- [Label](material3-label.md)

## Similarity

```mermaid
quadrantChart
    title BasicTooltipBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BasicTooltipBox · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicTooltipBox · foundation: [0.36, 0.52]
    BasicTooltipBoxAndroid: [0.36, 0.57]
    Label: [0.36, 0.53]
    TooltipPopup · foundation: [0.28, 0.35]
    TooltipPopup · material3: [0.28, 0.38]
    Slider.Value: [0.23, 0.36]
    WaRandomContent: [0.23, 0.28]
    Announce: [0.23, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicTooltipBox · foundation](../compose-foundation/foundation-basictooltipbox.md) | foundation | Jetpack Compose | 85.1 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [BasicTooltipBoxAndroid](../compose-foundation/foundation-basictooltipboxandroid.md) | foundation | Jetpack Compose | 87.9 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [Label](material3-label.md) | material3 | Jetpack Compose | 85.5 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [TooltipPopup · foundation](../compose-foundation/foundation-tooltippopup.md) | foundation | Jetpack Compose | 74.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [TooltipPopup · material3](material3-tooltippopup.md) | material3 | Jetpack Compose | 76.4 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Only this one can announce changes and carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
