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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: actions, showHour, showMinute, showSecond, showPeriod, isHourInvalid, isMinuteInvalid, isSecondInvalid, isAmPmInvalid, isValueInvalid, hourValue, minuteValue, secondValue, amPmValue, isHourDisabled, isMinuteDisabled, isSecondDisabled, onHourClick, onMinuteClick, onSecondClick, onAmPmClick, onNowClick, clearText, nowText, confirmText, transitionDisabled, onClearClick, onConfirmClick, onFocusin, onFocusout, onFocusDetectorFocus, onKeydown, hours, minutes, seconds, use12Hours. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 113915 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 149.3 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15819 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'onHourClick', 'onMinuteClick', 'onSecondClick', 'onAmPmClick', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 36 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: actions, hourValue, minuteValue, secondValue, amPmValue, isHourDisabled, isMinuteDisabled, isSecondDisabled, onHourClick, onMinuteClick, onSecondClick, onAmPmClick, onNowClick, onClearClick, onConfirmClick, onFocusin, onFocusout, onFocusDetectorFocus, onKeydown, hours, minutes, seconds. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showHour / showMinute / showSecond / showPeriod; isHourInvalid / isMinuteInvalid / isSecondInvalid / isAmPmInvalid / isValueInvalid. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 376 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
