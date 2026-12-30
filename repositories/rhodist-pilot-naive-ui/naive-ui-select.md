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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: to, bordered, clearable, clearCreatedOptionsOnClear, clearFilterAfterSelect, options, defaultValue, keyboard, value, placeholder, menuProps, multiple, size, menuSize, filterable, disabled, remote, loading, filter, placement, widthMode, tag, onCreate, fallbackOption, show, showArrow, maxTagCount, ellipsisTagPopoverProps, consistentMenuWidth, virtualScroll, labelField, valueField, childrenField, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, ignoreComposition, showOnFocus, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, resetMenuOnOptionsChange, status, showCheckmark, scrollbarProps, items. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 242.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 34.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 323.8 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 120 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1111 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 56 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: to, bordered, options, defaultValue, value, menuProps, size, menuSize, disabled, filter, placement, onCreate, fallbackOption, show, maxTagCount, ellipsisTagPopoverProps, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, status, scrollbarProps, onChange, items. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showArrow / showOnFocus / showCheckmark. Combine them into a single input that lists the options. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 16 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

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
