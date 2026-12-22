---
name: SliderHandleUIControlDeprecated
repository: rhodist-pilot/spark-ios
source: Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift
framework: UIKit
written or installed: written
owner: none
score: 75.39
findings:
  - accessibility tests
  - button name
  - component description
  - edge case coverage
  - interaction tests
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SliderHandleUIControlDeprecated

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderHandleUIControlDeprecated
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderHandleUIControlDeprecated"]{0.7500, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SliderHandleUIControlDeprecated
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderHandleUIControlDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIView: [0.74, 0.53]
    SparkChip: [0.73, 0.60]
    FocusSentinel: [0.72, 0.48]
    TabGroup: [0.72, 0.56]
    ButtonMainUIView: [0.61, 0.61]
    NzTextCopy: [0.61, 0.40]
    ProgressTrackerAccessibilityUIControl: [0.61, 0.50]
    SparkUICard: [0.61, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIView](spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only ButtonUIView has text. |
| [SparkChip](sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only SparkChip can appear only sometimes. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only FocusSentinel can appear only sometimes and show content. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only TabGroup can appear only sometimes and show content. Not found in TabGroup: what it is made of. |
| [ButtonMainUIView](spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden. |
| [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden. |
| [SparkUICard](spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden. |
