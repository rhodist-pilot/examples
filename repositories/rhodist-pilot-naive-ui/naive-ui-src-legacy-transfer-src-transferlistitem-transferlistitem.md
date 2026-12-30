---
name: TransferListItem
repository: rhodist-pilot/naive-ui
source: src/legacy-transfer/src/TransferListItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.16
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TransferListItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TransferListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TransferListItem"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: source, label, value, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 46.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 115.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NCheckbox"] --> c["TransferListItem"]
  c --> u0["TransferList"]
```

**Components built on TransferListItem**

- [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md)

## Similarity

```mermaid
quadrantChart
    title TransferListItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TransferListItem · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    BodyCheckbox: [0.67, 0.32]
    Checkbox: [0.67, 0.38]
    CheckboxGroup: [0.67, 0.47]
    TransferHeader: [0.67, 0.42]
    TreeNodeCheckbox: [0.67, 0.45]
    TransferListItem · naive-ui: [0.52, 0.45]
    Tag.CheckableTagGroup: [0.52, 0.61]
    Tag.CheckableTag: [0.52, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BodyCheckbox](naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [Checkbox](naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [CheckboxGroup](naive-ui-checkboxgroup.md) | naive-ui | Vue | 70.6 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 67.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in either: what it is for. |
| [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only TransferListItem · naive-ui has text that can be disabled and be hidden. Not found in either: what it is for. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can carry a label. Only Tag.CheckableTagGroup has a checkbox that can be disabled. Not found in this one: what it is for. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one can appear only sometimes, and has a checkbox that can carry a label. Only Tag.CheckableTag has a checkbox that can be disabled. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
