---
name: BasicTooltipBoxAndroid
repository: compose/foundation
source: androidMain/androidx/compose/foundation/BasicTooltip.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 87.91
findings:
  - component description
  - few runtime dependencies
  - input naming
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# BasicTooltipBoxAndroid

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BasicTooltipBoxAndroid
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["BasicTooltipBoxAndroid"]{1.0000, 0.8571, 0.5714, 0.6191, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: tooltip (slot), content (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BasicTooltipBox"] --> c["BasicTooltipBoxAndroid"]
```

## Similarity

```mermaid
quadrantChart
    title BasicTooltipBoxAndroid
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BasicTooltipBoxAndroid: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicTooltipBox · foundation: [0.36, 0.45]
    BasicTooltipBox · material3: [0.36, 0.43]
    Label: [0.36, 0.46]
    TooltipPopup · foundation: [0.28, 0.28]
    TooltipPopup · material3: [0.28, 0.31]
    Slider.Value: [0.23, 0.29]
    WaRandomContent: [0.23, 0.21]
    Announce: [0.23, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicTooltipBox · foundation](foundation-basictooltipbox.md) | foundation | Jetpack Compose | 85.1 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [BasicTooltipBox · material3](../compose-material3/material3-basictooltipbox.md) | material3 | Jetpack Compose | 83.7 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [Label](../compose-material3/material3-label.md) | material3 | Jetpack Compose | 85.5 | Both can announce changes, appear elsewhere on the page, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [TooltipPopup · foundation](foundation-tooltippopup.md) | foundation | Jetpack Compose | 74.7 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [TooltipPopup · material3](../compose-material3/material3-tooltippopup.md) | material3 | Jetpack Compose | 76.4 | Both can announce changes, appear elsewhere on the page, carry a label and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both can announce changes and show content, and have room for content. | Only this one can appear elsewhere on the page, carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Only this one can announce changes and carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
