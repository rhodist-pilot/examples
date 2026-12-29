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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: mergedClsPrefix, value, monthBeforeYear, monthYearSeparator, fastYearSelect, fastMonthSelect, calendarMonth, calendarYear, onUpdateValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 142.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 434.6 KB of code from outside its repository, mostly from date-fns, vueuc, lodash-es. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: onUpdateValue. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: onUpdateValue. Add a type to each one. _Effort: medium._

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
