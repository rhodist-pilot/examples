---
name: Datetime
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/datetime.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.96
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - simple functions
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Datetime

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Datetime
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Datetime"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.9500, 1.0000, 0.7500, 1.0000, 1.0000}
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

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 276349 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38345 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 505.5 KB of code from outside its repository, most of it from date-fns, lodash-es, vueuc. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `datetime.tsx:47`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["BackwardIcon"] --> c["Datetime"]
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

**Components built on Datetime**

- [DatePicker](naive-ui-datepicker.md)

## Similarity

```mermaid
quadrantChart
    title Datetime
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Datetime: [0.93, 0.50] radius: 8, color: #1a7f37
    TimePicker: [0.54, 0.31]
    Datetimerange: [0.53, 0.48]
    DynamicTags: [0.53, 0.34]
    DatePicker: [0.52, 0.43]
    DynamicInput: [0.52, 0.36]
    ThemeEditor: [0.51, 0.33]
    Mention: [0.50, 0.28]
    AutoComplete: [0.50, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TimePicker](naive-ui-timepicker.md) | naive-ui | Vue | 59.5 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [Datetimerange](naive-ui-datetimerange.md) | naive-ui | Vue | 69.6 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DynamicTags](naive-ui-dynamictags.md) | naive-ui | Vue | 61.4 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [DatePicker](naive-ui-datepicker.md) | naive-ui | Vue | 67.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DynamicInput](naive-ui-dynamicinput.md) | naive-ui | Vue | 62.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [ThemeEditor](naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only ThemeEditor has a file field that can change a value. Not found in this one: what it is for. |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [AutoComplete](naive-ui-autocomplete.md) | naive-ui | Vue | 60.1 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
