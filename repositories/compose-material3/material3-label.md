---
name: Label
repository: compose/material3
source: commonMain/androidx/compose/material3/Label.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.55
findings:
  - component description
  - error containment
  - few runtime dependencies
  - input defaults
  - input naming
  - loading state handling
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Label

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Label
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Label"]{1.0000, 1.0000, 0.7778, 0.5714, 0.5477, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: label (slot), content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BasicTooltipBox"] --> c["Label"]
  p1["HandleInteractions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Label
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Label: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicTooltipBox · foundation: [0.36, 0.49]
    BasicTooltipBox · material3: [0.36, 0.47]
    BasicTooltipBoxAndroid: [0.36, 0.54]
    TooltipPopup · foundation: [0.28, 0.32]
    TooltipPopup · material3: [0.28, 0.35]
    Slider.Value: [0.23, 0.33]
    WaRandomContent: [0.23, 0.25]
    Announce: [0.23, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicTooltipBox · foundation](../compose-foundation/foundation-basictooltipbox.md) | foundation | Jetpack Compose | 85.1 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [BasicTooltipBox · material3](material3-basictooltipbox.md) | material3 | Jetpack Compose | 83.7 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [BasicTooltipBoxAndroid](../compose-foundation/foundation-basictooltipboxandroid.md) | foundation | Jetpack Compose | 87.9 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [TooltipPopup · foundation](../compose-foundation/foundation-tooltippopup.md) | foundation | Jetpack Compose | 74.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [TooltipPopup · material3](material3-tooltippopup.md) | material3 | Jetpack Compose | 76.4 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Only this one can announce changes and carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
