---
name: CascaderMenu
repository: rhodist-pilot/naive-ui
source: src/cascader/src/CascaderMenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.91
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CascaderMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CascaderMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CascaderMenu"]{1.0000, 0.6438, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, placement, show, menuModel, loading, onFocus, onBlur, onKeydown, onMousedown, onTabout. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 114356 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 184.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 17823 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'menuModel', 'onFocus', 'onBlur', 'onKeydown', 'onMousedown', 'onTabout', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: value, placement, menuModel, onFocus, onBlur, onKeydown, onMousedown, onTabout. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `CascaderMenu.tsx:143`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["FocusDetector"] --> c["CascaderMenu"]
  p1["NBaseMenuMask"] --> c
  p2["NCascaderSubmenu"] --> c
  p3["NEmpty"] --> c
  c --> u0["Cascader"]
```

**Components built on CascaderMenu**

- [Cascader](naive-ui-cascader.md)

## Similarity

```mermaid
quadrantChart
    title CascaderMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CascaderMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderOption: [0.53, 0.40]
    CascaderSubmenu: [0.52, 0.47]
    TransferList · naive-ui: [0.50, 0.54]
    TransferList · naive-ui: [0.50, 0.57]
    TransferListItem: [0.48, 0.57]
    TreeNode: [0.45, 0.42]
    Tree: [0.44, 0.39]
    MotionWrapper: [0.43, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CascaderOption](naive-ui-cascaderoption.md) | naive-ui | Vue | 58.7 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to focus. Not found in either: what it is for. |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | naive-ui | Vue | 63.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can react to focus. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 67.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can react to focus, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 69.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can react to focus, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll, react to focus and react to hover. Not found in either: what it is for. |
| [TreeNode](naive-ui-treenode.md) | naive-ui | Vue | 60.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll, react to focus and react to hover. Only TreeNode has text that can take drag and drop. Not found in either: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only Tree can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll, react to focus and react to hover. Only MotionWrapper can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
