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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, type, placeholder, defaultValue, value, disabled, size, rows, round, minlength, maxlength, clearable, autosize, pair, separator, readonly, passivelyActivated, showPasswordOn, stateful, autofocus, inputProps, resizable, showCount, loading, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, attrSize, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur, internalDeactivateOnEnter, internalForceFocus, internalLoadingBeforeSuffix. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 127173 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 164.8 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19590 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 146. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1442 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Input.tsx:29`: Identifier 'Fragment' is imported but never used.
  - `Input.tsx:1140`: `tabIndex` should only be declared on interactive elements.

#### API Design

- **Input count.** The component takes 51 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: bordered, type, placeholder, defaultValue, value, disabled, size, rows, minlength, maxlength, autosize, showPasswordOn, inputProps, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, textDecoration, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showCount / showPasswordToggle. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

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
