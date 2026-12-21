---
name: CheckboxBubbleInput
repository: rhodist-pilot/primitives
source: packages/react/checkbox/src/checkbox.tsx
framework: React
written or installed: written
owner: none
score: 66.2
findings:
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - spacing tokens
  - state coverage
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - SwitchBubbleInput
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CheckboxBubbleInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxBubbleInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxBubbleInput"]{1.0000, 0.2743, 0.8333, 0.0714, 0.7692, 0.7143, 0.9286, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeCheckbox, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 377 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.input"] --> c["CheckboxBubbleInput"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxBubbleInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchBubbleInput: [0.91, 0.51]
    Checkbox · bits-ui: [0.65, 0.59]
    CheckboxRoot: [0.62, 0.74]
    CheckboxTrigger: [0.59, 0.52]
    WaCheckbox: [0.58, 0.63]
    NzCheckbox: [0.49, 0.61]
    Checkbox · material3: [0.49, 0.79]
    Checkbox · spark: [0.49, 0.94]
```

The most similar is SwitchBubbleInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchBubbleInput](radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Not found in either: what it is made of. |
| [Checkbox · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkbox.md) | bits-ui | Svelte | 71.8 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only Checkbox · bits-ui has a checkbox that can show content and be read-only, and has a text field that can be hidden. Not found in this one: what it is made of. |
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 80.8 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only CheckboxRoot has a checkbox that can show content, react to focus and be read-only. Not found in this one: what it is made of. |
| [CheckboxTrigger](radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can be required, be disabled, hold a value and be pressed. | Only this one has a checkbox that can work in a form, be hidden and take focus. Only CheckboxTrigger has a checkbox that can show content and respond to keys. Not found in this one: what it is made of. |
| [WaCheckbox](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckbox.md) | @awesome.me/webawesome | Lit | 74.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can be hidden, take focus and change a value. Only WaCheckbox has a checkbox that can carry a description and carry a label, and has text that can show content. Not found in this one: what it is made of. |
| [NzCheckbox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcheckbox.md) | ng-zorro-antd | Angular | 73.1 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled, change a value and be on or off. | Only this one has a checkbox that can be required, be hidden and hold a value. Only NzCheckbox has a checkbox that can take focus when shown, and has text that can show content. Not found in this one: what it is made of. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be required, work in a form and be hidden. Not found in this one: what it is made of. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be required, work in a form and be hidden. Not found in this one: what it is made of. |
