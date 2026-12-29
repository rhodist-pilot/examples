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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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
