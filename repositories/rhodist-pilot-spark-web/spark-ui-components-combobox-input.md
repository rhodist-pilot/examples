---
name: Combobox.Input
repository: rhodist-pilot/spark-web
source: packages/components/src/combobox/ComboboxInput.tsx
framework: React
written or installed: written
owner: none
score: 79.65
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Combobox.Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox.Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Input"]{1.0000, 1.0000, 0.8571, 0.5625, 0.8000, 0.1667, 0.8917, 0.8819, 1.0000, 0.1429, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 56.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, placeholder, value, defaultValue, onValueChange, ref, aria-label. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxInput.tsx:50`: React Hook useEffect has a missing dependency: 'ctx'
  - `ComboboxInput.tsx:56`: React Hook useEffect has missing dependencies: 'ctx', 'ctx.selectedItem', 'onValueChange', 'ctx.selectedItem.text', and 'ctx.multiple'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Fragment"] --> c["Combobox.Input"]
  p1["VisuallyHidden"] --> c
  c --> u0["A11yCombobox"]
  c --> u1["ComboboxWithinDialog"]
```

**Components built on Combobox.Input**

- [A11yCombobox](spark-a11ycombobox.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Combobox.Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox.Input: [0.93, 0.50] radius: 8, color: #1a7f37
    Field: [0.67, 0.65]
    ComboboxInput: [0.57, 0.50]
    Input: [0.55, 0.52]
    InputField: [0.54, 0.54]
    NumberFieldInput: [0.53, 0.50]
    Stepper.Input: [0.53, 0.43]
    Textarea: [0.51, 0.52]
    OneTimePasswordFieldInput: [0.51, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, react to focus and show a hint. | Only this one has a text field that can be pressed, carry a label and respond to keys. Only Field has room for content. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one has a text field that can be pressed, carry a description and be marked invalid. Only ComboboxInput has a text field that can work in a form and be required, and has text that can take focus. |
| [Input](spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can be pressed, carry a label and react to focus. Only Input has a text field that can work in a form and be required. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one has a text field that can be pressed, carry a description and be marked invalid. Only InputField can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, be marked invalid, respond to keys and react to focus. | Only this one has a text field that can be pressed, carry a description and show a hint. Only NumberFieldInput has a text field that can react to pasting, be required and ask for a kind of keyboard. |
| [Stepper.Input](spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can carry a label, be marked invalid, respond to keys and react to focus. | Only this one has a text field that can be pressed, carry a description and show a hint. Only Stepper.Input has a text field that can react to pasting, be required and ask for a kind of keyboard. |
| [Textarea](spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can carry a description, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can be pressed, carry a label and react to focus. Only Textarea has a text field that can work in a form, be required and show content. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can be pressed, carry a label, respond to keys and react to focus. | Only this one has a text field that can carry a description and be marked invalid. Only OneTimePasswordFieldInput has a text field that can check a pattern and ask for a kind of keyboard, and has text that can react to focus. |
