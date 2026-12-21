---
name: DialogOverlay
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/dialog/dialog.ts
framework: Vue
written or installed: written
owner: none
score: 83.72
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DialogOverlay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogOverlay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogOverlay"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7192, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 47. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 411 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65003 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9659 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DialogOverlay"] --> u0["TabsInDialog"]
```

**Components built on DialogOverlay**

- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title DialogOverlay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogOverlay: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIView: [0.30, 0.39]
    SliderHandleUIControlDeprecated: [0.30, 0.36]
    FocusSentinel: [0.28, 0.34]
    TabGroup: [0.28, 0.42]
    SparkChip: [0.27, 0.46]
    PopoverOverlay: [0.22, 0.46]
    SparkAwarenessCard: [0.21, 0.46]
    ScrollAreaScrollbar: [0.20, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIView](../rhodist-pilot-spark-ios/spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both can be hidden and be pressed. | Only this one can show content. Not found in this one: what it is for and what it is made of. |
| [SliderHandleUIControlDeprecated](../rhodist-pilot-spark-ios/spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both can be hidden and be pressed. | Only this one can show content. Not found in this one: what it is for and what it is made of. |
| [FocusSentinel](headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both can be hidden, be pressed and show content. | Only FocusSentinel can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in FocusSentinel: what it is made of. |
| [TabGroup](headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both can be hidden, be pressed and show content. | Only TabGroup can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in TabGroup: what it is made of. |
| [SparkChip](../rhodist-pilot-spark-ios/sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both can be hidden and be pressed. | Only this one can show content. Only SparkChip can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [PopoverOverlay](headlessui-vue-popoveroverlay.md) | @headlessui/vue | Vue | 81.4 | Both can be hidden, be pressed and show content. | Not found in either: what it is for and what it is made of. |
| [SparkAwarenessCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can be hidden and be pressed. | Only this one can show content. Only SparkAwarenessCard can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SparkAwarenessCard: what it is for. |
| [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) | @base-ui/react | React | 83.8 | Both can be hidden, be pressed and show content. | Only ScrollAreaScrollbar can appear only sometimes. Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
