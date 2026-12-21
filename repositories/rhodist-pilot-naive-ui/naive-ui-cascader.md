---
name: Cascader
repository: rhodist-pilot/naive-ui
source: src/cascader/src/Cascader.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.81
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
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

# Cascader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Cascader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Cascader"]{1.0000, 0.5995, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.5904, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: allowCheckingNotLoaded, to, bordered, options, value, defaultValue, placeholder, multiple, size, filterable, disabled, disabledField, expandTrigger, clearable, clearFilterAfterSelect, remote, onLoad, separator, filter, placement, cascade, leafOnly, showPath, show, maxTagCount, ellipsisTagPopoverProps, menuProps, filterMenuProps, virtualScroll, checkStrategy, valueField, labelField, childrenField, renderLabel, status, onUpdate:value, onUpdateValue, onUpdate:show, onUpdateShow, onBlur, onFocus, getColumnStyle, spinProps, renderPrefix, renderSuffix, scrollbarProps, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 299502 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 42282 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 323.8 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 133. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1221 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 47 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: to, bordered, options, value, defaultValue, size, disabled, expandTrigger, onLoad, filter, placement, show, maxTagCount, ellipsisTagPopoverProps, menuProps, filterMenuProps, checkStrategy, renderLabel, status, onUpdate:value, onUpdateValue, onUpdate:show, onUpdateShow, onBlur, onFocus, getColumnStyle, spinProps, renderPrefix, renderSuffix, scrollbarProps, onChange. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CascaderMenu"] --> c["Cascader"]
  p1["CascaderSelectMenu"] --> c
  p2["NInternalSelection"] --> c
  p3["VBinder"] --> c
  p4["VFollower"] --> c
  p5["VTarget"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Cascader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Cascader: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeSelect: [0.49, 0.49]
    Select: [0.46, 0.51]
    Selection: [0.46, 0.57]
    Transfer · naive-ui: [0.45, 0.58]
    Transfer · naive-ui: [0.44, 0.54]
    Pagination: [0.41, 0.47]
    DataTable: [0.41, 0.63]
    Mention: [0.40, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TreeSelect](naive-ui-treeselect.md) | naive-ui | Vue | 60.1 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only TreeSelect can work in a form, and has text that can take drag and drop. Not found in either: what it is for. |
| [Select](naive-ui-select.md) | naive-ui | Vue | 61.7 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has a checkbox that can change a value and be on or off. Not found in either: what it is for. |
| [Selection](naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one can scroll, and has a checkbox that can change a value and be on or off. Not found in this one: what it is for. |
| [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) | naive-ui | Vue | 65.3 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only this one can appear elsewhere on the page. Only Transfer · naive-ui can work in a form, and has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) | naive-ui | Vue | 63.2 | Both have a checkbox that can carry a label, respond to keys and be pressed, and have a text field that can take focus when shown. | Only this one can appear elsewhere on the page. Only Transfer · naive-ui can work in a form, and has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [Pagination](naive-ui-pagination.md) | naive-ui | Vue | 59.3 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has a checkbox that can change a value and be on or off. Only Pagination has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [DataTable](naive-ui-datatable.md) | naive-ui | Vue | 68.9 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one has a checkbox that can change a value and be on or off. Only DataTable has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only Mention has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
