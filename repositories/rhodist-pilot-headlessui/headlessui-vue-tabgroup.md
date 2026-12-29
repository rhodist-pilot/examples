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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, selectedIndex, defaultIndex, vertical, manual, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 452 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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
