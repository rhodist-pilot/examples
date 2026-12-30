---
name: Input
repository: rhodist-pilot/naive-ui
source: src/input/src/Input.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.67
findings:
  - boolean input hygiene
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - no direct markup
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Input"]{1.0000, 1.0000, 0.5864, 0.2255, 0.0000, 0.5000, 0.5833, 1.0000, 0.7647, 0.5000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: bordered, type, placeholder, defaultValue, value, disabled, size, rows, round, minlength, maxlength, clearable, autosize, pair, separator, readonly, passivelyActivated, showPasswordOn, stateful, autofocus, inputProps, resizable, showCount, loading, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, attrSize, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur, internalDeactivateOnEnter, internalForceFocus, internalLoadingBeforeSuffix. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 127.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 164.8 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 146 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1442 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Input.tsx:29`: Identifier 'Fragment' is imported but never used.
  - `Input.tsx:1140`: `tabIndex` should only be declared on interactive elements.

#### API Design

- **Input count.** The component takes 51 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: bordered, type, placeholder, defaultValue, value, disabled, size, rows, minlength, maxlength, autosize, showPasswordOn, inputProps, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, textDecoration, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showCount / showPasswordToggle. Combine them into a single input that lists the options. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["EyeIcon"] --> c["Input"]
  p1["EyeOffIcon"] --> c
  p2["NBaseClear"] --> c
  p3["NBaseIcon"] --> c
  p4["NBaseSuffix"] --> c
  p5["NScrollbar"] --> c
  p6["VResizeObserver"] --> c
  p7["WordCount"] --> c
  c --> u0["AutoComplete"]
  c --> u1["ColorInputUnit"]
  c --> u2["DatePicker"]
  c --> u3["Datetime"]
  c --> u4["Datetimerange"]
  c --> u5["DynamicTags"]
  c --> u6["InputNumber"]
  c --> u7["InputOtp"]
  c --> u8["InputPreset"]
  c --> u9["Mention"]
  c --> u10["6 more"]
```

**Components built on Input**

- [AutoComplete](naive-ui-autocomplete.md)
- [ColorInputUnit](naive-ui-colorinputunit.md)
- [DatePicker](naive-ui-datepicker.md)
- [Datetime](naive-ui-datetime.md)
- [Datetimerange](naive-ui-datetimerange.md)
- [DynamicTags](naive-ui-dynamictags.md)
- [InputNumber](naive-ui-inputnumber.md)
- [InputOtp](naive-ui-inputotp.md)
- [InputPreset](naive-ui-inputpreset.md)
- [Mention](naive-ui-mention.md)

<details>
<summary>6 more</summary>

- [Pagination](naive-ui-pagination.md)
- [PairPreset](naive-ui-pairpreset.md)
- [ThemeEditor](naive-ui-themeeditor.md)
- [TimePicker](naive-ui-timepicker.md)
- [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md)
- [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorInputUnit: [0.71, 0.49]
    InputPreset: [0.71, 0.53]
    InputNumber: [0.71, 0.34]
    TransferFilter · naive-ui: [0.71, 0.51]
    TransferFilter · naive-ui: [0.71, 0.52]
    Selection: [0.58, 0.50]
    InputOtp: [0.55, 0.45]
    PairPreset: [0.54, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [InputPreset](naive-ui-inputpreset.md) | naive-ui | Vue | 66.5 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [InputNumber](naive-ui-inputnumber.md) | naive-ui | Vue | 55.3 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 65.3 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 66.2 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [Selection](naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one has a text field that can scroll, set how many lines it shows and limit its length. Only Selection can appear elsewhere on the page. |
| [InputOtp](naive-ui-inputotp.md) | naive-ui | Vue | 61.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in InputOtp: what it is for. |
| [PairPreset](naive-ui-pairpreset.md) | naive-ui | Vue | 65.9 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in PairPreset: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
