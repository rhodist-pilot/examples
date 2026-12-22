---
name: FocusSentinel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/internal/focus-sentinel.ts
framework: Vue
written or installed: written
owner: none
score: 74.39
findings:
  - component description
  - composed content
  - edge case coverage
  - input documentation
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - SparkChip
  - TabGroup
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FocusSentinel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusSentinel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FocusSentinel"]{1.0000, 1.0000, 1.0000, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onFocus. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["FocusSentinel"]
  c --> u0["TabGroup"]
```

**Components built on FocusSentinel**

- [TabGroup](headlessui-vue-tabgroup.md)

## Similarity

```mermaid
quadrantChart
    title FocusSentinel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusSentinel: [0.93, 0.50] radius: 8, color: #1a7f37
    TabGroup: [0.81, 0.57]
    SparkChip: [0.80, 0.62]
    ButtonUIView: [0.72, 0.55]
    SliderHandleUIControlDeprecated: [0.72, 0.52]
    AccordionMultiTestControlled: [0.63, 0.55]
    AccordionSingleTestControlled: [0.63, 0.51]
    ParentOutroTest: [0.62, 0.52]
    TooltipTriggerTeardownTest: [0.62, 0.48]
```

The most similar is TabGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabGroup](headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden, appear only sometimes and show content, and have a button that can be pressed. | Not found in either: what it is made of. |
| [SparkChip](../rhodist-pilot-spark-ios/sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one can show content. Not found in this one: what it is made of. |
| [ButtonUIView](../rhodist-pilot-spark-ios/spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is made of. |
| [SliderHandleUIControlDeprecated](../rhodist-pilot-spark-ios/spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is made of. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | Only this one can be hidden. Not found in this one: what it is made of. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | Only this one can be hidden. Not found in this one: what it is made of. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden and show content. Not found in this one: what it is made of. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden and show content. Not found in this one: what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
