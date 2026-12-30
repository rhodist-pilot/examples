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
rhodist version: source-253f0ffe9790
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

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, tmNode. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 73.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 115.6 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 56 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 499 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tmNode. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
