---
name: CascaderSubmenu
repository: rhodist-pilot/naive-ui
source: src/cascader/src/CascaderSubmenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.12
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
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CascaderSubmenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CascaderSubmenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CascaderSubmenu"]{1.0000, 0.7500, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNodes. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: depth, tmNodes. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 95.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 167.9 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tmNodes. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NCascaderOption"] --> c["CascaderSubmenu"]
  p1["NScrollbar"] --> c
  p2["VirtualList"] --> c
  c --> u0["CascaderMenu"]
```

**Components built on CascaderSubmenu**

- [CascaderMenu](naive-ui-cascadermenu.md)

## Similarity

```mermaid
quadrantChart
    title CascaderSubmenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CascaderSubmenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderOption: [0.57, 0.43]
    TransferList · naive-ui: [0.54, 0.57]
    TransferList · naive-ui: [0.54, 0.60]
    CascaderMenu: [0.52, 0.53]
    TransferListItem: [0.52, 0.60]
    TreeNode: [0.49, 0.45]
    MotionWrapper: [0.46, 0.55]
    Tree: [0.44, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CascaderOption](naive-ui-cascaderoption.md) | naive-ui | Vue | 58.7 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 67.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 69.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only CascaderMenu can react to focus. Not found in either: what it is for. |
| [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TreeNode](naive-ui-treenode.md) | naive-ui | Vue | 60.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover. Only TreeNode has text that can take drag and drop. Not found in either: what it is for. |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover. Only MotionWrapper can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only Tree can work in a form and react to focus, and has text that can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
