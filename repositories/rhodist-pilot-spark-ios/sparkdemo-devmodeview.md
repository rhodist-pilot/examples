---
name: DevModeView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Other/DevMode/DevModeView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 66.58
findings:
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input documentation
  - spacing tokens
  - style overrides
  - text overflow handling
  - theme compatibility
  - translatable text
  - typed inputs
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DevModeView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DevModeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DevModeView"]{0.2743, 0.6000, 0.4375, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: theme. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: theme. Add a type to each one. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DevModeView"] --> u0["ComponentsView"]
```

**Components built on DevModeView**

- [ComponentsView](sparkdemo-componentsview.md)

## Similarity

```mermaid
quadrantChart
    title DevModeView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DevModeView: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.12, 0.62]
    AccordionDemo: [0.12, 0.29]
    AccordionDemoCustom: [0.12, 0.42]
    AccordionDemoCustomItem: [0.12, 0.33]
    AccordionDemoMultiple: [0.12, 0.42]
    AccordionDemoSingle: [0.12, 0.42]
    AccordionDemoTransitions: [0.12, 0.29]
    AlertDialog.Description: [0.12, 0.61]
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
