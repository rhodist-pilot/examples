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
rhodist version: source-104857db1256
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

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), image (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
