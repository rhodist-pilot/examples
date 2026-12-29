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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeCheckbox, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 377 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
    CheckboxRoot: [0.62, 0.76]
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
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 82.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only CheckboxRoot has a checkbox that can show content, react to focus and be read-only. Not found in this one: what it is made of. |
| [CheckboxTrigger](radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can be required, be disabled, hold a value and be pressed. | Only this one has a checkbox that can work in a form, be hidden and take focus. Only CheckboxTrigger has a checkbox that can show content and respond to keys. Not found in this one: what it is made of. |
| [WaCheckbox](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckbox.md) | @awesome.me/webawesome | Lit | 74.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can be hidden, take focus and change a value. Only WaCheckbox has a checkbox that can carry a description and carry a label, and has text that can show content. Not found in this one: what it is made of. |
| [NzCheckbox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcheckbox.md) | ng-zorro-antd | Angular | 73.1 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled, change a value and be on or off. | Only this one has a checkbox that can be required, be hidden and hold a value. Only NzCheckbox has a checkbox that can take focus when shown, and has text that can show content. Not found in this one: what it is made of. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be required, work in a form and be hidden. Not found in this one: what it is made of. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be required, work in a form and be hidden. Not found in this one: what it is made of. |
