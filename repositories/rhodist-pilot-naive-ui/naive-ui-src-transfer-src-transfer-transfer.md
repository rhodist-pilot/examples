---
name: Transfer
repository: rhodist-pilot/naive-ui
source: src/transfer/src/Transfer.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.2
findings:
  - component description
  - composed content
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

# Transfer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Transfer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Transfer"]{1.0000, 0.6086, 0.2143, 0.0000, 0.5000, 0.9228, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: value, defaultValue, options, disabled, virtualScroll, sourceTitle, selectAllText, clearText, targetTitle, filterable, sourceFilterable, targetFilterable, showSelected, sourceFilterPlaceholder, targetFilterPlaceholder, filter, size, renderSourceLabel, renderTargetLabel, renderSourceList, renderTargetList, onUpdate:value, onUpdateValue, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 238.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 191.2 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 24 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, defaultValue, options, disabled, sourceTitle, targetTitle, filter, size, renderSourceLabel, renderTargetLabel, renderSourceList, renderTargetList, onUpdate:value, onUpdateValue, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 398 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NScrollbar"] --> c["Transfer"]
  p1["NTransferFilter"] --> c
  p2["NTransferHeader"] --> c
  p3["NTransferList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Transfer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Transfer · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Transfer · naive-ui: [0.55, 0.54]
    DynamicTags: [0.49, 0.47]
    DynamicInput: [0.49, 0.48]
    TimePicker: [0.48, 0.44]
    Datetime: [0.47, 0.63]
    Datetimerange: [0.47, 0.61]
    DatePicker: [0.46, 0.56]
    ThemeEditor: [0.46, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) | naive-ui | Vue | 65.3 | Both have a text field that can scroll and set how many lines it shows, and have a checkbox that can carry a label and respond to keys. | Not found in either: what it is for. |
| [DynamicTags](naive-ui-dynamictags.md) | naive-ui | Vue | 61.4 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Not found in either: what it is for. |
| [DynamicInput](naive-ui-dynamicinput.md) | naive-ui | Vue | 62.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Not found in either: what it is for. |
| [TimePicker](naive-ui-timepicker.md) | naive-ui | Vue | 59.5 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only TimePicker can appear elsewhere on the page. Not found in either: what it is for. |
| [Datetime](naive-ui-datetime.md) | naive-ui | Vue | 71.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only Datetime can appear elsewhere on the page. Not found in either: what it is for. |
| [Datetimerange](naive-ui-datetimerange.md) | naive-ui | Vue | 69.6 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only Datetimerange can appear elsewhere on the page. Not found in either: what it is for. |
| [DatePicker](naive-ui-datepicker.md) | naive-ui | Vue | 67.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only DatePicker can appear elsewhere on the page. Not found in either: what it is for. |
| [ThemeEditor](naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one has a checkbox that can carry a label, change a value and be on or off. Only ThemeEditor can appear elsewhere on the page, and has a file field that can change a value. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
