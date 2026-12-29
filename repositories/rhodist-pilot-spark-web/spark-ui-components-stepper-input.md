---
name: Stepper.Input
repository: rhodist-pilot/spark-web
source: packages/components/src/stepper/StepperInput.tsx
framework: React
written or installed: written
owner: none
score: 75.33
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - NumberFieldInput
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Stepper.Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Stepper.Input
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Stepper.Input"]{1.0000, 0.8333, 0.5625, 0.8308, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 37.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onValueChange, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["NumberField.Input"] --> c["Stepper.Input"]
  c --> u0["A11yStepper"]
```

**Components built on Stepper.Input**

- [A11yStepper](spark-a11ystepper.md)

## Similarity

```mermaid
quadrantChart
    title Stepper.Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Stepper.Input: [0.93, 0.50] radius: 8, color: #1a7f37
    NumberFieldInput: [0.90, 0.57]
    OTPFieldInput: [0.71, 0.52]
    InputField: [0.64, 0.61]
    Input: [0.57, 0.59]
    PinInput: [0.56, 0.44]
    Textarea: [0.54, 0.60]
    ComboboxInput: [0.53, 0.57]
    Combobox.Input: [0.53, 0.57]
```

The most similar is NumberFieldInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | — |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | Only OTPFieldInput has a text field that can be pressed, check a pattern and work in a form. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be required and be marked invalid. Only InputField can appear elsewhere on the page. |
| [Input](spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Only Input has a text field that can work in a form and carry a description. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can react to pasting, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a text field that can carry a label, be required and be marked invalid. Only PinInput has a text field that can react to hover, check a pattern and limit its length. |
| [Textarea](spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Only Textarea has a text field that can work in a form, carry a description and show content. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, be required, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be marked invalid and ask for a kind of keyboard. Only ComboboxInput has a text field that can work in a form, and has text that can take focus and carry a label. |
| [Combobox.Input](spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, be marked invalid, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be required and ask for a kind of keyboard. Only Combobox.Input has a text field that can be pressed, carry a description and show a hint. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
