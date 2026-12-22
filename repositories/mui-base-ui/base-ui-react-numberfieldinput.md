---
name: NumberFieldInput
repository: mui/base-ui
source: number-field/input/NumberFieldInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.4
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
  - small files
very similar components:
  - Stepper.Input
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NumberFieldInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NumberFieldInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NumberFieldInput"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.6639, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 84. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 310 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `NumberFieldInput.mjs:31`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldInput.mjs:32`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldInput.mjs:33`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 37954 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NumberFieldInput"] --> u0["Stepper.Input"]
```

**Components built on NumberFieldInput**

- [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md)

## Similarity

```mermaid
quadrantChart
    title NumberFieldInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NumberFieldInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Stepper.Input: [0.90, 0.43]
    OTPFieldInput: [0.71, 0.45]
    InputField: [0.64, 0.55]
    Input: [0.57, 0.52]
    PinInput: [0.56, 0.38]
    Textarea: [0.54, 0.53]
    ComboboxInput: [0.53, 0.51]
    Combobox.Input: [0.53, 0.50]
```

The most similar is Stepper.Input. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | — |
| [OTPFieldInput](base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | Only OTPFieldInput has a text field that can be pressed, check a pattern and work in a form. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be required and be marked invalid. Only InputField can appear elsewhere on the page. |
| [Input](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Only Input has a text field that can work in a form and carry a description. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can react to pasting, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a text field that can carry a label, be required and be marked invalid. Only PinInput has a text field that can react to hover, check a pattern and limit its length. |
| [Textarea](../rhodist-pilot-spark-web/spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Only Textarea has a text field that can work in a form, carry a description and show content. |
| [ComboboxInput](base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, be required, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be marked invalid and ask for a kind of keyboard. Only ComboboxInput has a text field that can work in a form, and has text that can take focus and carry a label. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, be marked invalid, respond to keys and react to focus. | Only this one has a text field that can react to pasting, be required and ask for a kind of keyboard. Only Combobox.Input has a text field that can be pressed, carry a description and show a hint. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
