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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, cascade, checkable, clearable, clearFilterAfterSelect, consistentMenuWidth, defaultShow, defaultValue, disabled, filterable, checkStrategy, loading, maxTagCount, multiple, showLine, showPath, separator, options, placeholder, placement, show, size, value, to, menuProps, virtualScroll, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show, leafOnly. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 326436 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 45248 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 323.8 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 92. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1101 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `TreeSelect.tsx:1004`: `tabIndex` should only be declared on interactive elements.

#### API Design

- **Input count.** The component takes 43 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: defaultValue, disabled, checkStrategy, maxTagCount, options, placement, show, size, value, to, menuProps, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showLine / showPath. _Effort: large._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: leafOnly. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
