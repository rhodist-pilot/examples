---
name: Checkbox
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/checkbox/components/checkbox.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.75
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Checkbox"]{1.0000, 1.0000, 0.7000, 0.2619, 0.0000, 0.7857, 0.9167, 1.0000, 0.6000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, id, child, type. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.5 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CheckboxInput"] --> c["Checkbox"]
```

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxRoot: [0.68, 0.67]
    CheckboxBubbleInput: [0.65, 0.41]
    SwitchBubbleInput: [0.65, 0.42]
    CheckboxTrigger: [0.56, 0.43]
    Tag.CheckableTagGroup: [0.47, 0.62]
    Tag.CheckableTag: [0.47, 0.63]
    WaCheckbox: [0.41, 0.54]
    CheckboxLabelled: [0.40, 0.78]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 82.0 | Both are checkboxes. Both have a checkbox that can show content, be read-only, be required and work in a form. | Only this one has a text field that can be hidden, take focus and change a value. Only CheckboxRoot has a checkbox that can react to focus and carry a label. |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a checkbox that can show content and be read-only, and has a text field that can be hidden. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a checkbox that can show content and be read-only, and has a text field that can be hidden. Not found in SwitchBubbleInput: what it is made of. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can show content, be required, respond to keys and be disabled. | Only this one has a checkbox that can be read-only and work in a form, and has a text field that can be hidden. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can be read-only, be required and work in a form. Only Tag.CheckableTagGroup has text that can show content, and has text in a checkbox and room for content in text. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can be read-only, be required and work in a form. Only Tag.CheckableTag has text that can show content, and has text in a checkbox and room for content in text. |
| [WaCheckbox](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckbox.md) | @awesome.me/webawesome | Lit | 74.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can show content and be read-only, and has a text field that can be hidden. Only WaCheckbox has a checkbox that can carry a description and carry a label, and has text that can show content. |
| [CheckboxLabelled](../rhodist-pilot-spark-android/spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be read-only, be required and work in a form. Only CheckboxLabelled has a checkbox that can be marked invalid. |
