---
name: SparkInputOTP
repository: rhodist-pilot/spark-ios
source: Modules/Components/InputOTP/Sources/Core/View/Public/SparkInputOTP.swift
framework: SwiftUI
written or installed: written
owner: none
score: 79.13
findings:
  - accessibility tests
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - interaction tests
  - keyboard operability
  - pluralization
  - semantic elements
  - style overrides
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkInputOTP

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkInputOTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkInputOTP"]{0.8421, 1.0000, 0.9286, 0.7857, 0.4462, 1.0000, 1.0000, 1.0000, 0.0000, 0.5000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["InputOTPSlot"] --> c["SparkInputOTP"]
  p1["SparkHStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkInputOTP
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkInputOTP: [0.93, 0.50] radius: 8, color: #1a7f37
    InputField: [0.46, 0.55]
    TextField: [0.46, 0.50]
    PasswordToggleFieldInput: [0.46, 0.43]
    WaTextarea: [0.45, 0.40]
    NumberFieldInput: [0.45, 0.50]
    Stepper.Input: [0.45, 0.44]
    NzSelectSearch: [0.44, 0.32]
    Input: [0.43, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, react to focus, be disabled and change a value. | Only this one can describe its value in words and carry a description, and has a text field that can suggest entries. Only InputField can appear elsewhere on the page, and has a text field that can respond to keys and be read-only. |
| [TextField](sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, react to focus, change a value and hold a value. | Only this one can describe its value in words and carry a description, and has a text field that can suggest entries. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can suggest entries, react to focus, change a value and hold a value. | Only this one can describe its value in words and carry a description, and has a text field that can ask for a kind of keyboard. |
| [WaTextarea](../rhodist-pilot-webawesome/awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both can carry a description, and have a text field that can ask for a kind of keyboard, suggest entries and react to focus. | Only this one can describe its value in words, and has text in a list. Only WaTextarea has a text field that can work in a form, be required and set how many lines it shows. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, suggest entries, react to focus and be disabled. | Only this one can describe its value in words, carry a description and announce changes. Only NumberFieldInput has a text field that can react to pasting, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can ask for a kind of keyboard, suggest entries, react to focus and be disabled. | Only this one can describe its value in words, carry a description and announce changes. Only Stepper.Input has a text field that can react to pasting, be required and be marked invalid. |
| [NzSelectSearch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both are text fields. Both have a text field that can suggest entries, be disabled, change a value and hold a value. | Only this one can describe its value in words, and has a text field that can ask for a kind of keyboard and react to focus. Only NzSelectSearch has a text field that can take focus when shown. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a text field that can suggest entries, react to focus, change a value and hold a value. | Only this one can describe its value in words and carry a description, and has a text field that can ask for a kind of keyboard. Only Input has a text field that can respond to keys, and has a button that can take focus and show content. |
