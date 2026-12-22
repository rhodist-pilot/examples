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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, indent, right, focusable, disabled, checked, indeterminate, onCheck. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 115.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 45250 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: onCheck. _Effort: medium._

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
