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
rhodist version: source-253f0ffe9790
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

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
