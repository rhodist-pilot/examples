---
name: TimePicker
repository: rhodist-pilot/naive-ui
source: src/time-picker/src/TimePicker.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 59.52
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
rhodist version: source-104857db1256
---

# TimePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimePicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TimePicker"]{1.0000, 0.5728, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.6842, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: to, bordered, actions, defaultValue, defaultFormattedValue, placeholder, placement, value, format, valueFormat, formattedValue, isHourDisabled, size, isMinuteDisabled, isSecondDisabled, inputReadonly, clearable, status, onUpdate:value, onUpdateValue, onUpdate:show, onUpdateShow, onUpdateFormattedValue, onUpdate:formattedValue, onBlur, onConfirm, onClear, onFocus, timeZone, showIcon, disabled, show, hours, minutes, seconds, use12Hours, stateful, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 224.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 32.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 460.6 KB of code from outside its repository, mostly from date-fns, lodash-es, date-fns-tz. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 38 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: to, bordered, actions, defaultValue, placement, value, formattedValue, isHourDisabled, size, isMinuteDisabled, isSecondDisabled, status, onUpdate:value, onUpdateValue, onUpdate:show, onUpdateShow, onUpdateFormattedValue, onUpdate:formattedValue, onBlur, onConfirm, onClear, onFocus, disabled, show, hours, minutes, seconds, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 100 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1063 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NBaseIcon"] --> c["TimePicker"]
  p1["NInput"] --> c
  p2["Panel"] --> c
  p3["TimeIcon"] --> c
  p4["VBinder"] --> c
  p5["VFollower"] --> c
  p6["VTarget"] --> c
  c --> u0["Datetime"]
  c --> u1["Datetimerange"]
```

**Components built on TimePicker**

- [Datetime](naive-ui-datetime.md)
- [Datetimerange](naive-ui-datetimerange.md)

## Similarity

```mermaid
quadrantChart
    title TimePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    DynamicTags: [0.54, 0.53]
    Datetime: [0.54, 0.69]
    Datetimerange: [0.53, 0.67]
    DynamicInput: [0.53, 0.55]
    DatePicker: [0.53, 0.63]
    ThemeEditor: [0.52, 0.52]
    Mention: [0.50, 0.47]
    AutoComplete: [0.50, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DynamicTags](naive-ui-dynamictags.md) | naive-ui | Vue | 61.4 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Datetime](naive-ui-datetime.md) | naive-ui | Vue | 71.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [Datetimerange](naive-ui-datetimerange.md) | naive-ui | Vue | 69.6 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [DynamicInput](naive-ui-dynamicinput.md) | naive-ui | Vue | 62.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [DatePicker](naive-ui-datepicker.md) | naive-ui | Vue | 67.0 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [ThemeEditor](naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only ThemeEditor has a file field that can change a value. Not found in this one: what it is for. |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [AutoComplete](naive-ui-autocomplete.md) | naive-ui | Vue | 60.1 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can work in a form, and has a button that can be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
