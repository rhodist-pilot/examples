---
name: PanelHeader
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/panelHeader.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.91
findings:
  - component description
  - composed content
  - controlled uncontrolled support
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
rhodist version: source-42e1f44fabbe
---

# PanelHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PanelHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PanelHeader"]{1.0000, 0.8472, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mergedClsPrefix, value, monthBeforeYear, monthYearSeparator, fastYearSelect, fastMonthSelect, calendarMonth, calendarYear, onUpdateValue. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 142282 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 434.6 KB of code from outside its repository, most of it from date-fns, vueuc, lodash-es. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20500 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'onUpdateValue', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: onUpdateValue. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MonthPanel"] --> c["PanelHeader"]
  p1["VBinder"] --> c
  p2["VFollower"] --> c
  p3["VTarget"] --> c
  c --> u0["Date"]
  c --> u1["Daterange"]
  c --> u2["Datetime"]
  c --> u3["Datetimerange"]
```

**Components built on PanelHeader**

- [Date](naive-ui-date.md)
- [Daterange](naive-ui-daterange.md)
- [Datetime](naive-ui-datetime.md)
- [Datetimerange](naive-ui-datetimerange.md)

## Similarity

```mermaid
quadrantChart
    title PanelHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PanelHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    Date: [0.45, 0.40]
    NButton: [0.45, 0.56]
    XButton: [0.45, 0.56]
    TransferHeader: [0.45, 0.47]
    Month: [0.44, 0.51]
    Daterange: [0.44, 0.57]
    Panel: [0.43, 0.41]
    Modal: [0.42, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Date](naive-ui-date.md) | naive-ui | Vue | 61.0 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Daterange](naive-ui-daterange.md) | naive-ui | Vue | 70.8 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [Panel](naive-ui-panel.md) | naive-ui | Vue | 61.7 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Modal has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
