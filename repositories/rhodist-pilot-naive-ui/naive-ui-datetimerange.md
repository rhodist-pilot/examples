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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 309.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 41.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 505.5 KB of code from outside its repository, mostly from date-fns, lodash-es, vueuc. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 428 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
