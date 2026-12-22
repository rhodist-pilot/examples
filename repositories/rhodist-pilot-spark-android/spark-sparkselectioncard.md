---
name: SparkSelectionCard
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkSelectionCard.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.86
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input naming
  - small files
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkSelectionCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSelectionCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSelectionCard"]{1.0000, 1.0000, 0.8222, 0.6875, 0.8923, 0.0000, 0.9886, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: toggle (slot), content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 341 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SelectionCardContainer"] --> c["SparkSelectionCard"]
  c --> u0["Card · spark"]
  c --> u1["Card · spark"]
  c --> u2["Card · spark"]
```

**Components built on SparkSelectionCard**

- [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md)
- [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md)
- [Card · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md)

## Similarity

```mermaid
quadrantChart
    title SparkSelectionCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSelectionCard: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.07]
    AccordionContent: [0.36, 0.17]
    AccordionItem: [0.36, 0.18]
    AlertDialogContent: [0.36, 0.10]
    AlertDialogOverlay: [0.36, 0.26]
    AnchorAdapter: [0.36, 0.24]
    AnimatedNavigationItem: [0.36, 0.29]
    AnimatedNavigationItemLayout: [0.36, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
