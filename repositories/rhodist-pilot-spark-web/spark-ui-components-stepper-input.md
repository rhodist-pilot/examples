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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 37206 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onValueChange, ref. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
