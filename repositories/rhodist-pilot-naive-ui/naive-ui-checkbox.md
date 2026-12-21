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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, checked, defaultChecked, value, disabled, indeterminate, label, focusable, checkedValue, uncheckedValue, onUpdate:checked, onUpdateChecked, privateInsideTable, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 115.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 43507 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 35. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 406 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: size, checked, defaultChecked, value, disabled, onUpdate:checked, onUpdateChecked, onChange. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
