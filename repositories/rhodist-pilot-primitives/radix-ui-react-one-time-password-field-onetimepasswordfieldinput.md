---
name: OneTimePasswordFieldInput
repository: rhodist-pilot/primitives
source: packages/react/one-time-password-field/src/one-time-password-field.tsx
framework: React
written or installed: written
owner: none
score: 74.62
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 0.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# OneTimePasswordFieldInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OneTimePasswordFieldInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["OneTimePasswordFieldInput"]{1.0000, 1.0000, 0.8333, 0.3333, 0.8000, 0.5000, 0.5583, 1.0000, 0.3333, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeOneTimePasswordField. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 12 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 59. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 4 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 750 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `one-time-password-field.tsx:476`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.Root.input"] --> c["OneTimePasswordFieldInput"]
  p1["RovingFocusGroup.Item"] --> c
```

## Similarity

```mermaid
quadrantChart
    title OneTimePasswordFieldInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OneTimePasswordFieldInput: [0.93, 0.50] radius: 8, color: #1a7f37
    OTPFieldInput: [0.54, 0.53]
    Combobox.Input: [0.51, 0.58]
    NzTimePicker: [0.50, 0.44]
    PinInput: [0.49, 0.46]
    ComboboxInput: [0.49, 0.58]
    WaInput: [0.48, 0.53]
    WaTextarea: [0.48, 0.47]
    NzDatePicker: [0.46, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can be pressed, check a pattern, carry a label and ask for a kind of keyboard. | Only this one has text that can react to focus, respond to keys and take focus. Only OTPFieldInput has a text field that can react to pasting, work in a form and be required. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can be pressed, carry a label, respond to keys and react to focus. | Only this one has a text field that can check a pattern and ask for a kind of keyboard, and has text that can react to focus. Only Combobox.Input has a text field that can carry a description and be marked invalid. |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one has a text field that can check a pattern, carry a label and ask for a kind of keyboard. Only NzTimePicker can appear elsewhere on the page, has a list item that can be pressed, and has a button that can show content. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can check a pattern, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a text field that can be pressed and carry a label, and has text that can react to focus. Only PinInput has a text field that can react to hover and react to pasting. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one has a text field that can be pressed, check a pattern and ask for a kind of keyboard. Only ComboboxInput has a text field that can work in a form and be required, and has text that can carry a label. |
| [WaInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both are text fields. Both have a text field that can check a pattern, carry a label, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can be pressed, and has text that can react to focus and respond to keys. Only WaInput has a text field that can keep a value within limits, move in steps and work in a form. |
| [WaTextarea](../rhodist-pilot-webawesome/awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a text field that can be pressed and check a pattern, and has text that can react to focus. Only WaTextarea has a text field that can work in a form, be required and carry a description. |
| [NzDatePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdatepicker.md) | ng-zorro-antd | Angular | 73.5 | Both are text fields. Both have a text field that can be pressed, suggest entries, respond to keys and react to focus. | Only this one has a text field that can check a pattern, carry a label and ask for a kind of keyboard. Only NzDatePicker has a list item that can react to hover and be pressed, and has a list that can show content. |
