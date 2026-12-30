---
name: PopoverOverlay
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/popover/popover.ts
framework: Vue
written or installed: written
owner: none
score: 81.36
findings:
  - component description
  - edge case coverage
  - few todos
  - input documentation
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PopoverOverlay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverOverlay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverOverlay"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.5947, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 33 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 679 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 48.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PopoverOverlay"] --> u0["Popover"]
```

**Components built on PopoverOverlay**

- [Popover](playground-vue-popover.md)

## Similarity

```mermaid
quadrantChart
    title PopoverOverlay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverOverlay: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIView: [0.30, 0.43]
    SliderHandleUIControlDeprecated: [0.30, 0.40]
    FocusSentinel: [0.28, 0.38]
    TabGroup: [0.28, 0.46]
    SparkChip: [0.27, 0.50]
    DialogOverlay: [0.22, 0.54]
    SparkAwarenessCard: [0.21, 0.50]
    ScrollAreaScrollbar: [0.20, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIView](../rhodist-pilot-spark-ios/spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both can be hidden and be pressed. | Only this one can show content. Not found in this one: what it is for and what it is made of. |
| [SliderHandleUIControlDeprecated](../rhodist-pilot-spark-ios/spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both can be hidden and be pressed. | Only this one can show content. Not found in this one: what it is for and what it is made of. |
| [FocusSentinel](headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both can be hidden, be pressed and show content. | Only FocusSentinel can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in FocusSentinel: what it is made of. |
| [TabGroup](headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both can be hidden, be pressed and show content. | Only TabGroup can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in TabGroup: what it is made of. |
| [SparkChip](../rhodist-pilot-spark-ios/sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both can be hidden and be pressed. | Only this one can show content. Only SparkChip can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [DialogOverlay](headlessui-vue-dialogoverlay.md) | @headlessui/vue | Vue | 83.7 | Both can be hidden, be pressed and show content. | Not found in either: what it is for and what it is made of. |
| [SparkAwarenessCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can be hidden and be pressed. | Only this one can show content. Only SparkAwarenessCard can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SparkAwarenessCard: what it is for. |
| [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) | @base-ui/react | React | 84.8 | Both can be hidden, be pressed and show content. | Only ScrollAreaScrollbar can appear only sometimes. Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
