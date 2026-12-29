---
name: CheckboxGroup
repository: rhodist-pilot/naive-ui
source: src/checkbox/src/CheckboxGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.64
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CheckboxGroup"]{1.0000, 1.0000, 0.6619, 0.2143, 0.0000, 0.5000, 0.8500, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: min, max, size, options, labelField, valueField, value, defaultValue, disabled, onUpdate:value, onUpdateValue, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 115.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 43.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: size, options, value, defaultValue, disabled, onUpdate:value, onUpdateValue, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NCheckbox"] --> c["CheckboxGroup"]
  c --> u0["FilterMenu"]
```

**Components built on CheckboxGroup**

- [FilterMenu](naive-ui-filtermenu.md)

## Similarity

```mermaid
quadrantChart
    title CheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    TransferListItem · naive-ui: [0.67, 0.53]
    BodyCheckbox: [0.61, 0.35]
    Checkbox: [0.61, 0.41]
    TransferHeader: [0.61, 0.45]
    TreeNodeCheckbox: [0.60, 0.47]
    TransferListItem · naive-ui: [0.52, 0.48]
    Tag.CheckableTagGroup: [0.45, 0.63]
    Tag.CheckableTag: [0.42, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 72.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in TransferListItem · naive-ui: what it is for. |
| [BodyCheckbox](naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | This one is a group and BodyCheckbox is a checkbox. Only this one has a group that can show content, and has a checkbox in a group and room for content in a group. |
| [Checkbox](naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | This one is a group and Checkbox is a checkbox. Only this one has a group that can show content, and has a checkbox in a group and room for content in a group. |
| [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 67.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a group that can show content, and has a checkbox in a group and room for content in a group. Only TransferHeader has a checkbox. Not found in TransferHeader: what it is for. |
| [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | This one is a group and TreeNodeCheckbox is a checkbox. Only this one has a group that can show content, and has a checkbox in a group and room for content in a group. Only TreeNodeCheckbox has a checkbox in text and text. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only TransferListItem · naive-ui has text that can be disabled, carry a label and be pressed. Not found in TransferListItem · naive-ui: what it is for. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | This one is a group and Tag.CheckableTagGroup is a checkbox. Only this one has a checkbox that can carry a label, and has a checkbox in a group and room for content in a group. Only Tag.CheckableTagGroup has a checkbox that can show content and be disabled. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | This one is a group and Tag.CheckableTag is a checkbox. Only this one has a checkbox that can carry a label, and has a checkbox in a group and room for content in a group. Only Tag.CheckableTag has a checkbox that can be disabled. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
