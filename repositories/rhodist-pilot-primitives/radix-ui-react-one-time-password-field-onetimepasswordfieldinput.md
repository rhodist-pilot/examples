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
rhodist version: source-253f0ffe9790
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeOneTimePasswordField. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Complexity.** One function has 59 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 750 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `one-time-password-field.tsx:476`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
