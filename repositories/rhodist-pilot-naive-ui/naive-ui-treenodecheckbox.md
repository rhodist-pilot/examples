---
name: TreeNodeCheckbox
repository: rhodist-pilot/naive-ui
source: src/tree/src/TreeNodeCheckbox.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.93
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - BodyCheckbox
  - Checkbox
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TreeNodeCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TreeNodeCheckbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeNodeCheckbox"]{1.0000, 0.8438, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, indent, right, focusable, disabled, checked, indeterminate, onCheck. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 115.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 45.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: onCheck. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NCheckbox"] --> c["TreeNodeCheckbox"]
  c --> u0["TreeNode"]
```

**Components built on TreeNodeCheckbox**

- [TreeNode](naive-ui-treenode.md)

## Similarity

```mermaid
quadrantChart
    title TreeNodeCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TreeNodeCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    BodyCheckbox: [0.83, 0.37]
    Checkbox: [0.83, 0.43]
    TransferHeader: [0.68, 0.48]
    TransferListItem · naive-ui: [0.67, 0.55]
    Tag.CheckableTagGroup: [0.62, 0.66]
    Tag.CheckableTag: [0.62, 0.67]
    CheckboxGroup: [0.60, 0.53]
    TransferListItem · naive-ui: [0.52, 0.51]
```

The most similar is BodyCheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BodyCheckbox](naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox in text and text. Only BodyCheckbox has a checkbox. |
| [Checkbox](naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox in text and text. Only Checkbox has a checkbox. |
| [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 67.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox in text and text. Only TransferHeader has a checkbox. Not found in TransferHeader: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 72.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in TransferListItem · naive-ui: what it is for. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can carry a label, and has a checkbox in text and text. Only Tag.CheckableTagGroup has a checkbox that can show content and be disabled. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one can appear only sometimes, has a checkbox that can carry a label, and has a checkbox in text. Only Tag.CheckableTag has a checkbox that can show content and be disabled. |
| [CheckboxGroup](naive-ui-checkboxgroup.md) | naive-ui | Vue | 70.6 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | This one is a checkbox and CheckboxGroup is a group. Only this one has a checkbox in text and text. Only CheckboxGroup has a group that can show content, and has a checkbox in a group and room for content in a group. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only TransferListItem · naive-ui has text that can be disabled, carry a label and be pressed. Not found in TransferListItem · naive-ui: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
