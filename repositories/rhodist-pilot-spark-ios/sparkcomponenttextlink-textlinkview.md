---
name: TextLinkView
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.86
findings:
  - accessibility tests
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - input naming
  - interaction tests
  - semantic elements
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextLinkView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextLinkView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextLinkView"]{0.9063, 1.0000, 0.7857, 0.5714, 0.3846, 1.0000, 1.0000, 1.0000, 0.3333, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event), image (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TextLinkView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextLinkView: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorTokenItem: [0.52, 0.06]
    ChipView: [0.47, 0.36]
    CheckboxUIView: [0.46, 0.44]
    ClearButton: [0.46, 0.45]
    ButtonNestedSlottable · repo/ssr-testing: [0.44, 0.06]
    ButtonNestedSlottable · repo/ssr-testing: [0.44, 0.06]
    SparkTextLink: [0.43, 0.54]
    ButtonSlottable: [0.43, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorTokenItem](../rhodist-pilot-spark-android/spark-catalog-colortokenitem.md) | spark-catalog | Jetpack Compose | 54.3 | Both can be pressed, and have text that can set how many lines it shows. | Only this one can appear only sometimes. Not found in ColorTokenItem: what it is for. |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both are buttons. Both can appear only sometimes, have a button that can be pressed, and have text in a button. | Only this one has text that can set how many lines it shows. Only ChipView can appear elsewhere on the page. |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can set how many lines it shows. |
| [ClearButton](sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can set how many lines it shows. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can set how many lines it shows. Only ButtonNestedSlottable · @repo/ssr-testing has text that can show content. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can set how many lines it shows. Only ButtonNestedSlottable · @repo/ssr-testing has text that can show content. |
| [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can appear only sometimes, have a button that can be pressed, and have text in a button. | Only this one has text that can set how many lines it shows. Only SparkTextLink can be hidden, and has a button that can carry a label. |
| [ButtonSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can set how many lines it shows. Only ButtonSlottable can show content, and has room for content in a button. |
