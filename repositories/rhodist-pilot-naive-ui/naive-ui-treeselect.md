---
name: TreeSelect
repository: rhodist-pilot/naive-ui
source: src/tree-select/src/TreeSelect.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.07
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
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TreeSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeSelect"]{1.0000, 0.5973, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.6744, 1.0000, 0.6667, 1.0000}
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
- **Input documentation.** Undocumented inputs: bordered, cascade, checkable, clearable, clearFilterAfterSelect, consistentMenuWidth, defaultShow, defaultValue, disabled, filterable, checkStrategy, loading, maxTagCount, multiple, showLine, showPath, separator, options, placeholder, placement, show, size, value, to, menuProps, virtualScroll, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show, leafOnly. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 326.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 45.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 323.8 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 92 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1101 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `TreeSelect.tsx:1004`: `tabIndex` should only be declared on interactive elements.

#### API Design

- **Input count.** The component takes 43 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: defaultValue, disabled, checkStrategy, maxTagCount, options, placement, show, size, value, to, menuProps, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showLine / showPath. Combine them into a single input that lists the options. _Effort: large._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: leafOnly. Mark each one as deprecated and name its replacement. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseFocusDetector"] --> c["TreeSelect"]
  p1["NInternalSelection"] --> c
  p2["NTree"] --> c
  p3["VBinder"] --> c
  p4["VFollower"] --> c
  p5["VTarget"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TreeSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.49, 0.51]
    Transfer · naive-ui: [0.44, 0.59]
    Transfer · naive-ui: [0.43, 0.55]
    Select: [0.42, 0.53]
    Selection: [0.41, 0.58]
    Tree: [0.38, 0.47]
    Pagination: [0.37, 0.49]
    DataTable: [0.37, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cascader](naive-ui-cascader.md) | naive-ui | Vue | 60.8 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only this one can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) | naive-ui | Vue | 65.3 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only this one can appear elsewhere on the page, and has text that can take drag and drop. Only Transfer · naive-ui has a text field that can set how many lines it shows and limit its length, and has a button that can be disabled. Not found in either: what it is for. |
| [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) | naive-ui | Vue | 63.2 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only this one can appear elsewhere on the page, and has text that can take drag and drop. Only Transfer · naive-ui has a text field that can set how many lines it shows and limit its length, and has a button that can be disabled. Not found in either: what it is for. |
| [Select](naive-ui-select.md) | naive-ui | Vue | 61.7 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has text that can take drag and drop, and has a checkbox that can change a value and be on or off. Not found in either: what it is for. |
| [Selection](naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has text that can take drag and drop, and has a checkbox that can change a value and be on or off. Not found in this one: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have text that can take drag and drop, and have a checkbox that can carry a label, respond to keys and be pressed. | Only this one has a text field that can take focus when shown, be read-only and show a hint. Not found in either: what it is for. |
| [Pagination](naive-ui-pagination.md) | naive-ui | Vue | 59.3 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has text that can take drag and drop, and has a checkbox that can change a value and be on or off. Only Pagination has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [DataTable](naive-ui-datatable.md) | naive-ui | Vue | 68.9 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has text that can take drag and drop, and has a checkbox that can change a value and be on or off. Only DataTable has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
