---
name: OTPFieldInput
repository: mui/base-ui
source: otp-field/input/OTPFieldInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 76.6
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# OTPFieldInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OTPFieldInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["OTPFieldInput"]{1.0000, 1.0000, 0.8000, 0.3429, 0.8572, 0.6667, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, aria-labelledby. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 71. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `OTPFieldInput.mjs:28`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldInput.mjs:29`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldInput.mjs:30`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 31083 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title OTPFieldInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OTPFieldInput: [0.93, 0.50] radius: 8, color: #1a7f37
    NumberFieldInput: [0.71, 0.55]
    Stepper.Input: [0.71, 0.48]
    PinInput: [0.60, 0.42]
    Input: [0.54, 0.57]
    OneTimePasswordFieldInput: [0.54, 0.47]
    InputField: [0.54, 0.59]
    ComboboxInput: [0.52, 0.55]
    Textarea: [0.52, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NumberFieldInput](base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | Only this one has a text field that can be pressed, check a pattern and work in a form. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | Only this one has a text field that can be pressed, check a pattern and work in a form. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can check a pattern, react to pasting, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can be pressed, carry a label and work in a form. Only PinInput can show content, has a text field that can react to hover, and has room for content. |
| [Input](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, be required, be marked invalid and respond to keys. | Only this one has a text field that can be pressed, check a pattern and react to pasting. Only Input has a text field that can carry a description. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can be pressed, check a pattern, carry a label and ask for a kind of keyboard. | Only this one has a text field that can react to pasting, work in a form and be required. Only OneTimePasswordFieldInput has text that can react to focus, respond to keys and take focus. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, respond to keys and react to focus. | Only this one has a text field that can be pressed, check a pattern and react to pasting. Only InputField can appear elsewhere on the page. |
| [ComboboxInput](base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and respond to keys. | Only this one has a text field that can be pressed, check a pattern and react to pasting. Only ComboboxInput has text that can take focus, carry a label and be pressed. |
| [Textarea](../rhodist-pilot-spark-web/spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can work in a form, be required, be marked invalid and respond to keys. | Only this one has a text field that can be pressed, check a pattern and react to pasting. Only Textarea has a text field that can carry a description, show content and set how many lines it shows. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
