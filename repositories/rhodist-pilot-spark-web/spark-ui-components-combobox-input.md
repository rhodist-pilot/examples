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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 56182 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, placeholder, value, defaultValue, onValueChange, ref, aria-label. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `ComboboxInput.tsx:50`: React Hook useEffect has a missing dependency: 'ctx'
  - `ComboboxInput.tsx:56`: React Hook useEffect has missing dependencies: 'ctx', 'ctx.selectedItem', 'onValueChange', 'ctx.selectedItem.text', and 'ctx.multiple'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
