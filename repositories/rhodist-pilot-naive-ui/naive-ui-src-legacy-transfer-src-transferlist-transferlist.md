---
name: TransferList
repository: rhodist-pilot/naive-ui
source: src/legacy-transfer/src/TransferList.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.07
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - element access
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

# TransferList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TransferList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TransferList"]{1.0000, 0.7440, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: virtualScroll, itemSize, options, disabled, isMounted, isInputing, source. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 95.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 182.5 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: options. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: isMounted / isInputing. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: options. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `TransferList.tsx:8`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["NEmpty"] --> c["TransferList"]
  p1["NScrollbar"] --> c
  p2["NTransferListItem"] --> c
  p3["TransitionGroup"] --> c
  p4["VirtualList"] --> c
  c --> u0["Transfer"]
```

**Components built on TransferList**

- [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md)

## Similarity

```mermaid
quadrantChart
    title TransferList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TransferList · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TransferList · naive-ui: [0.56, 0.54]
    CascaderOption: [0.55, 0.36]
    CascaderSubmenu: [0.54, 0.43]
    TransferListItem · naive-ui: [0.53, 0.54]
    CascaderMenu: [0.50, 0.46]
    TreeNode: [0.47, 0.39]
    MotionWrapper: [0.45, 0.49]
    TransferListItem · naive-ui: [0.43, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) | naive-ui | Vue | 69.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Not found in either: what it is for. |
| [CascaderOption](naive-ui-cascaderoption.md) | naive-ui | Vue | 58.7 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll. Only CascaderOption has an icon that can draw a picture. Not found in either: what it is for. |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | naive-ui | Vue | 63.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only CascaderSubmenu has an icon that can draw a picture. Not found in either: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only CascaderMenu can react to focus, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TreeNode](naive-ui-treenode.md) | naive-ui | Vue | 60.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover. Only TreeNode has text that can take drag and drop, and has an icon that can draw a picture. Not found in either: what it is for. |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll and react to hover. Only MotionWrapper can work in a form, has text that can take drag and drop, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 72.2 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one can scroll, and has text that can be disabled and be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
