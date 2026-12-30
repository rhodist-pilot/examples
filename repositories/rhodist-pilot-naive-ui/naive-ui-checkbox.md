---
name: Checkbox
repository: rhodist-pilot/naive-ui
source: src/checkbox/src/Checkbox.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.96
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - BodyCheckbox
  - TransferHeader
  - TreeNodeCheckbox
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Checkbox"]{0.8636, 1.0000, 0.7219, 0.2143, 0.0000, 0.5000, 0.7205, 1.0000, 0.8571, 0.3000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: size, checked, defaultChecked, value, disabled, indeterminate, label, focusable, checkedValue, uncheckedValue, onUpdate:checked, onUpdateChecked, privateInsideTable, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 115.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 43.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 35 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 406 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: size, checked, defaultChecked, value, disabled, onUpdate:checked, onUpdateChecked, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NIconSwitchTransition"] --> c["Checkbox"]
  c --> u0["BodyCheckbox"]
  c --> u1["CascaderOption"]
  c --> u2["CheckboxGroup"]
  c --> u3["FilterMenu"]
  c --> u4["TransferHeader"]
  c --> u5["TransferListItem · naive-ui"]
  c --> u6["TransferListItem · naive-ui"]
  c --> u7["TreeNodeCheckbox"]
```

**Components built on Checkbox**

- [BodyCheckbox](naive-ui-bodycheckbox.md)
- [CascaderOption](naive-ui-cascaderoption.md)
- [CheckboxGroup](naive-ui-checkboxgroup.md)
- [FilterMenu](naive-ui-filtermenu.md)
- [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md)
- [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md)
- [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md)
- [TreeNodeCheckbox](naive-ui-treenodecheckbox.md)

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    BodyCheckbox: [0.90, 0.44]
    TreeNodeCheckbox: [0.83, 0.57]
    TransferHeader: [0.75, 0.54]
    Tag.CheckableTagGroup: [0.69, 0.73]
    Tag.CheckableTag: [0.69, 0.74]
    TransferListItem · naive-ui: [0.67, 0.62]
    CheckboxGroup: [0.61, 0.59]
    TransferListItem · naive-ui: [0.52, 0.57]
```

The most similar is BodyCheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BodyCheckbox](naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | — |
| [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox. Only TreeNodeCheckbox has a checkbox in text and text. |
| [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 67.4 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in TransferHeader: what it is for. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can carry a label. Only Tag.CheckableTagGroup has a checkbox that can show content and be disabled. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one can appear only sometimes, and has a checkbox that can carry a label. Only Tag.CheckableTag has a checkbox that can show content and be disabled. |
| [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 72.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in TransferListItem · naive-ui: what it is for. |
| [CheckboxGroup](naive-ui-checkboxgroup.md) | naive-ui | Vue | 70.6 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | This one is a checkbox and CheckboxGroup is a group. Only CheckboxGroup has a group that can show content, and has a checkbox in a group and room for content in a group. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only TransferListItem · naive-ui has text that can be disabled, carry a label and be pressed. Not found in TransferListItem · naive-ui: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
