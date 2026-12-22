---
name: TreeNode
repository: rhodist-pilot/naive-ui
source: src/tree/src/TreeNode.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.18
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - required input defaults
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TreeNode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TreeNode
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeNode"]{1.0000, 0.7500, 0.2143, 0.0000, 0.5000, 0.6947, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, tmNode. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 73347 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11824 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 115.6 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 56. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 499 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: tmNode. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NTreeNodeCheckbox"] --> c["TreeNode"]
  p1["NTreeNodeContent"] --> c
  p2["NTreeNodeSwitcher"] --> c
  c --> u0["MotionWrapper"]
  c --> u1["Tree"]
```

**Components built on TreeNode**

- [MotionWrapper](naive-ui-motionwrapper.md)
- [Tree](naive-ui-tree.md)

## Similarity

```mermaid
quadrantChart
    title TreeNode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TreeNode: [0.93, 0.50] radius: 8, color: #1a7f37
    MotionWrapper: [0.62, 0.60]
    TransferListItem: [0.56, 0.65]
    CascaderOption: [0.55, 0.47]
    Tree: [0.49, 0.47]
    CascaderSubmenu: [0.49, 0.55]
    TransferList · naive-ui: [0.47, 0.61]
    TransferList · naive-ui: [0.47, 0.65]
    CascaderMenu: [0.45, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have text that can take drag and drop, and have a checkbox that can carry a label, respond to keys and be pressed. | Only MotionWrapper can work in a form. Not found in either: what it is for. |
| [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop, and has an icon that can draw a picture. Not found in either: what it is for. |
| [CascaderOption](naive-ui-cascaderoption.md) | naive-ui | Vue | 58.7 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop, and has room for content in an image. Only CascaderOption can react to hover. Not found in either: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have text that can take drag and drop, and have a checkbox that can carry a label, respond to keys and be pressed. | Only Tree can scroll, work in a form and react to focus. Not found in either: what it is for. |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | naive-ui | Vue | 63.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop. Only CascaderSubmenu can scroll and react to hover. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 67.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop, and has an icon that can draw a picture. Only TransferList · naive-ui can scroll and react to hover. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 69.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop, and has an icon that can draw a picture. Only TransferList · naive-ui can scroll and react to hover. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has text that can take drag and drop. Only CascaderMenu can scroll, react to focus and react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
