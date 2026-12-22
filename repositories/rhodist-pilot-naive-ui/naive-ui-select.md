---
name: Select
repository: rhodist-pilot/naive-ui
source: src/select/src/Select.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.68
findings:
  - boolean input hygiene
  - component description
  - controlled uncontrolled support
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
rhodist version: source-28849daf2d67
---

# Select

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Select"]{1.0000, 0.6029, 0.2194, 0.0000, 0.5000, 0.5833, 1.0000, 0.7143, 1.0000, 1.0000, 1.0000}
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
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, bordered, clearable, clearCreatedOptionsOnClear, clearFilterAfterSelect, options, defaultValue, keyboard, value, placeholder, menuProps, multiple, size, menuSize, filterable, disabled, remote, loading, filter, placement, widthMode, tag, onCreate, fallbackOption, show, showArrow, maxTagCount, ellipsisTagPopoverProps, consistentMenuWidth, virtualScroll, labelField, valueField, childrenField, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, ignoreComposition, showOnFocus, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, resetMenuOnOptionsChange, status, showCheckmark, scrollbarProps, items. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 242424 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 34695 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 323.8 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 120. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1111 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input count.** The component takes 56 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: to, bordered, options, defaultValue, value, menuProps, size, menuSize, disabled, filter, placement, onCreate, fallbackOption, show, maxTagCount, ellipsisTagPopoverProps, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, status, scrollbarProps, onChange, items. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showArrow / showOnFocus / showCheckmark. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 16 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NInternalSelection"] --> c["Select"]
  p1["NInternalSelectMenu"] --> c
  p2["VBinder"] --> c
  p3["VFollower"] --> c
  p4["VTarget"] --> c
  c --> u0["Pagination"]
```

**Components built on Select**

- [Pagination](naive-ui-pagination.md)

## Similarity

```mermaid
quadrantChart
    title Select
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select: [0.93, 0.50] radius: 8, color: #1a7f37
    Selection: [0.50, 0.55]
    Cascader: [0.46, 0.49]
    Mention: [0.45, 0.44]
    AutoComplete: [0.45, 0.47]
    Pagination: [0.44, 0.46]
    DataTable: [0.44, 0.62]
    InputOtp: [0.44, 0.50]
    ColorInputUnit: [0.44, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Selection](naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only this one can scroll. Not found in this one: what it is for. |
| [Cascader](naive-ui-cascader.md) | naive-ui | Vue | 60.8 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only Cascader has a checkbox that can change a value and be on or off. Not found in either: what it is for. |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only Mention has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [AutoComplete](naive-ui-autocomplete.md) | naive-ui | Vue | 60.1 | Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only AutoComplete has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [Pagination](naive-ui-pagination.md) | naive-ui | Vue | 59.3 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only Pagination has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [DataTable](naive-ui-datatable.md) | naive-ui | Vue | 68.9 | Both have a text field that can take focus when shown, respond to keys, take focus and react to focus. | Only DataTable has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [InputOtp](naive-ui-inputotp.md) | naive-ui | Vue | 61.8 | Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only InputOtp has a text field that can set how many lines it shows and limit its length. Not found in either: what it is for. |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only ColorInputUnit has a text field that can set how many lines it shows and limit its length. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
