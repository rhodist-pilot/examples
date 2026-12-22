---
name: Date
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/date.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.02
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Date

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Date
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Date"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'type', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 153207 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 22360 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 434.6 KB of code from outside its repository, most of it from date-fns, vueuc, lodash-es. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `date.tsx:64`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["BackwardIcon"] --> c["Date"]
  p1["FastBackwardIcon"] --> c
  p2["FastForwardIcon"] --> c
  p3["ForwardIcon"] --> c
  p4["NBaseFocusDetector"] --> c
  p5["NButton"] --> c
  p6["NxButton"] --> c
  p7["PanelHeader"] --> c
  c --> u0["DatePicker"]
```

**Components built on Date**

- [DatePicker](naive-ui-datepicker.md)

## Similarity

```mermaid
quadrantChart
    title Date
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Date: [0.93, 0.50] radius: 8, color: #1a7f37
    PanelHeader: [0.45, 0.60]
    Daterange: [0.43, 0.66]
    NButton: [0.43, 0.65]
    XButton: [0.43, 0.65]
    Month: [0.43, 0.60]
    TransferHeader: [0.43, 0.56]
    Panel: [0.42, 0.51]
    Modal: [0.41, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PanelHeader](naive-ui-panelheader.md) | naive-ui | Vue | 66.9 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [Daterange](naive-ui-daterange.md) | naive-ui | Vue | 70.8 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [Panel](naive-ui-panel.md) | naive-ui | Vue | 61.7 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Modal has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
