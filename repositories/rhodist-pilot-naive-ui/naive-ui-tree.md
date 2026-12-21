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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: accordion, showIrrelevantNodes, data, expandOnDragenter, expandOnClick, checkOnClick, cancelable, checkable, draggable, blockNode, blockLine, showLine, disabled, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, multiple, pattern, onLoad, cascade, selectable, scrollbarProps, allowDrop, animated, ellipsis, checkboxPlacement, virtualScroll, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, keyboard, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalTreeSelect, internalScrollable, internalScrollablePadding, internalRenderEmpty, internalHighlightKeySet, internalUnifySelectCheck, internalCheckboxFocusable, internalFocusable, checkStrategy, spinProps, leafOnly. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 181889 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 26307 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 207.3 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 191. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1800 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 56 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: data, checkOnClick, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, onLoad, scrollbarProps, allowDrop, checkboxPlacement, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalRenderEmpty, internalHighlightKeySet, checkStrategy, spinProps. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showIrrelevantNodes / showLine. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: leafOnly. _Effort: small._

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
