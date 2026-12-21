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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, options, disabled, virtualScroll, sourceTitle, selectAllText, clearText, targetTitle, filterable, sourceFilterable, targetFilterable, showSelected, sourceFilterPlaceholder, targetFilterPlaceholder, filter, size, renderSourceLabel, renderTargetLabel, renderSourceList, renderTargetList, onUpdate:value, onUpdateValue, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 238898 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 34971 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 191.2 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 24 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: value, defaultValue, options, disabled, sourceTitle, targetTitle, filter, size, renderSourceLabel, renderTargetLabel, renderSourceList, renderTargetList, onUpdate:value, onUpdateValue, onChange. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 398 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
