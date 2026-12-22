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
rhodist version: source-28849daf2d67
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

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event), extraContent (slot), icon (slot), label (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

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
