---
name: Datetimerange
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/datetimerange.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.57
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Datetimerange

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Datetimerange
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Datetimerange"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.8145, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 309377 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 41243 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 505.5 KB of code from outside its repository, most of it from date-fns, lodash-es, vueuc. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 428 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `datetimerange.tsx:54`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["BackwardIcon"] --> c["Datetimerange"]
  p1["FastBackwardIcon"] --> c
  p2["FastForwardIcon"] --> c
  p3["ForwardIcon"] --> c
  p4["NBaseFocusDetector"] --> c
  p5["NButton"] --> c
  p6["NInput"] --> c
  p7["NTimePicker"] --> c
  p8["NxButton"] --> c
  p9["PanelHeader"] --> c
  c --> u0["DatePicker"]
```

**Components built on Datetimerange**

- [DatePicker](naive-ui-datepicker.md)

## Similarity

```mermaid
quadrantChart
    title Datetimerange
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Datetimerange: [0.93, 0.50] radius: 8, color: #1a7f37
    TimePicker: [0.53, 0.33]
    Datetime: [0.53, 0.52]
    DatePicker: [0.52, 0.46]
    DynamicTags: [0.52, 0.36]
    DynamicInput: [0.52, 0.38]
    ThemeEditor: [0.51, 0.35]
    Mention: [0.49, 0.30]
    AutoComplete: [0.49, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TimePicker](naive-ui-timepicker.md) | naive-ui | Vue | 59.5 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [Datetime](naive-ui-datetime.md) | naive-ui | Vue | 71.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DatePicker](naive-ui-datepicker.md) | naive-ui | Vue | 67.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DynamicTags](naive-ui-dynamictags.md) | naive-ui | Vue | 61.4 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [DynamicInput](naive-ui-dynamicinput.md) | naive-ui | Vue | 62.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [ThemeEditor](naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only ThemeEditor has a file field that can change a value. Not found in this one: what it is for. |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [AutoComplete](naive-ui-autocomplete.md) | naive-ui | Vue | 60.1 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
