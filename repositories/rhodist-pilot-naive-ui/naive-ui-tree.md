---
name: Tree
repository: rhodist-pilot/naive-ui
source: src/tree/src/Tree.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 58.08
findings:
  - boolean input hygiene
  - component description
  - controlled uncontrolled support
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Tree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tree"]{1.0000, 0.6398, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.6428, 0.6250, 0.6667, 1.0000}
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
- **Input documentation.** Undocumented inputs: accordion, showIrrelevantNodes, data, expandOnDragenter, expandOnClick, checkOnClick, cancelable, checkable, draggable, blockNode, blockLine, showLine, disabled, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, multiple, pattern, onLoad, cascade, selectable, scrollbarProps, allowDrop, animated, ellipsis, checkboxPlacement, virtualScroll, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, keyboard, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalTreeSelect, internalScrollable, internalScrollablePadding, internalRenderEmpty, internalHighlightKeySet, internalUnifySelectCheck, internalCheckboxFocusable, internalFocusable, checkStrategy, spinProps, leafOnly. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 181.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 26.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 207.3 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 191 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1800 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 56 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: data, checkOnClick, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, onLoad, scrollbarProps, allowDrop, checkboxPlacement, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalRenderEmpty, internalHighlightKeySet, checkStrategy, spinProps. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showIrrelevantNodes / showLine. Combine them into a single input that lists the options. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: leafOnly. Mark each one as deprecated and name its replacement. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["MotionWrapper"] --> c["Tree"]
  p1["NEmpty"] --> c
  p2["NTreeNode"] --> c
  p3["NxScrollbar"] --> c
  p4["VVirtualList"] --> c
  c --> u0["TreeSelect"]
```

**Components built on Tree**

- [TreeSelect](naive-ui-treeselect.md)

## Similarity

```mermaid
quadrantChart
    title Tree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tree: [0.93, 0.50] radius: 8, color: #1a7f37
    MotionWrapper: [0.51, 0.64]
    TreeNode: [0.49, 0.54]
    CascaderSubmenu: [0.44, 0.58]
    CascaderMenu: [0.44, 0.61]
    CascaderOption: [0.44, 0.51]
    TransferList · naive-ui: [0.42, 0.65]
    TransferList · naive-ui: [0.42, 0.69]
    TransferListItem: [0.40, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have text that can take drag and drop, and have a checkbox that can carry a label, respond to keys and be pressed. | Only this one can scroll, react to focus and react to hover. Not found in either: what it is for. |
| [TreeNode](naive-ui-treenode.md) | naive-ui | Vue | 60.2 | Both have text that can take drag and drop, and have a checkbox that can carry a label, respond to keys and be pressed. | Only this one can scroll, work in a form and react to focus. Not found in either: what it is for. |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | naive-ui | Vue | 63.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can work in a form and react to focus, and has text that can take drag and drop. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [CascaderOption](naive-ui-cascaderoption.md) | naive-ui | Vue | 58.7 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 67.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can work in a form and react to focus, and has text that can take drag and drop. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 69.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can work in a form and react to focus, and has text that can take drag and drop. Not found in either: what it is for. |
| [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and work in a form, and has text that can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
