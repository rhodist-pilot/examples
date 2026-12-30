---
name: Input
repository: rhodist-pilot/spark-web
source: packages/components/src/input/Input.tsx
framework: React
written or installed: written
owner: none
score: 80.66
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Textarea
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Input"]{1.0000, 1.0000, 0.8667, 0.5625, 0.8000, 0.1667, 0.8792, 0.8819, 0.5000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, onValueChange, ref, className, onChange, onKeyDown, disabled, readOnly. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Input"] --> u0["A11yDialog"]
  c --> u1["A11yInput"]
  c --> u2["InputField"]
  c --> u3["Textarea"]
```

**Components built on Input**

- [A11yDialog](spark-a11ydialog.md)
- [A11yInput](spark-a11yinput.md)
- [InputField](spark-inputfield.md)
- [Textarea](spark-ui-components-textarea.md)

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    Textarea: [0.79, 0.51]
    InputField: [0.71, 0.16]
    FormControl: [0.60, 0.41]
    NumberFieldInput: [0.57, 0.48]
    Stepper.Input: [0.57, 0.41]
    Combobox.Input: [0.55, 0.48]
    ComboboxInput: [0.55, 0.48]
    OTPFieldInput: [0.54, 0.43]
```

The most similar is Textarea. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Textarea](spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only Textarea has a text field that can show content and set how many lines it shows. |
| [InputField](spark-inputfield.md) | spark | React | 60.1 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only InputField can show content, and has room for content. Not found in InputField: what it is for. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can work in a form, carry a description, be marked invalid and change a value. | Only this one has a text field that can be required, respond to keys and be read-only. Only FormControl has a text field that can carry a label. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and carry a description. Only NumberFieldInput has a text field that can react to pasting, carry a label and ask for a kind of keyboard. |
| [Stepper.Input](spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and carry a description. Only Stepper.Input has a text field that can react to pasting, carry a label and ask for a kind of keyboard. |
| [Combobox.Input](spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and be required. Only Combobox.Input has a text field that can be pressed, carry a label and react to focus. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can work in a form, be required, respond to keys and be read-only. | Only this one has a text field that can carry a description and be marked invalid. Only ComboboxInput has a text field that can carry a label and react to focus, and has text that can take focus. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can work in a form, be required, be marked invalid and respond to keys. | Only this one has a text field that can carry a description. Only OTPFieldInput has a text field that can be pressed, check a pattern and react to pasting. |
