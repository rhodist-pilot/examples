---
name: Daterange
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/daterange.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.85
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

# Daterange

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Daterange
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Daterange"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.9392, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Bundle size.** The raw bundle is 184493 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25077 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 434.6 KB of code from outside its repository, most of it from date-fns, vueuc, lodash-es. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 339 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `daterange.tsx:51`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["BackwardIcon"] --> c["Daterange"]
  p1["FastBackwardIcon"] --> c
  p2["FastForwardIcon"] --> c
  p3["ForwardIcon"] --> c
  p4["NBaseFocusDetector"] --> c
  p5["NButton"] --> c
  p6["NxButton"] --> c
  p7["PanelHeader"] --> c
  c --> u0["DatePicker"]
```

**Components built on Daterange**

- [DatePicker](naive-ui-datepicker.md)

## Similarity

```mermaid
quadrantChart
    title Daterange
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Daterange: [0.93, 0.50] radius: 8, color: #1a7f37
    PanelHeader: [0.44, 0.43]
    Date: [0.43, 0.34]
    Month: [0.42, 0.44]
    Panel: [0.42, 0.35]
    NButton: [0.41, 0.49]
    XButton: [0.41, 0.49]
    TransferHeader: [0.41, 0.40]
    Modal: [0.40, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PanelHeader](naive-ui-panelheader.md) | naive-ui | Vue | 66.9 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [Date](naive-ui-date.md) | naive-ui | Vue | 61.0 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Panel](naive-ui-panel.md) | naive-ui | Vue | 61.7 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Modal has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
