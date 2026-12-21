---
name: TabGroup
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/tabs/tabs.ts
framework: Vue
written or installed: written
owner: none
score: 78.82
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - FocusSentinel
  - SparkChip
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabGroup"]{1.0000, 0.9375, 0.0714, 0.8000, 1.0000, 0.7078, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, selectedIndex, defaultIndex, vertical, manual, onChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 452 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["FocusSentinel"] --> c["TabGroup"]
  c --> u0["SimpleTabs"]
  c --> u1["Tabs"]
  c --> u2["TabsInDialog"]
```

**Components built on TabGroup**

- [SimpleTabs](playground-vue-simpletabs.md)
- [Tabs](playground-vue-tabs.md)
- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title TabGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusSentinel: [0.81, 0.43]
    SparkChip: [0.80, 0.54]
    ButtonUIView: [0.72, 0.47]
    SliderHandleUIControlDeprecated: [0.72, 0.44]
    AccordionMultiTestControlled: [0.63, 0.48]
    AccordionSingleTestControlled: [0.63, 0.44]
    ParentOutroTest: [0.62, 0.44]
    TooltipTriggerTeardownTest: [0.62, 0.41]
```

The most similar is FocusSentinel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusSentinel](headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden, appear only sometimes and show content, and have a button that can be pressed. | Not found in either: what it is made of. |
| [SparkChip](../rhodist-pilot-spark-ios/sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one can show content. Not found in this one: what it is made of. |
| [ButtonUIView](../rhodist-pilot-spark-ios/spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is made of. |
| [SliderHandleUIControlDeprecated](../rhodist-pilot-spark-ios/spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is made of. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | Only this one can be hidden. Not found in this one: what it is made of. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | Only this one can be hidden. Not found in this one: what it is made of. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden and show content. Not found in this one: what it is made of. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can be hidden and show content. Not found in this one: what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
