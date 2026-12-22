---
name: SparkTextLink
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextLink/Sources/Core/View/SparkTextLink.swift
framework: SwiftUI
written or installed: written
owner: none
score: 83.08
findings:
  - accessibility tests
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - input naming
  - interaction tests
  - text overflow handling
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkTextLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkTextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkTextLink"]{1.0000, 1.0000, 0.7857, 0.7857, 0.3846, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event), image (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SparkHStack"] --> c["SparkTextLink"]
```

## Similarity

```mermaid
quadrantChart
    title SparkTextLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkTextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    NzModalClose: [0.71, 0.48]
    CopyCodeButton: [0.69, 0.23]
    AddButton: [0.60, 0.32]
    FocusSentinel: [0.57, 0.36]
    TabGroup: [0.57, 0.43]
    TabItemViewDeprecated: [0.56, 0.46]
    TabSingleItemDeprecated: [0.56, 0.55]
    Carousel.PageIndicator: [0.55, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both have a button that can carry a label and be pressed, and have text in a button. | Only this one can be hidden and appear only sometimes. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one can be hidden, and has text in a button. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one can be hidden, and has text in a button. Only AddButton has a button that can show content. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one has a button that can carry a label. Only FocusSentinel can show content. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one has a button that can carry a label. Only TabGroup can show content. Not found in TabGroup: what it is made of. |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only TabItemViewDeprecated can appear elsewhere on the page. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only TabSingleItemDeprecated can appear elsewhere on the page. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can be hidden and appear only sometimes, and has text in a button. Only Carousel.PageIndicator has a button that can show content, and has room for content in a button. |
