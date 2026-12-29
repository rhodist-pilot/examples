---
name: ComboboxInput
repository: mui/base-ui
source: combobox/input/ComboboxInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.71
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
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxInput"]{1.0000, 1.0000, 0.8400, 0.4571, 0.8572, 0.6639, 1.0000, 0.2000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 98 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 310 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxInput.mjs:34`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxInput.mjs:35`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxInput.mjs:38`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 45.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxInternalDismissButton"] --> c["ComboboxInput"]
  p1["FieldRootContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Input: [0.57, 0.50]
    Input · base-ui/react: [0.56, 0.50]
    FieldControl: [0.56, 0.57]
    Input · spark-ui/components: [0.55, 0.52]
    InputField: [0.55, 0.54]
    NumberFieldInput: [0.53, 0.49]
    Stepper.Input: [0.53, 0.43]
    OTPFieldInput: [0.52, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one has a text field that can work in a form and be required, and has text that can take focus. Only Combobox.Input has a text field that can be pressed, carry a description and be marked invalid. |
| [Input · @base-ui/react](base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can carry a label, work in a form, respond to keys and react to focus. | Only this one has a text field that can be required and be read-only, and has text that can take focus. Only Input · @base-ui/react has a text field that can take focus when shown. |
| [FieldControl](base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can carry a label, work in a form, respond to keys and react to focus. | Only this one has a text field that can be required and be read-only, and has text that can take focus. Only FieldControl has a text field that can take focus when shown. |
| [Input · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, be required, respond to keys and be read-only. | Only this one has a text field that can carry a label and react to focus, and has text that can take focus. Only Input · @spark-ui/components has a text field that can carry a description and be marked invalid. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one has a text field that can work in a form and be required, and has text that can take focus. Only InputField can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard. |
| [NumberFieldInput](base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, be required, respond to keys and react to focus. | Only this one has a text field that can work in a form, and has text that can take focus and carry a label. Only NumberFieldInput has a text field that can react to pasting, be marked invalid and ask for a kind of keyboard. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can carry a label, be required, respond to keys and react to focus. | Only this one has a text field that can work in a form, and has text that can take focus and carry a label. Only Stepper.Input has a text field that can react to pasting, be marked invalid and ask for a kind of keyboard. |
| [OTPFieldInput](base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and respond to keys. | Only this one has text that can take focus, carry a label and be pressed. Only OTPFieldInput has a text field that can be pressed, check a pattern and react to pasting. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
