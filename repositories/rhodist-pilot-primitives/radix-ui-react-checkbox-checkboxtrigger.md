---
name: CheckboxTrigger
repository: rhodist-pilot/primitives
source: packages/react/checkbox/src/checkbox.tsx
framework: React
written or installed: written
owner: none
score: 67.28
findings:
  - component description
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
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CheckboxTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxTrigger"]{1.0000, 0.2743, 0.8333, 0.0714, 0.7692, 0.7143, 0.9286, 1.0000, 0.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, \_\_scopeCheckbox, onKeyDown, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 377 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["CheckboxTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag.CheckableTag: [0.60, 0.70]
    CheckboxBubbleInput: [0.59, 0.48]
    SwitchBubbleInput: [0.59, 0.49]
    Tag.CheckableTagGroup: [0.59, 0.69]
    CheckboxRoot: [0.58, 0.75]
    Checkbox · material3: [0.58, 0.77]
    Checkbox · spark: [0.58, 0.92]
    SparkCheckbox: [0.58, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can be required and hold a value. Only Tag.CheckableTag has a checkbox that can take focus, has text that can show content, and has text in a checkbox. |
| [CheckboxBubbleInput](radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both are checkboxes. Both have a checkbox that can be required, be disabled, hold a value and be pressed. | Only this one has a checkbox that can show content and respond to keys. Only CheckboxBubbleInput has a checkbox that can work in a form, be hidden and take focus. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can be required, be disabled, hold a value and be pressed. | Only this one has a checkbox that can show content and respond to keys. Only SwitchBubbleInput has a checkbox that can work in a form, be hidden and take focus. Not found in SwitchBubbleInput: what it is made of. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can be required and hold a value. Only Tag.CheckableTagGroup has a checkbox that can take focus, has text that can show content, and has text in a checkbox. |
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 82.0 | Both are checkboxes. Both have a checkbox that can show content, be required, respond to keys and be disabled. | Only CheckboxRoot has a checkbox that can react to focus, be read-only and work in a form. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, be required and respond to keys. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, be required and respond to keys. |
| [SparkCheckbox](../rhodist-pilot-spark-android/spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, be required and respond to keys. |
