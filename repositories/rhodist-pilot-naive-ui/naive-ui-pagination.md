---
name: Pagination
repository: rhodist-pilot/naive-ui
source: src/pagination/src/Pagination.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 59.3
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
rhodist version: source-253f0ffe9790
---

# Pagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Pagination"]{1.0000, 0.5657, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.6129, 1.0000, 0.6667, 1.0000}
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
- **Input documentation.** Undocumented inputs: simple, page, defaultPage, itemCount, pageCount, defaultPageCount, showSizePicker, pageSize, defaultPageSize, pageSizes, showQuickJumper, size, disabled, pageSlot, selectProps, prev, next, goto, prefix, suffix, label, displayOrder, to, showQuickJumpDropdown, scrollbarProps, onUpdate:page, onUpdatePage, onUpdate:pageSize, onUpdatePageSize, onPageSizeChange, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 353.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 50.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 323.8 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 31 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: pageSizes, size, selectProps, prev, next, goto, prefix, suffix, label, displayOrder, to, scrollbarProps, onUpdate:page, onUpdatePage, onUpdate:pageSize, onUpdatePageSize, onPageSizeChange, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showSizePicker / showQuickJumper / showQuickJumpDropdown. Combine them into a single input that lists the options. _Effort: large._

#### Code Quality

- **Complexity.** One function has 58 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 937 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: onPageSizeChange, onChange. Mark each one as deprecated and name its replacement. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BackwardIcon"] --> c["Pagination"]
  p1["ForwardIcon"] --> c
  p2["NBaseIcon"] --> c
  p3["NInput"] --> c
  p4["NPopselect"] --> c
  p5["NSelect"] --> c
  c --> u0["DataTable"]
```

**Components built on Pagination**

- [DataTable](naive-ui-datatable.md)

## Similarity

```mermaid
quadrantChart
    title Pagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination: [0.93, 0.50] radius: 8, color: #1a7f37
    Mention: [0.52, 0.48]
    AutoComplete: [0.52, 0.51]
    DataTable: [0.52, 0.66]
    InputOtp: [0.52, 0.54]
    ColorInputUnit: [0.51, 0.58]
    Input: [0.51, 0.59]
    InputPreset: [0.51, 0.62]
    InputNumber: [0.51, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [AutoComplete](naive-ui-autocomplete.md) | naive-ui | Vue | 60.1 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DataTable](naive-ui-datatable.md) | naive-ui | Vue | 68.9 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [InputOtp](naive-ui-inputotp.md) | naive-ui | Vue | 61.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Input](naive-ui-input.md) | naive-ui | Vue | 64.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [InputPreset](naive-ui-inputpreset.md) | naive-ui | Vue | 66.5 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [InputNumber](naive-ui-inputnumber.md) | naive-ui | Vue | 55.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
