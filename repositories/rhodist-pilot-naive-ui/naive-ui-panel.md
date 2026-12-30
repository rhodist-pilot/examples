---
name: Panel
repository: rhodist-pilot/naive-ui
source: src/time-picker/src/Panel.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.73
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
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

# Panel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Panel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Panel"]{1.0000, 0.5768, 0.2143, 0.0000, 0.5000, 0.8914, 1.0000, 0.5417, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: actions, showHour, showMinute, showSecond, showPeriod, isHourInvalid, isMinuteInvalid, isSecondInvalid, isAmPmInvalid, isValueInvalid, hourValue, minuteValue, secondValue, amPmValue, isHourDisabled, isMinuteDisabled, isSecondDisabled, onHourClick, onMinuteClick, onSecondClick, onAmPmClick, onNowClick, clearText, nowText, confirmText, transitionDisabled, onClearClick, onConfirmClick, onFocusin, onFocusout, onFocusDetectorFocus, onKeydown, hours, minutes, seconds, use12Hours. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 113.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 149.3 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: onHourClick, onMinuteClick, onSecondClick, onAmPmClick. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 36 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: actions, hourValue, minuteValue, secondValue, amPmValue, isHourDisabled, isMinuteDisabled, isSecondDisabled, onHourClick, onMinuteClick, onSecondClick, onAmPmClick, onNowClick, onClearClick, onConfirmClick, onFocusin, onFocusout, onFocusDetectorFocus, onKeydown, hours, minutes, seconds. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showHour / showMinute / showSecond / showPeriod; isHourInvalid / isMinuteInvalid / isSecondInvalid / isAmPmInvalid / isValueInvalid. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 376 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Panel.tsx:206`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["NBaseFocusDetector"] --> c["Panel"]
  p1["NButton"] --> c
  p2["NScrollbar"] --> c
  p3["PanelCol"] --> c
  c --> u0["TimePicker"]
```

**Components built on Panel**

- [TimePicker](naive-ui-timepicker.md)

## Similarity

```mermaid
quadrantChart
    title Panel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Panel: [0.93, 0.50] radius: 8, color: #1a7f37
    NButton: [0.45, 0.64]
    XButton: [0.45, 0.64]
    Month: [0.45, 0.59]
    TransferHeader: [0.45, 0.55]
    PanelHeader: [0.43, 0.59]
    Date: [0.42, 0.49]
    Daterange: [0.42, 0.65]
    Tabs: [0.41, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll and react to hover. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll and react to hover. Not found in this one: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Not found in either: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one can scroll and react to hover. Not found in either: what it is for. |
| [PanelHeader](naive-ui-panelheader.md) | naive-ui | Vue | 66.9 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only PanelHeader can appear elsewhere on the page. Not found in either: what it is for. |
| [Date](naive-ui-date.md) | naive-ui | Vue | 61.0 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Date can appear elsewhere on the page. Not found in either: what it is for. |
| [Daterange](naive-ui-daterange.md) | naive-ui | Vue | 70.8 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Daterange can appear elsewhere on the page. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only Tabs has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
