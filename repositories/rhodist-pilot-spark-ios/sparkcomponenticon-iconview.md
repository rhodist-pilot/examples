---
name: IconView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Icon/Sources/Core/View/Deprecated/IconView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.89
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - input documentation
  - input naming
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# IconView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["IconView"]{1.0000, 0.8000, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: iconImage. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: iconImage (slot). _Effort: large._

## Similarity

```mermaid
quadrantChart
    title IconView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconView: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.09, 0.34]
    Accordion: [0.09, 0.17]
    AccordionContent: [0.09, 0.27]
    AccordionItem: [0.09, 0.28]
    Affix · antd: [0.09, 0.46]
    Affix · naive-ui: [0.09, 0.23]
    Ai: [0.09, 0.58]
    AlertDescription: [0.09, 0.06]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both have room for content. | Only A can show content. Not found in either: what it is for. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both have room for content. | Only Accordion can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both have room for content. | Only AccordionContent can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both have room for content. | Only AccordionItem can appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · antd](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both have room for content. | Only Affix · antd can be hidden, appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · naive-ui](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both have room for content. | Only Affix · naive-ui can show content. Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both have room for content. | Only Ai can show content. Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both have room for content. | Only AlertDescription can show content. Not found in either: what it is for. |
