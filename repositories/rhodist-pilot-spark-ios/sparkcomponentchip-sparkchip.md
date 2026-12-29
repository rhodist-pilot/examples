---
name: SparkChip
repository: rhodist-pilot/spark-ios
source: Modules/Components/Chip/Sources/Core/View/SwiftUI/SparkChip.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.51
findings:
  - accessibility tests
  - button name
  - controlled uncontrolled support
  - edge case coverage
  - input defaults
  - input naming
  - interaction tests
  - null tolerance
  - usage examples
very similar components:
  - FocusSentinel
  - TabGroup
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkChip"]{0.7500, 1.0000, 0.7381, 0.7857, 0.4154, 1.0000, 1.0000, 1.0000, 0.5556, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), extraContent (slot), icon (slot), label (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ReversibleHStack"] --> c["SparkChip"]
  p1["SparkHStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkChip: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusSentinel: [0.80, 0.38]
    TabGroup: [0.80, 0.46]
    SliderHandleUIControlDeprecated: [0.73, 0.40]
    ButtonUIView: [0.68, 0.43]
    ParentOutroTest: [0.64, 0.40]
    TooltipTriggerTeardownTest: [0.64, 0.36]
    AccordionMultiTestControlled: [0.64, 0.43]
    AccordionSingleTestControlled: [0.64, 0.40]
```

The most similar is FocusSentinel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only FocusSentinel can show content. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only TabGroup can show content. Not found in TabGroup: what it is made of. |
| [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes. |
| [ButtonUIView](spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes. Only ButtonUIView has text. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only AccordionMultiTestControlled can show content. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only AccordionSingleTestControlled can show content. |
