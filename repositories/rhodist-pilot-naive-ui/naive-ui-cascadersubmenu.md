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
rhodist version: source-42e1f44fabbe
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

- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNodes', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: depth, tmNodes. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 95364 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14332 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 167.9 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: tmNodes. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
