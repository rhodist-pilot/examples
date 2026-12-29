---
name: TransferHeader
repository: rhodist-pilot/naive-ui
source: src/legacy-transfer/src/TransferHeader.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.43
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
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

# TransferHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TransferHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TransferHeader"]{1.0000, 0.8889, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: source, onChange, title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 115.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 45.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: onChange. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onChange. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NCheckbox"] --> c["TransferHeader"]
  c --> u0["Transfer"]
```

**Components built on TransferHeader**

- [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md)

## Similarity

```mermaid
quadrantChart
    title TransferHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TransferHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    BodyCheckbox: [0.75, 0.40]
    Checkbox: [0.75, 0.46]
    TreeNodeCheckbox: [0.68, 0.53]
    TransferListItem · naive-ui: [0.67, 0.58]
    CheckboxGroup: [0.61, 0.55]
    Tag.CheckableTagGroup: [0.53, 0.69]
    Tag.CheckableTag: [0.53, 0.70]
    TransferListItem · naive-ui: [0.52, 0.53]
```

The most similar is BodyCheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BodyCheckbox](naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [Checkbox](naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in this one: what it is for. |
| [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox. Only TreeNodeCheckbox has a checkbox in text and text. Not found in this one: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 72.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in either: what it is for. |
| [CheckboxGroup](naive-ui-checkboxgroup.md) | naive-ui | Vue | 70.6 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox. Only CheckboxGroup has a group that can show content, and has a checkbox in a group and room for content in a group. Not found in this one: what it is for. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can carry a label. Only Tag.CheckableTagGroup has a checkbox that can show content and be disabled. Not found in this one: what it is for. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one can appear only sometimes, and has a checkbox that can carry a label. Only Tag.CheckableTag has a checkbox that can show content and be disabled. Not found in this one: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only TransferListItem · naive-ui has text that can be disabled, carry a label and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
