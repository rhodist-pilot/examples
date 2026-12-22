---
name: InputOTPSlot
repository: rhodist-pilot/spark-ios
source: Modules/Components/InputOTP/Sources/Core/View/Internal/InputOTPSlot.swift
framework: SwiftUI
written or installed: written
owner: none
score: 78.59
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# InputOTPSlot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputOTPSlot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["InputOTPSlot"]{1.0000, 1.0000, 0.4000, 0.5800, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["InputOTPSlot"] --> u0["SparkInputOTP"]
```

**Components built on InputOTPSlot**

- [SparkInputOTP](sparkcomponentinputotp-sparkinputotp.md)

## Similarity

```mermaid
quadrantChart
    title InputOTPSlot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputOTPSlot: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.12, 0.42]
    AccordionDemo: [0.12, 0.09]
    AccordionDemoCustom: [0.12, 0.22]
    AccordionDemoCustomItem: [0.12, 0.13]
    AccordionDemoMultiple: [0.12, 0.22]
    AccordionDemoSingle: [0.12, 0.22]
    AccordionDemoTransitions: [0.12, 0.09]
    AlertDialog.Description: [0.12, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both have text. | Not found in this one: what it is for. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemo can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [AccordionDemoCustom](../rhodist-pilot-bits-ui/docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoCustom can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both have text. | Only AccordionDemoCustomItem can show content. Not found in either: what it is for. |
| [AccordionDemoMultiple](../rhodist-pilot-bits-ui/docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoMultiple can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoSingle](../rhodist-pilot-bits-ui/docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoSingle can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemoTransitions can appear only sometimes and show content. Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text. | Only AlertDialog.Description has text that can show content. Not found in this one: what it is for. |
