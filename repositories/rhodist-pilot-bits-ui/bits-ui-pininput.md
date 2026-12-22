---
name: PinInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/pin-input/components/pin-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.93
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PinInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PinInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PinInput"]{1.0000, 1.0000, 0.6476, 0.2563, 0.0000, 0.7857, 0.9167, 1.0000, 0.7500, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, pattern, inputmode, class, autocomplete. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 83.9 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title PinInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PinInput: [0.93, 0.50] radius: 8, color: #1a7f37
    OTPFieldInput: [0.60, 0.58]
    NzInputOtp: [0.57, 0.47]
    NumberFieldInput: [0.56, 0.62]
    Stepper.Input: [0.56, 0.56]
    InputField: [0.50, 0.67]
    OneTimePasswordFieldInput: [0.49, 0.54]
    SlotTextArea: [0.48, 0.47]
    TextField: [0.45, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can check a pattern, react to pasting, ask for a kind of keyboard and suggest entries. | Only this one can show content, has a text field that can react to hover, and has room for content. Only OTPFieldInput has a text field that can be pressed, carry a label and work in a form. |
| [NzInputOtp](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) | ng-zorro-antd | Angular | 70.0 | Both are text fields. Both have a text field that can react to pasting, limit its length, respond to keys and react to focus. | Only this one has a text field that can react to hover, check a pattern and ask for a kind of keyboard. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a text field that can react to hover, check a pattern and limit its length. Only NumberFieldInput has a text field that can carry a label, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a text field that can react to hover, check a pattern and limit its length. Only Stepper.Input has a text field that can carry a label, be required and be marked invalid. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, respond to keys, react to focus and be disabled. | Only this one has a text field that can react to hover, check a pattern and react to pasting. Only InputField can appear elsewhere on the page, and has a text field that can carry a label and be read-only. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can check a pattern, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a text field that can react to hover and react to pasting. Only OneTimePasswordFieldInput has a text field that can be pressed and carry a label, and has text that can react to focus. |
| [SlotTextArea](../ant-design-x/ant-design-x-slottextarea.md) | @ant-design/x | React | 70.3 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover, check a pattern and ask for a kind of keyboard. Only SlotTextArea can appear elsewhere on the page, and has a text field that can show content and take focus. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, react to focus, change a value and hold a value. | Only this one has a text field that can react to hover, check a pattern and react to pasting. |
