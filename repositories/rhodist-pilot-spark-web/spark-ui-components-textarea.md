---
name: Textarea
repository: rhodist-pilot/spark-web
source: packages/components/src/textarea/Textarea.tsx
framework: React
written or installed: written
owner: none
score: 81.14
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Input
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Textarea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Textarea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Textarea"]{1.0000, 1.0000, 0.9000, 0.5625, 0.8000, 0.1667, 1.0000, 0.8819, 0.3333, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 33740 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isResizable, ref, onValueChange, className, disabled, rows. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Input"] --> c["Textarea"]
  c --> u0["A11yTextarea"]
```

**Components built on Textarea**

- [A11yTextarea](spark-a11ytextarea.md)

## Similarity

```mermaid
quadrantChart
    title Textarea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Textarea: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.79, 0.49]
    InputField: [0.61, 0.15]
    A11yTextarea: [0.58, 0.19]
    FormControl: [0.55, 0.41]
    NumberFieldInput: [0.54, 0.47]
    Stepper.Input: [0.54, 0.40]
    OTPFieldInput: [0.52, 0.42]
    Combobox.Input: [0.51, 0.48]
```

The most similar is Input. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input](spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field that can show content and set how many lines it shows. |
| [InputField](spark-inputfield.md) | spark | React | 60.1 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field that can show content and set how many lines it shows. Only InputField has room for content. Not found in InputField: what it is for. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | This one is a text field and A11yTextarea is a region. Only A11yTextarea has text that can show content, and has a text field in a region and an icon in a region. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can work in a form, carry a description, be marked invalid and change a value. | Only this one has a text field that can be required, show content and set how many lines it shows. Only FormControl has a text field that can carry a label. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form, carry a description and show content. Only NumberFieldInput has a text field that can react to pasting, carry a label and ask for a kind of keyboard. |
| [Stepper.Input](spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form, carry a description and show content. Only Stepper.Input has a text field that can react to pasting, carry a label and ask for a kind of keyboard. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can work in a form, be required, be marked invalid and respond to keys. | Only this one has a text field that can carry a description, show content and set how many lines it shows. Only OTPFieldInput has a text field that can be pressed, check a pattern and react to pasting. |
| [Combobox.Input](spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form, be required and show content. Only Combobox.Input has a text field that can be pressed, carry a label and react to focus. |
